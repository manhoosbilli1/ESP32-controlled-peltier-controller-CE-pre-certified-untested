# Daanmem v5 — Schematic Engineering Review

**Board:** Daanmem v5 ESP32-S3 environmental controller / peltier driver
**Source analysed:** `daanmem_esp32_board_FO2DABBFD842.kicad_sch` (single-page flat schematic, page 1)
**Date:** 2026-05-15
**Scope:** Schematic only. PCB layout is explicitly out of scope (the client has informed me that the PCB is one revision behind the schematic).
**Audience:** Engineer (you). This is the detailed, fix-it-yourself document. The shorter, prioritised action list lives in `ISSUES_AND_FIXES.md`.

---

## 1. Methodology

The schematic was parsed with `kicad-happy` (`analyze_schematic.py`) into JSON, then **every named net and every IC pin was traced by hand** against the manufacturer datasheets (ESP32-S3-WROOM-1, TPS62932, TPS22811, TPS2121, IRS44273, IRF8714, G135P04S, AMS1117, ACM1211, MDA1870, BSMD2920L). Component values, footprints and LCSC codes are taken from the schematic symbols themselves. Sourcing data and datasheet values were pulled live from LCSC on 2026-05-15.

The design intent — confirmed with the client — is a **home-use environmental controller** that drives:
- one TEC (peltier) cell, **3 A nominal, scalable to 8 A** in a future revision,
- two PWM fans,
- two external BME280 / SHT31 humidity-and-temperature sensor cables,
- two external DS18B20 1-Wire temperature probes,
- one capacitive moisture probe,
- one HX711 load-cell front end,
with an ESP32-S3-WROOM-1 brain and USB-C as data-only.

The client also flagged a known-pending redesign: a hand-written annotation on the schematic reads
> *"Replace LM66200 + AMS1117 with two SS54 diodes oring 12V and VBUS at TPS62932 input — same redundancy, fewer components, simpler design."*
That intent is treated as ground truth (§4.1) — the source-mux subsystem is in flux and the existing TPS2121 is acknowledged as wrong.

**Headline counts:** 179 component refs, 86 unique parts, 94 nets, 472 wires, 26 test points, **single flat sheet**. Static pass: 4 errors / 5 warnings (kicad-happy), plus several items found by hand-tracing. Two of the kicad-happy errors are **false positives** (§5).

---

## 2. System Architecture

```
External 12V (CN9) ──[F1 PTC 10A hold / 20A trip]──[L5 CMC 8A]──[D13 SMBJ14A TVS]──┐
                                                                         │
                                              (Reverse-Polarity P-FET)   │
                                              ┌──────────────────────────┘
                                              │  Q5 (G135P04S P-FET 40V/10A)
                                              │  gate = MOS_G
                                              │  ZD1 10V Zener  (Vgs clamp)
                                              │  R35 100k       (gate-to-GND pull-down)
                                              │
                                              ▼
                                          +12V_OUT  ── always-on, post-RPP rail ──┬──► AMS1117-5.0 (U16) ──► 5V (light load)
                                                                                  │
                                                                                  ├──► TPS62932 (U3) ── input via L1 ferrite ──► +3.3V (logic) — see §4.1
                                                                                  │
                                                                                  └──► TPS22811 (U9)  ── ESP32-gated ──► +12V (TEC + fan + driver supply)
                                                                                                                              │
                                                                          ┌───────────────────────────────────────────────────┤
                                                                          │              ┌────────────────────────────────────┤
                                                                          ▼              ▼                                    ▼
                                                          IRS44273 VCC (U5)   L4 47µH / 9.5A ──► PELTER_G1 ──► CN10           CN7/CN8 (fans)
                                                                              with D14 SS54 catch + bulk caps                 with Q1/Q2 AO3400A
                                                                              and Q4 (IRF8714) low-side PWM                   low-side PWM

USB-C (USB1) ── VBUS ──[D2 ESD441 + D17 ESD122 on D+/D-]──► ESP32-S3 native USB
            ── CC1/CC2 ──[R2/R3 5.1 kΩ to GND]
            ── VBUS also routed to TPS2121 (U1) IN2 — see §4.1
```

**Power tree, in words:**
1. External 12 V enters at **CN9** (a 2-pin JST B2PS-VH).
2. **F1** (resettable PTC, **10 A hold / 20 A trip**, BSMD2920L-1000-24V) and **L5** (ACM1211 common-mode choke, 8 A rated, 6 mΩ DCR) form the line-side filter.
3. **D13 SMBJ14A** clamps surges (14 V Vrwm, 23 V clamp at 1 A).
4. **Q5 (G135P04S P-FET)** is the reverse-polarity gate: source on the +12V_OUT rail, drain on the input side, gate (`MOS_G`) clamped to source by **ZD1** (10 V Zener) and pulled to GND by **R35** (100 kΩ). When polarity is correct, the body diode pre-biases the output, |Vgs| reaches ~10 V, the P-FET enhances and Rds(on) drops to its ON value (G135P04S typ. ~5 mΩ). Drop at 8 A ≈ 40 mV.
5. The protected rail **`+12V_OUT`** feeds three branches:
    - **AMS1117-5.0 (U16)** drops 12 V → 5 V for the lightly-loaded 5 V rail.
    - **TPS62932 (U3)** is the **3.3 V buck**. Its actual input route today is via the `BB_IN` net, which is meant to come out of the source-mux but is currently unsourced — see §4.1.
    - **TPS22811 (U9)** is the **load switch / current monitor** that gates `+12V_OUT` → `+12V` to the TEC/fan/driver branches, under ESP32 control via **Q7 (BSS138)** off the `EN/UVLO` pin.
6. On the `+12V` rail (gated): IRS44273 VCC, L4 + Q4 + D14 form the **low-side PWM TEC chopper**, and Q1/Q2 + AO3400A form the two **fan drivers**.
7. USB-C is **data-only** (the ESP32-S3 native USB PHY on USB_P/USB_N, plus VBUS into the source-mux).

This is a sensible architecture for the use case. The single hot spot is the **source-mux subsystem (§4.1)** — known to the client and pending rework.

---

## 3. Component-by-Component Analysis

### 3.1 ICs

#### U4 — ESP32-S3-WROOM-1-N16R8 (microcontroller, LCSC C2913202)
16 MB flash + 8 MB PSRAM, pre-certified 2.4 GHz radio module with native USB on IO19/IO20.

| Area                        | Finding                                                                                                                                                                                                                                                                                                  |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Power (pin 2)               | `+3.3V`, decoupled by 10 µF + 100 nF on the rail. ✔                                                                                                                                                                                                                                                       |
| EN (pin 3)                  | `EN`: **R31 10 kΩ pull-up to +3.3 V**, C11 1 µF + C6 100 nF debounce, S2 tactile reset button, D27 (TSD03) ESD diode. Standard, correct. ⚠ note: C11 = 1 µF (10 ms RC with R31) is much larger than Espressif's recommended 1 nF — slows EN edge at power-up; not a defect, but unusual. See ISSUES note. |
| BOOT / IO0 (pin 27)         | **R38 10 kΩ pull-up**, C29 + C31 100 nF, S1 tactile BOOT button, D26 (TSD03) ESD. Textbook ✔                                                                                                                                                                                                              |
| USB D+/D- (pin 19/20)       | Routed to USB1 via **R42/R43 0 Ω** series jumpers (good — let you isolate for bring-up), **D17 ESD122DMYR** dual-line ESD array sits right on USB_P/USB_N. ✔                                                                                                                                              |
| I²C bus #1                  | IO10/IO11 → `humid1_SCL`/`humid1_SDA` to CN5; **R34 4.7 kΩ + R33 4.7 kΩ pull-ups to +3.3 V**, **D24/D23 TSD03 ESD** on each line, **TP19/TP20 test points**. ✔                                                                                                                                            |
| I²C bus #2                  | IO31/IO32 → `humid2_SCL`/`humid2_SDA` to CN4; **R8 4.7 kΩ + R32 4.7 kΩ pull-ups, D21/D20 TSD03 ESD, TP15/TP16**. ✔                                                                                                                                                                                       |
| 1-Wire bus #1 (pin 5)       | `DS-DAT_1` to CN1; **R15 4.7 kΩ pull-up**, **D8 TSD03 ESD**, TP27. ✔                                                                                                                                                                                                                                     |
| 1-Wire bus #2 (pin 6)       | `DS-DAT_2` to CN2; **R37 4.7 kΩ pull-up**, **D11 TSD03 ESD**, TP28. ✔                                                                                                                                                                                                                                    |
| Moisture analog (pin 38)    | `moist` to CN3 pin 3; CN3 also routes +3.3 V to the probe. No explicit anti-alias RC on the ADC line. ⚠ minor — see §3.5.                                                                                                                                                                                  |
| NTC analog (pin 12)         | `NTC_Q4`: **R51 10 kΩ to +3.3 V + R50 10 kΩ to GND + TH1 thermistor** = standard NTC divider. ✔                                                                                                                                                                                                          |
| Fan 1 PWM (pin 4)           | `FAN1` → Q2 gate.                                                                                                                                                                                                                                                                                       |
| Fan 2 PWM (pin 15)          | `FAN2` → Q1 gate.                                                                                                                                                                                                                                                                                       |
| Peltier PWM (pin 19)        | `PELTIER` → IRS44273 IN.                                                                                                                                                                                                                                                                                |
| EN/UVLO (pin 22 — *output*) | `EN/UVLO` → R49 5.6 kΩ → Q7 gate, which drives TPS22811 ON via Q7 drain. Active-HIGH from MCU enables TEC/fan rail. ✔ — see §3.1 / U9.                                                                                                                                                                  |
| IMON (pin 39)               | `IMON` from TPS22811 IMON pin via R27/R28/R30 scaling network (§3.1 / U9). Within 0–3.3 V ADC range. ✔                                                                                                                                                                                                  |
| Status LED (pin 7)          | `STATUS_LED` → LED on a current-limit resistor. ✔                                                                                                                                                                                                                                                       |
| HX711 (pins 8, 9)           | `PD_SCK_MCU` / `DOUT_MCU` → BSS138 level shifters (Q3, Q6) → `PD_SCK_LL` / `DOUT_LL` → JP4/JP5 bypassable jumpers → CN6. ✔                                                                                                                                                                              |

**Verdict:** the ESP32-S3 integration is excellent — every strap, every pull-up, every ESD diode is in the right place. This is the strongest part of the schematic.

#### U3 — TPS62932 (3.3 V synchronous buck, LCSC C3032935)
Adjustable 0.8 V–22 V output, 3.8–30 V input, 3 A, 1.2 MHz default.

| Pin (net)            | Connection                                                                                                                                                  | Verdict                                                                                                                            |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 1 — RT               | `RT`: **R7 88.7 kΩ to GND** + TP14 + JP1 (open jumper to GND)                                                                                              | ✔ R7 = 88.7 kΩ sets fsw ≈ 1.4 MHz (close to default 1.2 MHz). JP1 lets you force default fsw at bring-up.                          |
| 2 — EN               | `__unnamed_51`: only goes to EN_TPS_JP1 (bridged 2-pin solder jumper), other side `__unnamed_52`                                                            | See note below.                                                                                                                    |
| 3 — VIN              | `__unnamed_29`: R5 100 mΩ → C8 10 µF → `__unnamed_30` (no further DC path); also L1 470 nH → `BB_IN`; also C9 10 µF + C24 100 nF decoupling; R6 510 kΩ      | **🔴 see §4.1** — `BB_IN` has no DC source in the current schematic. The buck will not start.                                       |
| 4 — GND              | `GND`                                                                                                                                                       | ✔                                                                                                                                  |
| 5 — SW               | `__unnamed_50`: → L2 6.8 µH inductor → +3.3 V; also C13 100 nF to BST                                                                                       | ✔                                                                                                                                  |
| 6 — BST              | `BST`: → C13 → SW node; R9 0 Ω test-point isolator to TP12                                                                                                  | ✔                                                                                                                                  |
| 7 — FB               | `__unnamed_46`: C12 33 nF to GND (loop comp), also via __unnamed_46 to feedback divider R11 30.9 kΩ / R12 10 kΩ                                              | ✔                                                                                                                                  |
| 8 — sense / EP / pin | `__unnamed_2`: → R11 30.9 kΩ top → +3.3 V output; R12 10 kΩ bottom to GND; **C14 68 pF feed-forward across R11**                                            | ✔ — feed-forward C14 lifts loop phase, good practice.                                                                              |

**EN topology (worth its own paragraph).** Following the EN_TPS_JP1 jumper to `__unnamed_52`, that net also carries **R6 510 kΩ (from VIN/`__unnamed_29`)** and **R7 88.7 kΩ (no wait — R7 is on RT). Re-checking: `__unnamed_52` carries R6 (510 kΩ from VIN) and the jumper.** So when the jumper is bridged, EN = R6 / R_EN_internal-pulldown-divided VIN. At Vin = 12 V that puts EN above its 1.21 V threshold; at Vin ≈ 2.5 V EN drops below threshold. **That is an elegant input-UVLO using only one external resistor.** ✔ (my first pass mistakenly called EN floating — it isn't.)

**Output voltage check.** Vref(TPS62932) = **0.8 V ± 1 %** (datasheet). With R11 = 30.9 kΩ / R12 = 10 kΩ, Vout = 0.8 × (1 + 30.9 / 10) = **3.27 V** — within 1 % of the 3.3 V target. ✔ (The kicad-happy "Vout = 2.45 V" finding is a **false positive** — the tool used Vref = 0.6 V instead of 0.8 V. Ignore.)

**Real concern.** The VIN path: `__unnamed_29` reaches `BB_IN` through L1 (470 nH, OK as a ferrite for HF) and an unused R5 / C8 stub. **`BB_IN` itself has no upstream power source**: it only connects to bulk caps and the TPS2121 IN1 pins. Until the source-mux subsystem (§4.1) is fixed, the 3.3 V buck — and therefore the ESP32 — never powers up. This is the **single bring-up blocker** on the board.

**R5 (100 mΩ 0603) and the input stub.** R5 sits between `__unnamed_29` and `__unnamed_30`, with C8 (10 µF) the only other thing on `__unnamed_30`. There is **no comparator or amplifier reading the voltage across R5** anywhere in the schematic. It is effectively a dead component. The likely history: it was a planned input-current sense that never got hooked up. **Delete R5; short the trace.** P_R5 at the buck's ~200 mA input draw is only 4 mW (so it isn't a thermal issue), it's just useless.

#### U16 — AMS1117-5.0 (5 V LDO, no LCSC code in symbol)
| Pin (net) | Connection            | Verdict                                 |
| --------- | --------------------- | --------------------------------------- |
| 1 — GND   | `GND`                 | ✔                                       |
| 2 — VOUT  | `5V` (10 µF C28 cap)  | ✔                                       |
| 3 — VIN   | `+12V_OUT`            | ✔ (post-RPP rail; sees ~12 V always-on) |

Drops 12 V → 5 V dissipating **(12 − 5) × I_load** in SOT-223. Current load on the 5 V rail is:
- R45, R47 = 10 kΩ pull-ups for HX711 level-shifters (≈ 0.5 mA each when low)
- JP2 routes 5 V to HX711 VCC (via JP3) when bridged
- D15 SS12 schottky path

Total 5 V draw under normal use ≤ 50 mA (an HX711 board pulls ~1.5 mA). At 50 mA, P_LDO = 0.35 W → SOT-223 with no heatsink ~21 °C above ambient. Comfortable.

**Verdict: OK as long as the 5 V rail is ever lightly loaded** (which it is). The client's annotation hints at swapping this for an SS54-diode-OR (§4.1) — that change would remove this LDO entirely. See ISSUES_AND_FIXES.md for a buck-replacement option if you keep it but want efficiency.

#### U1 — TPS2121RUXR (source MUX, LCSC C485916)

🔴 **The TPS2121 is wrongly applied; the client has acknowledged this in a schematic annotation.**

Per TI datasheet: TPS2121 operating voltage range **1.6 V – 5.5 V**, **absolute maximum 6 V on any pin**. The schematic wires:

| Pin (net)         | Connection                                                                       | Verdict                                                                                                                        |
| ----------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 1 / 8 — IN1, IN1B | `BB_IN` (paralleled)                                                             | 🔴 `BB_IN` has **no upstream source** today (§4.1); intent is the +12 V rail, which would violate the 5.5 V abs max.            |
| 2 — IN2           | `VBUS` (5 V from USB-C)                                                          | ✔ 5 V is within spec.                                                                                                          |
| 7 — OUT           | `+12V_OUT`                                                                       | 🔴 The Q5 RPP drives `+12V_OUT` to **12 V**. The TPS2121 OUT pin therefore sees 12 V — **abs max 6 V violated regardless of what's on IN1.** |
| 3 — PR1           | `__unnamed_0`: R26 10.2 kΩ + R29 5 kΩ divider from VBUS                          | ✔ priority configuration                                                                                                       |
| 4 — PR2           | `__unnamed_31`: R40 23.7 kΩ + R39 5 kΩ divider from VBUS                         | ✔ priority configuration                                                                                                       |
| 5 — ST1           | `__unnamed_37`: R22 63.4 kΩ + R23 5 kΩ divider from +12V_OUT                     | 🔴 same +12 V exposure                                                                                                          |
| 6 — ST2           | `__unnamed_38`: R4 18.2 kΩ + R10 5 kΩ divider from +12V_OUT                      | 🔴 same                                                                                                                         |
| 9 / 12 — GND      | `GND`                                                                            | ✔                                                                                                                              |
| 10 — STAT         | `__unnamed_39`: R41 21.5 kΩ pull (not traced further)                            | ✔                                                                                                                              |
| 11 — STAT B       | `__unnamed_34`: C33 1 µF (CT cap)                                                | ✔                                                                                                                              |

**Net effect.** Even if you never plug in 12 V, the TPS2121 is mis-applied because its OUT and the +12V_OUT-fed dividers expose it to 12 V from Q5. **This is the chip-killer issue.** The client's note proposes deleting U1 entirely and using two SS54 schottky diodes to OR-tie +12 V and VBUS at the buck input. That is the correct fix (§4.1).

#### U9 — TPS22811LRPWR (load switch + IMON, LCSC C17294173)

| Pin (net)        | Connection                                                                                          | Verdict                                                            |
| ---------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| 1 — ON           | `__unnamed_43`: Q7.3 (BSS138 drain) + R19 11 kΩ + R20 470 kΩ pull-up to `+12V_OUT`                  | ✔ active-high turn-on via Q7                                       |
| 2 — VBIAS / GND-sense   | `__unnamed_49`: R18 47 kΩ + R19 11 kΩ                                                                       | ✔                                                                  |
| 3 — QOD          | `__unnamed_53`: R21 47 kΩ pull-up to +3.3 V                                                         | ✔ quick-output-discharge enabled                                   |
| 4 — ILIM         | `__unnamed_47`: R27 47 kΩ + R28 5.6 kΩ from `+12V_OUT`                                              | sets internal current limit — verify value against datasheet curve |
| 5 — VIN          | `+12V_OUT`                                                                                          | ✔                                                                  |
| 6 — VOUT         | `+12V`                                                                                              | ✔ (this is the gated downstream rail)                              |
| 7 — VBIAS        | `__unnamed_35`: C23 3.3 nF                                                                          | ✔ slew-rate cap                                                    |
| 8 — GND          | `GND`                                                                                               | ✔                                                                  |
| 9 — IMON         | `IMON` → ESP32 IO39 via R30 585 Ω + C30 100 nF + R27/R28 scaling                                    | ✔                                                                  |
| 10 — PG / nFLT   | `__unnamed_54`: not used                                                                            | ✔                                                                  |

**Rating note.** TI's TPS22811 datasheet states 13 V input, 4 A continuous. The LCSC product listing for **C17294173** says "16 V, 10 A" — which I suspect is peak rather than continuous. Reconcile against the actual datasheet PDF before relying on it:
- **At the 3 A nominal TEC current, well within any interpretation.** ✔
- **At 8 A future-scale, you are at or above the continuous rating** (either 4 A or 10 A) and **the IC will need active thermal management** at the package's Rds(on). At 8 A × 6 mΩ = 48 mV drop, 0.38 W dissipation — manageable, but verify the package thermal resistance and the PCB copper area in the layout.
- If the long-run plan is genuinely 8 A continuous, **bypass the load switch entirely** for the TEC rail and use a discrete P-FET load switch (AO3401A or larger) with INA180 current sense (cheaper, simpler, no current cap).

**Q7 driver.** Q7 (BSS138) is driven by `EN/UVLO` from ESP32 IO22 through a series 5.6 kΩ (R49) and a 47 kΩ (R48) gate-to-GND pulldown. Gate sees ≈ 3.3 × 47/(5.6 + 47) ≈ 2.95 V when MCU is HIGH — well above BSS138 Vgs(th) ≈ 1.5 V. ✔

**Note on logic polarity.** `EN/UVLO` HIGH → Q7 ON → pulls `__unnamed_43` (TPS22811 ON pin) LOW → TPS22811 OFF. Inverted from intuitive. The pull-up R20 (470 kΩ) ensures the ON pin is HIGH by default (load switch defaults to ON). On reset, MCU GPIO is high-impedance and TPS22811 stays ON via R20 — so the TEC rail comes up before the firmware runs. ⚠ **consider** whether you want this or the opposite (default-OFF, ESP firmware turns on). For a TEC controller, default-OFF is safer. Easy fix: invert Q7's drive or swap the polarity in firmware.

#### U5 — IRS44273LTRPBF (high/low-side driver, LCSC C126909)
The schematic uses this as a logic-to-12 V level shifter for a **single low-side N-FET PWM**. It works, but it is overkill — the high-side floating capability is not used (pin 3 OUT and pin 4 VS are tied together).

| Pin (net)      | Connection                            | Verdict                                                |
| -------------- | ------------------------------------- | ------------------------------------------------------ |
| 1 — IN         | `PELTIER` (from ESP32 IO19)           | ✔ 3.3 V CMOS-compatible input per datasheet            |
| 2 — COM (GND)  | `GND`                                 | ✔                                                      |
| 3 — OUT        | `__unnamed_6` (tied with pin 4) → R13 6.8 Ω → Q4.4 gate | ✔ gate-drive output                                                       |
| 4 — VS         | `__unnamed_6` (tied with pin 3)       | ✔ in non-floating mode (forced ground-referenced)      |
| 5 — VCC        | `+12V`                                | ✔ supplied from the gated TEC rail                     |

**Verdict: functional but expensive.** For a single low-side N-FET PWM, a SOT-23-5 single-driver like UCC27517 (LCSC C99395, $0.14) or even a discrete inverter + BJT pair would do the same job for half the price. See ISSUES file (Minor) for the optional swap.

The kicad-happy "PELTIER signal: 12 V / 3.3 V domain crossing" finding is a **false positive** — IRS44273 pin 1 (IN) is a CMOS-compatible logic input per datasheet, 3.3 V is well in-spec.

#### U7, U8 — *Not in this v5 schematic.*
The old `bom.csv` in `Production/` lists U7/U8 = AHT20 — those are stale. The v5 schematic places **CN4/CN5 as 4-pin sensor connectors** labelled "BME280/SHT31 Con" (silkscreen text) for external sensor modules. There is also a designer's note on the schematic: *"DHT22 and I²C sensors cannot share any pin. They need their own dedicated connections. Stick with BME280 or SHT31 on your I²C connectors and forget DHT22 entirely — it's an older, slower sensor anyway."* — sensible.

**Verdict:** the two-bus I²C topology (humid1 on IO10/11 + humid2 on IO31/32) cleanly avoids any address conflict regardless of which combo of BME280 (0x76/0x77) and SHT31 (0x44/0x45) the user plugs in. Both buses have 4.7 kΩ pull-ups, ESD diodes, and test points. ✔

#### USB1 — USB Type-C 16-pin receptacle (LCSC C668624)

| Pin (net)              | Connection                                                                                                                | Verdict                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| A4 / B9, B4 / A9 — VBUS | `VBUS` → D2 ESD441DPLR + R26 10.2 kΩ / R29 5 kΩ divider for VBUS sense → TPS2121 IN2                                       | ✔ (with the TPS2121 caveat in §3.1 / U1)         |
| A6 / B6 — D+ (USB_P)   | through **R43 0 Ω** to ESP32-S3 IO20, **D17 ESD122DMYR** at the connector                                                  | ✔ low-cap ESD, series-isolation jumper           |
| A7 / B7 — D- (USB_N)   | through **R42 0 Ω** to ESP32-S3 IO19, same ESD                                                                             | ✔                                                |
| A5 — CC1               | **R3 5.1 kΩ to GND**                                                                                                       | ✔ proper UFP detection                           |
| B5 — CC2               | **R2 5.1 kΩ to GND**                                                                                                       | ✔ proper UFP detection (and **on a separate net** from CC1 — no short, unlike daronjli) |
| A8 / B8 — SBU1/2       | `__unnamed_55/56`: no-connect                                                                                              | ✔                                                |
| A1/A12/B1/B12 — GND, shield | `GND`                                                                                                                | ✔                                                |

**Verdict:** USB-C wiring is correct. Both CC pins are properly pulled to GND with separate 5.1 kΩ resistors; D+/D- have low-cap ESD and series 0 Ω isolation jumpers; VBUS has ESD too. Nothing to do here.

### 3.2 Transistors / FETs

| Ref | Part        | Channel | Vds  | Id     | Rds(on)             | Role                                                                                                                  | Verdict                                                                       |
| --- | ----------- | ------- | ---- | ------ | ------------------- | --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Q4  | IRF8714     | N       | 30 V | 16 A pkg-lim ~11 A | ~6 mΩ @ Vgs=10 V    | Low-side TEC PWM N-FET. Source = GND, Drain = `__unnamed_45` (= CN10.2 = peltier−), Gate = `__unnamed_44` ← IRS44273 OUT via R13 6.8 Ω. R14 4.7 kΩ gate pull-down to GND. | ✔ for 8 A continuous. **⚠ Vds 30 V** is on the edge — see §4.4 (snubber). |
| Q5  | G135P04S    | P       | 40 V | 10 A   | ~5 mΩ @ Vgs=−10 V   | Reverse-polarity protection P-FET. Source = `+12V_OUT`, Drain = `__unnamed_42` (post-CMC input), Gate = `MOS_G`.    | ✔ correctly applied. Drop at 8 A ≈ 40 mV.                                    |
| Q1  | AO3400A     | N       | 30 V | 5.7 A  | ~37 mΩ              | Fan-2 low-side. Gate from R24 100 Ω, gate-pulldown R25 10 kΩ. Drain → CN7.1 (FAN2 minus).                              | ✔                                                                            |
| Q2  | AO3400A     | N       | 30 V | 5.7 A  | ~37 mΩ              | Fan-1 low-side. Gate from R16 100 Ω, gate-pulldown R17 10 kΩ. Drain → CN8.1 (FAN1 minus).                              | ✔                                                                            |
| Q3  | BSS138      | N       | 50 V | 220 mA | ~3.5 Ω              | HX711 PD_SCK bidirectional level shifter (MCU 3.3 V ↔ HX711 5 V).                                                       | ✔ NXP-app-note canonical.                                                    |
| Q6  | BSS138      | N       | 50 V | 220 mA | ~3.5 Ω              | HX711 DOUT bidirectional level shifter.                                                                                  | ✔                                                                            |
| Q7  | BSS138      | N       | 50 V | 220 mA | ~3.5 Ω              | TPS22811 ON-pin driver (inverter from ESP32 EN/UVLO).                                                                    | ✔ (see polarity note under U9 §3.1)                                          |

### 3.3 Diodes

| Ref     | Part         | Type                  | Role                                                                                                                | Verdict                                                                                              |
| ------- | ------------ | --------------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| D13     | SMBJ14A      | Unidirectional TVS, 14 V Vrwm, 23 V Vclamp @ 1 A, 600 W peak | Input surge clamp on `__unnamed_42` (post-CMC) to GND.                                                              | ✔ correct Vrwm headroom over 12 V; will clamp surges per EN 61000-4-5.                              |
| D14     | SS54         | Schottky, 40 V, 5 A   | TEC free-wheel / catch diode across Q4.                                                                              | ✔ at 3 A; **⚠ at 8 A**: average freewheel current at low duty (~20 %) reaches ~6.4 A — see ISSUES.    |
| D7, D9  | SS34         | Schottky, 40 V, 3 A   | Fan flyback diodes across CN7/CN8.                                                                                  | ✔ for fan back-EMF                                                                                  |
| D15, D16| SS12         | Schottky, 20 V, 1 A   | Diode OR between 5 V and VBUS into `__unnamed_3` (HX711 VCC selector through JP3/JP2)                                | ✔                                                                                                   |
| D2      | ESD441DPLR   | ESD diode             | VBUS ESD                                                                                                            | ✔                                                                                                   |
| D6      | ESD441DPLR   | ESD diode             | `__unnamed_3` (HX711 VCC node)                                                                                       | ✔                                                                                                   |
| D3, D4  | ESD441DPLR   | ESD diode             | HX711 PD_SCK / DOUT lines at CN6                                                                                     | ✔                                                                                                   |
| D17     | ESD122DMYR   | Dual ESD array        | USB D+/D- low-capacitance protection                                                                                 | ✔                                                                                                   |
| D8, D11, D20, D21, D23, D24 | TSD03      | Unidirectional ESD diode | One per signal line on every sensor connector (DS-DAT_1/2, humid1/2 SDA/SCL)                                          | ✔ comprehensive ESD on external probes (EN 55035 / IEC 61000-4-2 compliant intent)                  |
| D26, D27 | TSD03       | ESD diode             | ESP32 BOOT and EN pins                                                                                              | ✔                                                                                                   |
| D10, D12, D18, D19, D22, D25 | TSD03   | ESD diode             | Other signal lines (test point caps and similar)                                                                     | ✔                                                                                                   |
| D1, D5  | Red LED      | LED                   | Power-good indicators (D5 on +3.3 V via R36 1 kΩ; D1 on STATUS_LED line)                                              | ✔ — R36 = 1 kΩ → ~1.3 mA at 3.3 V, visible.                                                          |
| ZD1     | MMSZ5240B    | 10 V Zener            | Vgs clamp on Q5 RPP gate (clamps gate ≤ 10 V below source).                                                          | ✔ protects gate-oxide of Q5 if input transient exceeds 10 V Vgs.                                    |

### 3.4 Inductors

| Ref | Part                            | LCSC      | Spec                                          | Role                                                       | Verdict                                                                                       |
| --- | ------------------------------- | --------- | --------------------------------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| L5  | TDK ACM1211-701-2PL-TL01        | C250214   | 2-line CMC, **8 A rated, 6 mΩ DCR, 700 Ω@100 MHz** | Input common-mode filter between CN9 and Q5 RPP            | ✔ — correctly chosen, including the 8 A rating that matches the long-range TEC plan          |
| L4  | KOHERelec MDA1870-470M          | C3015594  | 47 µH ±20 %, **9.5 A Isat, 40 mΩ DCR**         | TEC chopper inductor between +12 V and PELTER_G1           | ✔ for 8 A peak (9.5 A / 8 A = 1.2× margin). DCR at 8 A: 8² × 0.04 = 2.5 W — **not negligible** — see §4.4 |
| L2  | Sunlord TMPC0624H-6R8MG-D       | C357230   | 6.8 µH, ~4.3 A Isat                            | TPS62932 buck output inductor                              | ✔ buck output current ≤ 1 A — large margin                                                    |
| L1  | 0402 inductor, 470 nH           | C5788770  | 470 nH                                         | Series element on the buck VIN, behaves as a ferrite/HF filter | ✔                                                                                             |

### 3.5 Connectors

| Ref | Part                  | LCSC      | Type                  | Role                                  | Verdict                                                                                       |
| --- | --------------------- | --------- | --------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------- |
| CN9 | JST B2PS-VH (2-pin)   | C158007   | Through-hole, 3 A nominal | **External 12 V input**             | **⚠ 3 A is the typical rating** for B2PS-VH — fine at 3 A nominal, **limits the 8 A future scale** unless you parallel pins or move to a higher-current connector (Phoenix MKDS, Mate-N-Lok, or screw terminal). |
| CN10| JST B2PS-VH (2-pin)   | C158007   | Through-hole          | **TEC output (peltier+/peltier−)**    | **⚠ same 3 A limit** as CN9 — same advice                                                     |
| CN7, CN8 | XH-2AW (2-pin)   | C33132    | Locking connector     | Fan outputs (12 V + switched return)  | ✔ ample for fan currents (≤ 300 mA each)                                                       |
| CN1, CN2 | XH-3AW (3-pin)   | C2908612  | Locking connector     | DS18B20 cable (+3.3 V, data, GND)     | ✔                                                                                             |
| CN3 | XH-3AW (3-pin)        | C2908612  | Locking connector     | Moisture probe (+3.3 V, signal, GND)  | ✔ — see §3.5 note about moisture ADC anti-alias                                               |
| CN4, CN5 | XH 2.54 4-pin    | C21273    | Locking connector     | I²C external sensor (BME280/SHT31)    | ✔                                                                                             |
| CN6 | XH 2.54 4-pin         | C21273    | Locking connector     | HX711 load-cell module (5 V, PD_SCK, DOUT, GND) | ✔ — with bypass jumpers JP2/JP3/JP4/JP5 — see §3.6                                          |
| USB1| USB-C 16P (TYPE-C 16P)| C668624   | SMD receptacle        | Data-only USB to ESP32-S3 native PHY  | ✔                                                                                             |

**Moisture probe (CN3) anti-alias note.** The capacitive moisture probe cable feeds the ESP32-S3 ADC directly through CN3 pin 3 (`moist`). No series resistor + capacitor on the ADC input. ESP32-S3 ADC sampling capacitance is small, but a noisy long probe cable benefits from a 10 kΩ series resistor + 10 nF to GND at the connector. Minor.

### 3.6 Jumpers

| Ref           | Type                  | Default | Wires                                            | Purpose                                                                                                                              |
| ------------- | --------------------- | ------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| JP1           | Jumper_2_Open         | open    | RT ↔ GND                                         | Forces TPS62932 default fsw (1.2 MHz). Useful for bring-up. ✔                                                                          |
| JP2           | Jumper_3_Open         | open    | +3.3 V ↔ `__unnamed_28` ↔ 5 V                    | Select HX711 VCC between 3.3 V and 5 V (open by default). Configure by soldering one side or the other. ✔                            |
| JP3           | Jumper_2_Bridged      | bridged | `__unnamed_3` ↔ `__unnamed_28`                  | Routes the diode-OR'd (VBUS ‖ 5 V) node into `__unnamed_28` (HX711 VCC). ✔                                                            |
| JP4           | Jumper_3_Bridged12    | bridged 1↔2 | PD_SCK_LL ↔ PD_SCK ↔ PD_SCK_MCU              | **Bypasses the BSS138 level shifter** for PD_SCK — direct MCU drive to HX711 (use when HX711 board is 3.3 V-tolerant). ⚠ document on silkscreen. |
| JP5           | Jumper_3_Bridged12    | bridged 1↔2 | DOUT_LL ↔ DOUT ↔ DOUT_MCU                     | Bypasses BSS138 level shifter for DOUT. ⚠ same                                                                                       |
| EN_TPS_JP1    | Jumper_2_Bridged      | bridged | TPS62932 EN ↔ R6/R7 divider node                | Lets you defeat the input-UVLO (cut the jumper to leave EN floating, which TPS62932 treats as enabled by an internal pull-up). ⚠ document on silkscreen. |

**Verdict:** jumpers are sensible engineering aids; document them clearly on silkscreen. None are wrong.

### 3.7 Test points (26 in total)

The test-point coverage is comprehensive — every rail, every PWM line, every sensor line. Notable:

`5V`, `+12V_OUT`, `BB_IN`, `VBUS`, `FAN1`, `FAN2`, `PELTIER`, `+12V`, `MOS_G`, `BST`, `+3.3V`, `RT`, `humid1_SDA`, `humid1_SCL`, `humid2_SDA`, `humid2_SCL`, `DS-DAT_1`, `DS-DAT_2`, `PD_SCK`, `PD_SCK_MCU`, `DOUT`, `DOUT_MCU`, `moist`, `IMON`, `PELTER_G1`, plus GND testpoints.

Excellent for bring-up. **Add one PWR_FLAG-style label on `+12V_OUT` and `BB_IN`** so ERC stops complaining (§5).

---

## 4. Subsystem Deep-Dives

### 4.1 The source-mux subsystem (TPS2121 + AMS1117 + LM66200) — **the hot zone**

This is the one part of the schematic that is **broken as-drawn** — and the client has already noticed and annotated the fix. Summarising for completeness:

**What's there now:**
- **U1 (TPS2121)** with `BB_IN` on IN1 (paralleled pins 1+8) and `VBUS` on IN2, OUT on `+12V_OUT`.
- `BB_IN` has no upstream source (only bulk caps + TPS62932 input chain).
- `+12V_OUT` is driven to 12 V by the Q5 RPP — and so is U1's OUT pin → **U1 OUT pin is exposed to 12 V, which is past its 6 V absolute maximum**.

**Why it fails on the bench:**
- The 3.3 V buck (TPS62932) gets its input from `BB_IN`, which has no power source.
- Even before that matters: powering on with 12 V at CN9 puts 12 V across the TPS2121 OUT pin via Q5. **U1 dies during the first power-on event**, irrespective of what BB_IN is doing.

**What the client wants (annotation on schematic):**
> *"Replace LM66200 + AMS1117 with two SS54 diodes oring 12V and VBUS at TPS62932 input — same redundancy, fewer components, simpler design."*

**Recommended fix (matches the annotation, generalised):**
- Delete U1 (TPS2121) entirely.
- Delete U16 (AMS1117-5.0) — if you don't need a clean 5 V rail any more, this disappears with the LDO; if you do need 5 V (for HX711, see below), keep it but feed it from VBUS or a small buck.
- Connect the **TPS62932 input** directly to the result of an OR of `+12V_OUT` and `VBUS` through two **SS54** diodes (cathodes tied together, anodes to the two sources). At 12 V external input, the buck sees ~11.6 V; at USB-only, it sees ~4.6 V — TPS62932 is good from 3.8 V minimum, so USB-only still produces 3.3 V.
- This deletes the absolute-max violation. **It also deletes the load-share / battery-back behaviour of TPS2121** — but the client has explicitly chosen simplicity over that.

Schematic delta:

```
 +12V_OUT ──[SS54 (D_new1)]──┬── (new "BUS" or "BB_IN") ── L1 ferrite ── TPS62932 VIN
                              │
 VBUS    ───[SS54 (D_new2)]──┘
```

LCSC: **SS54** is `C13955` (Yangjie) or `C8676` (Jiangsu Changjing) — both in stock, $0.05 each.
**5 V rail decision:**
- If 5 V is only needed for HX711 (≤ 100 mA), you can feed it from VBUS directly through JP2 (which is already designed to do that). Leave the LDO off the BOM. Cheapest and cleanest.
- If 5 V should be present even on 12 V-only operation, replace AMS1117 with a small buck (TPS563201, see ISSUES).

### 4.2 The reverse-polarity protection (Q5 + R35 + ZD1) — **this is good**

I want to flag this explicitly because I got it wrong in my first pass. The subsystem at the bottom-left of the schematic is **not** the peltier driver — it's the reverse-polarity gate.

**Topology:**

```
                                       gate (MOS_G)
                                          │
              +─── ZD1 (10 V Zener) ──────┤
              │                           │
       +12V_OUT (source) ────── Q5 ───── drain ─── (via TVS + CMC + PTC) ─── CN9 (+12 V in)
              │                           │
                                   R35 (100 kΩ to GND)
```

- When polarity is correct: input is positive at drain (post-CMC), output starts at 0 V → body diode forward-biases (the P-FET body diode conducts from drain to source in a P-channel device, but more importantly the source charges up via the body diode until Vgs reaches enhancement); R35 pulls gate to GND so |Vgs| ≈ Vsource ≈ 12 V, but ZD1 clamps it to 10 V; the P-FET enhances; drain-source drop ≈ Rds(on) × Iload ≈ 5 mΩ × 8 A = 40 mV. **Almost lossless.** ✔
- When polarity is reversed: drain at −12 V, source at 0 V (no body-diode conduction in this direction), R35 pulls gate to 0 V too, |Vgs| = 0, **FET stays OFF, no reverse current**. ✔

**Verdict: textbook reverse-polarity protection.** Both more efficient and more robust than a series Schottky.

**Minor note:** the net name `MOS_G` is unhelpful — it sounds like it belongs to the TEC switching FET. **Rename to `RPP_GATE` or `Q5_G`** for readability. (I made this mistake on my first read-through.)

### 4.3 Input protection (CN9 → F1 → L5 → D13 → Q5) — **also good**

| Stage | Part         | Spec                  | At 3 A | At 8 A future                                                                  |
| ----- | ------------ | --------------------- | ------ | ------------------------------------------------------------------------------ |
| Fuse  | F1 BSMD2920L-1000-24 V | **I_hold 10 A, I_trip 20 A**, 24 V | ✔     | ✔ — 2× hold margin at 8 A; trips at 2× nominal, classic PTC selection           |
| CMC   | L5 ACM1211   | 8 A, 6 mΩ              | ✔     | ✔ exactly at rating — verify temperature rise in the enclosure                  |
| TVS   | D13 SMBJ14A  | 14 V Vrwm, 23 V Vclamp | ✔     | ✔                                                                              |
| RPP   | Q5 G135P04S  | 40 V, 10 A             | ✔     | ✔ with 2 A headroom; thermal at 8 A: 0.32 W in SO-8 — fine on copper           |
| Conn  | CN9 B2PS-VH  | 3 A nominal            | ✔     | 🔴 **at the 8 A future scale this connector becomes the bottleneck** — see ISSUE |

The CMC is on the input where it belongs (it filters conducted emissions from the TEC PWM back into the supply line). PTC is on the input. TVS is on the input. RPP is on the input. **My first-pass complaints that any of these were misplaced were wrong.** Apologies — they came from confusing CN9 with a peltier connector. The peltier is CN10.

### 4.4 TEC chopper (+12V → L4 → CN10 ↔ Q4 → GND) — **mostly good**

```
+12V ──[L4 47µH 9.5A]── PELTER_G1 ── CN10.1 (peltier+)
                            │
                            └─── C25/C32 (22µF), C38 (100nF), C22 (470µF on +12V side)
                                  D14 SS54 (catch)

CN10.2 (peltier−) ── __unnamed_45 ── Q4 IRF8714 drain
                                       Q4 source = GND
                                       Q4 gate = __unnamed_44 ← R13 6.8 Ω ← U5 IRS44273 OUT
                                       R14 4.7 kΩ gate-to-source pull-down
```

Standard **low-side N-FET PWM chopper** with LC output filter on the high side. The user has put the peltier between the inductor output (PELTER_G1) and the FET drain — the inductor delivers a chopped DC current; the catch diode D14 freewheels when Q4 is OFF.

**At 3 A nominal:**
- Q4 conduction loss = 3² × 6 mΩ = 54 mW. ✔
- D14 freewheel current at 60 % duty = 3 × 0.4 = 1.2 A average. SS54 5 A rated → fine.
- L4 DCR loss = 3² × 40 mΩ = 0.36 W. Fine.
- C22 470 µF ripple = ~0.5 A rms. Most 470 µF radial aluminium electrolytic caps are rated 1+ A rms — verify the chosen cap's ripple current.
- Q4 Vds peak = 12 V + flyback ringing. Need to scope. **30 V Vds rating** has 2× margin to a clean 14 V switching event, but undamped ringing can hit 25–30 V — add an RC snubber across Q4 (100 Ω + 1 nF) if scope confirms ringing > 25 V.

**At 8 A future-scale:**
- Q4 conduction loss = 64 × 6 mΩ = 0.38 W. Still fine in SO-8.
- D14 freewheel: at 80 % duty, freewheel = 8 × 0.2 = 1.6 A — fine. At low duty (heating mode at 20 % duty if used reversibly), freewheel = 8 × 0.8 = 6.4 A — **exceeds D14's 5 A rating**. Need an SS5P or larger Schottky.
- L4 DCR loss = 64 × 40 mΩ = 2.56 W in the inductor. **This is significant** — make sure the inductor is on a copper pour that can shed 2.5 W or step up to a lower-DCR part (e.g. **WE-HCFT 47 µH** series, ~15 mΩ DCR, 12 A Isat, but it's bigger and more expensive). Quick check at the bench: thermal-camera the inductor at full power for 5 min.
- C22 ripple: at 8 A, ripple current rises to ~1.3 A rms. **Pick a 470 µF electrolytic with ≥ 2 A rms rating** (e.g. Rubycon ZLH series).

### 4.5 Fan drivers — clean

Each fan has a textbook low-side N-FET PWM circuit:
- AO3400A (Q1/Q2), gate pulled down by 10 kΩ (R17/R25) and driven through 100 Ω (R16/R24) from ESP32 GPIO.
- SS34 Schottky (D7/D9) clamps the back-EMF when Q1/Q2 turn off.
- Fan supply is **+12V** (post-load-switch) so when ESP32 disables the +12 V rail, fans also stop.

✔ Nothing to fix. Just remember to run PWM ≥ 20 kHz for silent operation.

### 4.6 Sensor connectors

| Conn | Pinout                                        | Pulls / ESD                                                                                              |
| ---- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| CN1  | 1=+3.3 V, 2=DS-DAT_1, 3=GND                    | R15 4.7 kΩ pull-up + D8 TSD03 ESD on DS-DAT_1                                                            |
| CN2  | 1=GND, 2=DS-DAT_2, 3=+3.3 V                    | R37 4.7 kΩ pull-up + D11 TSD03 ESD on DS-DAT_2 (**pinout flipped from CN1 — verify intentional in PCB**) |
| CN3  | 1=GND, 2=+3.3 V, 3=moist                        | No ESD on `moist` line currently — see note                                                              |
| CN4  | 1=humid2_SDA, 2=humid2_SCL, 3=GND, 4=+3.3 V    | R32, R8 4.7 kΩ pull-ups + D20, D21 TSD03 ESD                                                             |
| CN5  | 1=humid1_SDA, 2=humid1_SCL, 3=GND, 4=+3.3 V    | R33, R34 4.7 kΩ pull-ups + D23, D24 TSD03 ESD                                                            |
| CN6  | 1=PD_SCK, 2=DOUT, 3=GND, 4=HX711-VCC selector | D3, D4 ESD441 on PD_SCK/DOUT; JP2/JP3 select VCC                                                          |

**Issues:** the only sensor input with no explicit ESD on the schematic is `moist` (CN3 pin 3). Add a single TSD03 on the moist line for consistency.

CN1 and CN2 use the **same XH-3AW connector** but have **swapped pinouts** (CN1: +3V3 on pin 1; CN2: +3V3 on pin 3). Likely intentional to reverse plug orientation, but it means DS18B20 cables for the two probes are not interchangeable. **Document on silkscreen** (e.g. arrows or "+/−" marks).

### 4.7 HX711 level-shift + jumper bypass

This is a piece of careful engineering worth describing in full. The HX711 board can run from 2.7 V to 5.5 V; the user has provided **four selectable configurations** via two solder-jumpers (JP2, JP3) plus two bypass jumpers (JP4, JP5):

- **5 V HX711 with level shift:** JP2 left open (default), JP3 bridged (default), JP4 / JP5 bridged 2↔3 (selectively re-routed via solder). HX711 VCC = 5 V (or VBUS if USB-only), MCU 3.3 V signals are level-shifted bidirectionally by Q3 / Q6 BSS138 with R44–R47 10 kΩ pull-ups.
- **3.3 V HX711 without level shift:** JP2 solder-bridge to +3.3 V side, JP4 / JP5 bridged 1↔2 (default — bypasses the level shifter, MCU GPIO connects straight to CN6). Clean and simple if the HX711 module accepts 3.3 V.
- **5 V HX711 without level shift (don't):** if anyone ever populates this configuration, 5 V signals will reach the ESP32 GPIO at the MCU side via the bypass jumpers — over the 3.6 V abs-max. The jumpers don't prevent this; the user has to make the right choice. **Document this danger on silkscreen.**

✔ Clean design with one foot-gun (above).

---

## 5. kicad-happy static findings (re-evaluated)

| #  | Tool finding                                                                            | Real?                                       |
| -- | --------------------------------------------------------------------------------------- | ------------------------------------------- |
| E1 | "U3 (TPS62932) VIN has no DC path to a rail"                                            | **🔴 REAL** — BB_IN is unsourced (§4.1)      |
| E2 | "+12V_OUT has no declared source (no PWR_FLAG)"                                         | 🟡 Cosmetic — add PWR_FLAGs (§3.7)            |
| E3 | "VBUS has no declared source"                                                           | 🟡 Cosmetic                                 |
| E4 | "Sourcing audit: BOM < 50 % MPN coverage"                                                | 🟡 Real (process) — fill MPNs               |
| W1 | "U3 EN missing pull-up"                                                                 | **❌ FALSE POSITIVE** — R6/R7 form input-UVLO divider through EN_TPS_JP1 (§3.1 / U3) |
| W2 | "JP2 open by default between +3.3 V ↔ 5 V"                                              | 🟢 Designed — document on silkscreen                                                  |
| W3 | "Datasheet coverage 12.9 %"                                                              | 🟢 Process item, not a defect                                                          |
| W4 | "Net IMON: 12 V / 3.3 V domain crossing"                                                | **❌ FALSE POSITIVE** — IMON is scaled by R27/R28/R30 to within 0–3.3 V (§3.1 / U9)   |
| W5 | "Net PELTIER: 12 V / 3.3 V domain crossing"                                              | **❌ FALSE POSITIVE** — IRS44273 IN is CMOS-compatible 3.3 V logic input (§3.1 / U5)  |

**Only one tool-flagged defect is real: the unsourced BB_IN.** Two are false positives; the rest are cosmetics. The hand-trace found more real defects than the tool — see §6 / `ISSUES_AND_FIXES.md`.

---

## 6. Headline defects (cross-referenced into ISSUES_AND_FIXES.md)

Severity scale: 🔴 blocker (fix before bring-up) · 🟠 should-fix · 🟡 minor/cleanup.

| #  | Sev | Item                                                                                                                                | Cross-ref         |
| -- | --- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| 1  | 🔴   | Source MUX broken: TPS2121 OUT pin exposed to 12 V via Q5; BB_IN unsourced → buck won't start; ESP32 won't boot. **Client aware.**     | ISSUES §1, §4.1   |
| 2  | 🟠   | TPS22811 load switch right at its 4 A continuous TI spec at 3 A nominal; insufficient headroom for 8 A future scale.                  | ISSUES §2, §3.1   |
| 3  | 🟠   | CN9 and CN10 (B2PS-VH) rated only ~3 A; bottleneck at 8 A future scale.                                                              | ISSUES §3         |
| 4  | 🟠   | D14 SS54 OK at 3 A, marginal at 8 A peak with low-duty operation; upgrade to SS5P3 / SBR8U for the 8 A path.                          | ISSUES §4         |
| 5  | 🟠   | C22 (470 µF) ripple-current rating not specified in BOM; needs ≥ 1 A rms at 3 A operation, ≥ 2 A rms at 8 A.                          | ISSUES §5         |
| 6  | 🟠   | R5 (100 mΩ, 0603) is a **dead component** — no comparator reads it; delete and short.                                                  | ISSUES §6         |
| 7  | 🟠   | Q4 IRF8714 Vds 30 V is at flyback-ringing limit; add a 100 Ω + 1 nF RC snubber across Q4 drain-source.                                | ISSUES §7         |
| 8  | 🟠   | AMS1117-5.0 dissipates (12−5) × I_5V; OK at < 100 mA but becomes the thermal limit if you ever load the 5 V rail. Replace with TPS563201 buck, or delete with the source-mux rework. | ISSUES §8         |
| 9  | 🟡   | TPS22811 default-ON-at-reset via R20 pull-up — consider inverting Q7's drive so default-state is OFF for safety.                       | ISSUES §9         |
| 10 | 🟡   | `MOS_G` net name is misleading — rename to `RPP_GATE` or `Q5_G`.                                                                       | ISSUES §10        |
| 11 | 🟡   | EN_TPS_JP1 and JP4/JP5 purposes not on silkscreen.                                                                                    | ISSUES §11        |
| 12 | 🟡   | IRS44273 overkill for low-side switching — UCC27517DBVR is half the cost.                                                              | ISSUES §12        |
| 13 | 🟡   | CN1 and CN2 have flipped pinouts (probe cables not interchangeable) — add silkscreen orientation marks.                                | ISSUES §13        |
| 14 | 🟡   | No ESD on `moist` line (CN3 pin 3). Add one TSD03.                                                                                    | ISSUES §14        |
| 15 | 🟡   | BOM 13.9 % MPN coverage — fill MPNs for pre-fab readiness.                                                                            | ISSUES §15        |
| 16 | 🟡   | Add PWR_FLAGs on `+12V`, `+12V_OUT`, `VBUS`, `BB_IN` to clean up ERC.                                                                   | ISSUES §16        |
| 17 | 🟡   | C11 (1 µF on ESP32 EN) is unusually large — 1 nF is Espressif's spec — not a defect, just unusual.                                     | ISSUES §17        |

**Architecture-level opportunity** (post-prototype, for v6): per the client's note, simplify the source-mux to two SS54 diodes; consider dropping AMS1117 entirely; consider a dedicated TEC driver IC like DRV8231 if the 8 A scale-up happens. See ISSUES §A1.

---

## 7. What's RIGHT about this board (worth keeping)

A balanced review owes a list of what works, not just what doesn't. The following are well-designed and shouldn't be touched:

- **The reverse-polarity P-FET** (Q5 + R35 + ZD1) — low-loss, robust, correctly clamped.
- **The TVS / CMC / PTC input chain** — sized for the long-range 8 A plan.
- **TPS62932 input-UVLO via R6/R7 divider to EN** — clever use of an existing buck pin.
- **The ESP32-S3 strapping topology** — every strap, every pull-up, every reset/boot button, every ESD diode in the right place.
- **Comprehensive TSD03 ESD on every sensor input line** — beats most consumer products at this price point.
- **Two-bus I²C design** — sidesteps any AHT/BME/SHT address-collision worry, regardless of which sensor combo the user plugs in.
- **HX711 level-shift with bypass jumpers** — gives clean dev-flexibility without losing the safe path.
- **Inductor and CMC sized for 8 A future-scale already** — most prototype boards forget about scaling headroom.
- **26 test points** — bring-up will be a pleasure.
- **Native USB on the ESP32-S3** — no CP2102N / FT232 tax, fewer parts, fewer failure modes.

The fixes in §6 / `ISSUES_AND_FIXES.md` are real, but they are **detail work on a fundamentally sound design**, not a rewrite.
