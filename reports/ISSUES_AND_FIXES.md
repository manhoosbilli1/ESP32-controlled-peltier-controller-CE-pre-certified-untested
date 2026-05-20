# Daanmem v5 — Issues, Fixes, Redesign Notes

**Board:** Daanmem v5 ESP32-S3 environmental controller / peltier driver
**Source analysed:** `daanmem_esp32_board_FO2DABBFD842.kicad_sch`
**Date:** 2026-05-15
**Companion:** [`COMPONENT_ANALYSIS.md`](COMPONENT_ANALYSIS.md) — pin-by-pin reference.
**TEC target (per client):** 3 A nominal, scalable to 8 A in a future revision.
**Input PTC F1:** BSMD2920L-1000-24V — **10 A hold, 20 A trip** (verified with client). Right-sized for the full 3–8 A range.
**Compliance target:** EN 55032 Class B (residential), EN 55035 (immunity), EN 62368-1 (safety — 12 V is SELV ES1).

This file is the action list. Every defect lists severity, root cause, exact fix (with LCSC code, stock count, 1-pc price), and an alternative where it makes sense. Stock is valid 2026-05-15 — re-query before ordering.

Severity scale: 🔴 blocker (fix before bring-up) · 🟠 should-fix · 🟡 minor/cleanup.

---

## Defect dashboard

| #  | Sev | Item                                                                                          | Effort                |
| -- | --- | --------------------------------------------------------------------------------------------- | --------------------- |
| 1  | 🔴   | Source MUX broken (TPS2121 OUT exposed to 12 V, BB_IN unsourced) — buck won't start             | topology rework       |
| 2  | 🟠   | TPS22811 load switch undersized for 8 A future scale                                            | swap part / strategy  |
| 3  | 🟠   | CN9, CN10 JST B2PS-VH 3 A rated — bottleneck at 8 A                                              | bigger connectors     |
| 4  | 🟠   | D14 SS54 marginal at 8 A peak with low-duty (heating) operation                                  | swap diode            |
| 5  | 🟠   | C22 470 µF — ripple-current rating unspecified                                                   | spec change           |
| 6  | 🟠   | R5 100 mΩ is a dead component — delete                                                          | re-wire               |
| 7  | 🟠   | Q4 Vds 30 V near flyback limit — add RC snubber                                                  | 1 R + 1 C             |
| 8  | 🟠   | AMS1117-5.0 is the thermal limit on the 5 V rail if anything substantial loads it                | optional swap or delete |
| 9  | 🟡   | TPS22811 defaults ON at reset via R20 pull-up — consider inverting for safety                    | net swap              |
| 10 | 🟡   | `MOS_G` net name is misleading                                                                  | rename                |
| 11 | 🟡   | EN_TPS_JP1 / JP4 / JP5 not labelled on silkscreen                                                | silkscreen            |
| 12 | 🟡   | IRS44273 overkill — UCC27517 cheaper drop-in                                                     | cost-down             |
| 13 | 🟡   | CN1 / CN2 have flipped pinouts                                                                  | silkscreen            |
| 14 | 🟡   | No ESD on `moist` line (CN3 pin 3)                                                              | 1 TSD03               |
| 15 | 🟡   | BOM 13.9 % MPN coverage                                                                         | data-entry            |
| 16 | 🟡   | Missing PWR_FLAGs on +12V, +12V_OUT, VBUS, BB_IN                                                 | ERC cleanup           |
| 17 | 🟡   | C11 1 µF on ESP32 EN is unusually large                                                          | optional swap         |

---

# 🔴 1. Source MUX broken — TPS2121 exposed to 12 V, BB_IN unsourced

**Status:** acknowledged by client — a hand-written annotation on the schematic proposes the fix already:
> *"Replace LM66200 + AMS1117 with two SS54 diodes oring 12V and VBUS at TPS62932 input — same redundancy, fewer components, simpler design."*

**Root cause (two failures stacked):**
1. The TPS2121 OUT pin (U1.7) is wired to `+12V_OUT`. `+12V_OUT` is driven to 12 V by the Q5 RPP. **TPS2121 absolute-max OUT pin voltage = 6 V** — destroyed during the first 12 V power-on.
2. `BB_IN`, which feeds TPS62932 VIN through L1, has no upstream source (it carries only the TPS2121 IN1 pins and bulk caps). **Even if TPS2121 weren't being destroyed, the buck has no input voltage.**

So the 3.3 V rail never comes up → ESP32 never boots → no functional bring-up.

**Recommended fix (matches client's annotation, generalised):**

```
                                            ┌──── SS54 (D_new1, cathode) ────┐
                                            │                                │
              +12V_OUT (post-RPP) ──────────┤                                ├──► new BB_IN ──► L1 470 nH ──► TPS62932 VIN
                                            │                                │
                                            └──── SS54 (D_new2, cathode) ────┤
                                                                              │
              VBUS (USB 5 V) ───────────────────────────────────────────────┘
```

- Cathodes of both SS54 diodes tied together = the new BB_IN.
- Each anode is one of the two sources.
- TPS62932 input range is 3.8–30 V; with 12 V external it sees ~11.6 V; with USB-only it sees ~4.6 V — both within spec.

**Then:**
- **Delete U1 (TPS2121)** and all its surrounding divider resistors (R22, R23, R4, R10, R26, R29, R40, R39, R41), capacitor C33, status-net stubs.
- **Decide what to do with the 5 V rail** — three options:
    - **A.** Delete U16 (AMS1117-5.0) entirely. Feed HX711 directly from VBUS through JP2 (which is already designed for it). No 5 V on 12 V-only operation; HX711 only works when USB is plugged in. *Simplest, cheapest, recommended if HX711 only used during development.*
    - **B.** Keep U16 AMS1117 — at the modest 5 V load expected (<100 mA), the 0.7 W in SOT-223 is fine. Keep.
    - **C.** Replace U16 with **TPS563201DDCR** (C116592, $0.042, stock 177 k) buck for an efficient 5 V from 12 V if you ever want a substantial 5 V load.

**Recommended replacement parts:**

| Role           | Part      | LCSC    | Stock   | Price (1 pc) | Package    |
| -------------- | --------- | ------- | ------- | ------------ | ---------- |
| SS54 ×2 (OR)   | SS54      | C5204950| 87 638  | $0.07        | DO-214AB (SMC) |
| Optional buck for 5 V | TPS563201DDCR | C116592 | 177 308 | $0.04 | SOT-23-THIN-6 |

**Net effect of the rework:** −1 IC (TPS2121), −9 resistors, −1 cap; +2 diodes. **Net components: −9.** The architecture is cleaner, ratings are met, and the input-MUX automatically diode-ORs without any control IC.

---

# 🟠 2. TPS22811 load switch undersized for the 8 A future scale

**Root cause.** TI datasheet for TPS22811 states **13 V max, 4 A continuous**. The LCSC listing for C17294173 claims "16 V, 10 A" — likely peak rather than continuous. Either way, **at 8 A continuous you are at or past the IC's rating**.

**At 3 A nominal: ✔ fine.** Conduction loss = 9 × 6 mΩ = 54 mW.

**At 8 A:** conduction = 64 × 6 mΩ = 0.38 W. The 2×2 mm VQFN-10 package's θ_JA is ~80 °C/W on minimum copper. 0.38 W → 30 °C rise — survivable on adequate copper but **needs the layout to spend on it**. More importantly, **TI doesn't endorse continuous 8 A**; you'd be running outside the datasheet envelope.

**Fix options:**

- **Option A — keep TPS22811 and operate within 4 A continuous.** Cap the firmware-set TEC duty at ≤ 50 % when peltier current is 8 A peak (so RMS through the switch stays at ~4 A). Acceptable for prototype.
- **Option B — swap for a discrete P-FET load switch.** Use a logic-level P-FET like **AOD408** (LCSC C1101097, 40 V/40 A) high-side, with an INA180 (C122228, $0.14) on a 2010 sense resistor for current monitoring. No current cap. Slightly more parts than the IC.
- **Option C — delete the load switch entirely.** The TEC PWM gate (Q4) is itself the on/off control, and a fan can be PWM'd off. The TPS22811 only adds a master-disable + IMON; if you can live with software-master-disable (Q4 + Q1/Q2 off) and rely on the firmware's own current estimate from PWM duty, you save BOM. *Aggressive but valid.*

**Recommended for 8 A scale-up:** **Option B**.

| Role             | Part              | LCSC      | Stock     | Price (1 pc) | Package |
| ---------------- | ----------------- | --------- | --------- | ------------ | ------- |
| P-FET (load switch) | AOD408         | varies    | varies    | ~$0.40       | TO-252  |
| Or AO3401A for ≤ 4 A | AO3401A      | C347476   | 1 995 363 | $0.029       | SOT-23  |
| Current-sense amp | INA180A1IDBVR    | C122228   | 55 410    | $0.137       | SOT-23-5 |
| Sense resistor    | 50 mΩ 2W 2512    | C5390932  | varies    | ~$0.05       | 2512    |

---

# 🟠 3. CN9 / CN10 connectors limit to ~3 A — bottleneck for 8 A

**Root cause.** JST B2PS-VH series is rated **3 A nominal per pin** (per JST datasheet). At 3 A target, fine. At 8 A target, the connector becomes the resistive choke point (and a fire risk if poorly mated).

**Fix:** Upgrade CN9 (external 12 V in) and CN10 (peltier output) to a higher-current connector:

| Option                                | LCSC                    | Stock     | Price (1 pc) | Notes |
| ------------------------------------- | ----------------------- | --------- | ------------ | ----- |
| Phoenix MKDS 1/2-3.5 screw terminal   | C7509570 (already used as J2/J3 in older BOM) | varies | $0.50 | 8 A rated, 3.5 mm pitch |
| KF2EDGK 2P pluggable terminal block   | C8417                   | 32 000+   | $0.20        | 10 A rated, easy to plug |
| Big-pin XH (XH 2.54-2P with pins paralleled) | not recommended | — | — | XH 2.54 is ~3 A per pin too |

**Recommended:** **KF2EDGK** for both inputs and TEC output — proper pluggable terminal block, easy field-rework, 10 A rating.

---

# 🟠 4. D14 SS54 marginal at 8 A low-duty operation

**Root cause.** SS54 is **40 V / 5 A** Schottky. At 3 A and any normal duty (~50–80 %), freewheel current ≤ 2.4 A — fine. At 8 A and **low duty** (e.g. peltier in heating mode with reversed-polarity control, or sub-100 % at start-up), the freewheel current can exceed 5 A average.

**Fix:** Replace D14 with a higher-current Schottky if you want guaranteed 8 A operation in any duty:

| Part        | LCSC      | Stock  | Price (1 pc) | Rating          |
| ----------- | --------- | ------ | ------------ | --------------- |
| **SBR8U60P5-7** | C460954 | 19 486 | $0.30        | 60 V, 8 A, PowerDI-5 |
| MBR1060CT   | search    | varies | ~$0.20       | 60 V, 10 A, TO-263 (bigger) |
| Or keep SS54 if firmware will never use < 50 % duty | C5204950 | 87 638 | $0.07 | 40 V, 5 A |

**Recommended:** **SBR8U60P5-7** — same footprint family, 8 A continuous, 60 V (extra Vds headroom).

---

# 🟠 5. C22 470 µF — ripple-current rating unspecified

**Root cause.** At 3 A TEC PWM, ripple current through C22 (in parallel with the TEC inductor's input) is ~0.5 A rms. At 8 A, ~1.3 A rms. Standard 470 µF radial aluminium electrolytic ripple-current ratings span 0.5–2.5 A depending on series — the current BOM doesn't specify.

**Fix:** Specify a **low-ESR / long-life series** with ≥ 2 A rms ripple:

| Part                            | LCSC      | Stock   | Price (1 pc) | Ripple rating |
| ------------------------------- | --------- | ------- | ------------ | ------------- |
| Rubycon ZLH 470 µF 25 V         | C129357   | varies  | ~$0.40       | 1.95 A rms    |
| Nichicon UCS1V471MNQ1MS 470 µF 35 V | C516585  | varies | ~$0.50  | 1.6 A rms (105 °C, 10000 hr) |
| Existing C141429 (BOM)          | C141429   | verify  | verify       | re-check datasheet — may already be fine |

Quick check before changing: open the datasheet of the existing C141429 cap. If its ripple rating ≥ 1 A rms, you're fine at the 3 A operating point; if you need 8 A, you want ≥ 2 A rms.

---

# 🟠 6. R5 100 mΩ — dead component

**Root cause.** R5 sits between `__unnamed_29` (TPS62932 VIN) and `__unnamed_30` (a 10 µF capacitor C8 and nothing else). **Nothing reads the voltage across R5.** It's a leftover from a planned input current-sense that never got connected to a comparator/amplifier.

**Fix:** Delete R5; short the trace; keep C8 (it adds bulk to the buck input).

If you genuinely want input current sense for sleep-current audit, use:

| Role           | Part              | LCSC      | Notes |
| -------------- | ----------------- | --------- | ----- |
| Sense (100 mΩ 2W 2512) | HoYLR2512-2W-100mR-1% | C5375437 | $0.05 |
| Sense amp      | INA180A1IDBVR     | C122228   | $0.14 |

But the TPS22811 already has IMON for the TEC/fan rail — **the only thing you'd add is buck-input-current monitoring**, which is rarely worth it.

---

# 🟠 7. Q4 IRF8714 Vds 30 V — flyback ringing margin

**Root cause.** Q4 absolute-max Vds = 30 V. With L4 47 µH and a fast turn-off, the drain spike from un-damped ringing can hit 25–30 V transiently. Repeated avalanche events drift Vgs(th) and eventually fail the part.

**Fix:** Add an **RC snubber** across Q4 drain-source:

```
Q4.drain ───┬─── (resistor 100 Ω, 0805 250 mW) ───┬── (capacitor 1 nF, 50 V, X7R 0805) ──── Q4.source (GND)
            │                                       │
           ...                                    ...
```

| Part      | LCSC      | Stock  | Price (1 pc) | Spec      |
| --------- | --------- | ------ | ------------ | --------- |
| 100 Ω 0805 1 % | C17630  | high   | $0.001       | 0805      |
| 1 nF 50 V X7R 0805 | C28233 | high | $0.002 | 0805 |

Verify with a scope after bring-up: if Vds peak stays under 25 V, you don't need a snubber. If it rings to 28 V+, the snubber is mandatory.

Optional upgrade: swap IRF8714 for a **40 V Vds N-FET** with similar Rds(on):

| Part           | LCSC      | Stock  | Price (1 pc) | Spec             |
| -------------- | --------- | ------ | ------------ | ---------------- |
| **AONS21357**  | C1029884  | varies | ~$0.30       | 40 V, 50 A, 2.5 mΩ, DFN5×6 |
| AOD508         | varies    | varies | ~$0.30       | 40 V, 25 A, 10 mΩ, TO-252 |

But IRF8714 + snubber is the cheapest path.

---

# 🟠 8. AMS1117-5.0 thermal limit — see also Issue #1

This becomes moot if you take Option **A** in Issue #1 (delete the 5 V LDO and feed HX711 from VBUS via JP2). Otherwise:

**Root cause.** AMS1117 SOT-223 dissipates (12 − 5) × I_5V. At 100 mA: 0.7 W (fine). At 200 mA: 1.4 W (borderline). Above 250 mA: thermal shutdown.

**Fix if you keep the LDO and want to load the 5 V rail more:** replace with a buck. The TPS563201DDCR is the easiest drop-in (you'll need to add an inductor):

| Part                | LCSC      | Stock     | Price (1 pc) | Notes |
| ------------------- | --------- | --------- | ------------ | ----- |
| TPS563201DDCR (3 A buck, 4.5–17 V in, adj.) | C116592 | 177 308 | $0.04 | SOT-23-THIN-6 |
| L (10 µH 2 A power inductor) | C167219 | varies | $0.20 | 4×4 mm |
| C_in 10 µF, C_out 22 µF | already in BOM | — | — | — |
| FB divider 33 k / 4.7 k | already in BOM | — | — | — |

Total swap cost: ~$0.30 BOM, 90 % efficient vs ~42 % for the LDO.

---

# 🟡 9. TPS22811 default-state at reset

**Root cause.** R20 (470 kΩ pull-up on the ON pin) means TPS22811 powers up **enabled** before ESP32 firmware runs. ESP32 GPIOs are high-Z at reset, so Q7 (BSS138) is off, ON stays high, TPS22811 stays on, the TEC rail is live. For a TEC controller — where you definitely don't want PWM into a TEC before the firmware is ready — **default-OFF would be safer**.

**Fix:** Two simple options:
- **Invert Q7's drive logic.** Change R49/R48 so the gate is **pulled HIGH** by default (`__unnamed_1` to +3.3 V via R48), and the ESP32 GPIO is **inverted in firmware**. When GPIO drives LOW, Q7 turns off, ON is pulled high by R20, TPS22811 enabled. When GPIO is floating at reset, R48 pulls gate HIGH, Q7 ON, ON pulled LOW, TPS22811 disabled. *Cleanest.*
- **Replace R20 with a pull-down to GND** and re-wire the Q7 to drive ON HIGH from a 3.3 V pull-up that the ESP32 can pull LOW to disable. Slightly more rework.

No new parts needed — just rewire R20 from `+12V_OUT` to GND, and adjust R48/R49 polarity.

---

# 🟡 10. Rename `MOS_G` net

Cosmetic. The net carries the gate of the Q5 reverse-polarity P-FET, **not** the TEC switching MOSFET. The name `MOS_G` made me misread the schematic on first pass (I assumed it was the peltier driver). Rename to `RPP_GATE` or `Q5_G` for the next ECO. Zero BOM impact.

---

# 🟡 11. Silkscreen for jumpers

Add silkscreen markings:
- **EN_TPS_JP1**: `BRIDGE = 3V3 UVLO @ Vin≥8V · OPEN = disable 3V3`
- **JP1**: `BRIDGE = default fsw · OPEN = R7 sets fsw`
- **JP2**: `BRIDGE LEFT = 3V3 · BRIDGE RIGHT = 5V (HX711 VCC)`
- **JP3**: `BRIDGE = VBUS-OR-5V to HX711 · CUT = isolate`
- **JP4 / JP5**: `1↔2 = bypass level-shift (3V3 HX711) · 2↔3 = level-shift to 5V HX711`

Saves debugging time. Zero BOM impact.

---

# 🟡 12. IRS44273 cost-down

IRS44273 is a 600 V half-bridge driver being used as a 3.3 V → 12 V level shifter for a single low-side N-FET. **Functional, but expensive.** The UCC27517 is a SOT-23-5 single low-side gate driver, drop-in for the same role:

| Part              | LCSC      | Stock   | Price (1 pc) | Package | Notes |
| ----------------- | --------- | ------- | ------------ | ------- | ----- |
| **UCC27517DBVR** | C99395    | 46 043  | $0.143       | SOT-23-5 | 4 A peak, 3.3 V CMOS input |
| Current IRS44273 | C126909   | varies  | ~$0.32       | SOT-23-5 | overkill but works |

**Cost-down**, not a defect. Leave for the next BOM revision.

---

# 🟡 13. CN1 / CN2 pinout flipped

CN1: pin 1 = +3.3 V, pin 3 = GND.
CN2: pin 1 = GND, pin 3 = +3.3 V.

Probably intentional to allow plug-orientation reversal at the cable, but DS18B20 cables for the two probes are not interchangeable. **Add silkscreen orientation marks** (+/− or arrows) on both connectors so the user knows which side is +3.3 V.

Zero BOM impact.

---

# 🟡 14. ESD missing on `moist` line

CN3 pin 3 (`moist`) goes straight to ESP32-S3 ADC with no ESD diode. Every other sensor line on the board has a TSD03 ESD. Add one for consistency.

| Part   | LCSC    | Stock   | Price (1 pc) | Package |
| ------ | ------- | ------- | ------------ | ------- |
| TSD03  | already on BOM (e.g. C724112) | high | $0.02 | SOD-323F |

Or use ESD9B5.0ST5G-N (C316040) DFN1006-2 if you want a low-cap part for ADC.

---

# 🟡 15. BOM 13.9 % MPN coverage

kicad-happy SS-001: 10 / 72 unique BOM lines have an MPN. Pre-fab gate requires 100 %.

**Fix.** Use the kicad-happy LCSC skill to suggest LCSC codes by value/footprint, then paste back into the schematic property fields:

```powershell
python "$env:USERPROFILE\Desktop\kicad-ai-setup\kicad-happy-repo\skills\bom\scripts\bom_manager.py" `
  suggest "$PWD\daanmem_esp32_board_FO2DABBFD842.kicad_sch" `
  --distributor lcsc --output bom_suggestions.csv
```

Then re-run `analyze_schematic.py` to confirm coverage hits 100 %. JLCPCB PCBA cannot quote without a complete BOM.

---

# 🟡 16. PWR_FLAGs missing

kicad-happy ERC complains about `+12V`, `+12V_OUT`, `VBUS`, `BB_IN` having no declared source. They are sourced externally (or, in the case of BB_IN, *will be* sourced after Issue #1 is fixed). Adding PWR_FLAGs is the standard way to tell KiCad "this rail is externally powered, stop complaining":

- Drop a `PWR_FLAG` symbol on each rail near the source.
- Re-run ERC.

Zero BOM impact, purely tooling.

---

# 🟡 17. C11 1 µF on ESP32 EN

Espressif's reference design specifies **1 nF** debounce on the EN pin. The schematic has C11 = 1 µF, which forms a 10 ms RC with R31 10 kΩ — slows the EN rise at power-up. *Doesn't break anything* (TPS62932 stabilises in << 10 ms so by the time EN rises the rail is solid), but it's outside Espressif's design.

**Fix if you want strict spec-compliance:** replace C11 with 1 nF (X7R, 50 V, 0402):

| Part            | LCSC    | Stock | Price (1 pc) |
| --------------- | ------- | ----- | ------------ |
| 1 nF 50 V X7R 0402 | C1532 | high  | $0.001       |

Otherwise leave it.

---

# Architecture-level opportunities (post-prototype, for v6)

These aren't defects; they're "if we were to rebuild this, here's how I'd do it differently".

### A1. Replace the IRS44273 + IRF8714 chain with a dedicated TEC driver IC

Today's TEC chain has:
- IRS44273 (gate driver) — $0.32
- IRF8714 (FET) — $1+
- L4 + D14 + caps + Q5 + sense resistor — $2+
- R13 + R14 + R5 + various caps

**DRV8231ADDAR** (LCSC **C5218849**, $1.40, 1 307 in stock) is a single 4.5–33 V H-bridge motor/TEC driver with **built-in current regulation, current chopping, fault output, and over-temperature shutdown**. Drops 20+ components from the BOM, gives bidirectional control (heat *and* cool the peltier, not just cool), and adds proper hardware fault handling. **About $3.50 saved per board.** For an 8 A target you might need DRV8262 or DRV8704 (higher-current siblings).

The downside: a dedicated driver is one more part to qualify, and bidirectional TEC operation needs a different mechanical setup (the peltier becomes a TEM — temperature element — that can heat or cool depending on current direction). If you only want cooling, the current low-side chopper is fine.

### A2. Move the BME280/SHT31 sensors on-board, if mechanically possible

Today they're on cables to CN4/CN5. Cables add I²C bus capacitance and act as antennas for radiated EMC. If the use case allows the sensor IC to live on the PCB (with vents/cutouts for ambient air access), you'd remove two cables, two connectors, the I²C pull-ups, and reduce EMC risk. For a chamber-based use case (probes on opposite sides of a peltier), the cables are necessary — but for ambient sensing, on-board would be cleaner.

### A3. Add a hardware UVLO supervisor on the 12 V input

The ESP32-S3 BOR (brown-out reset) watches +3.3 V. By the time +3.3 V sags, the +12 V input has been gone for a while and the buck has run out of headroom. A 12 V-side UVLO supervisor (e.g. MCP1316T with adjustable threshold) holding the MCU's EN low until +12 V is ≥ 10 V removes glitching at slow power-up. **Optional**; not a blocker.

### A4. Add a screw-terminal block for the peltier on the next rev

For lab and home use, the JST connectors on CN10 are likely to be unplugged and re-plugged dozens of times. A pluggable screw-terminal block (KF2EDGK as in Issue #3) is faster and more forgiving.

---

# CE / EMC plan (schematic-level only)

PCB layout is where most of EMC is won or lost and is **out of scope** for this review. From the schematic side:

**Things the schematic does right for EMC:**
- Input CMC (L5 ACM1211, 700 Ω @ 100 MHz) on the supply line ✓
- Input TVS (D13 SMBJ14A) ✓
- Generous bulk capacitance on +12 V (470 µF + multiples of 22 µF + 100 nF HF) ✓
- Comprehensive ESD on every external signal ✓
- USB D+/D- ESD with low-capacitance dual array (D17 ESD122) ✓
- TEC gate-drive resistor (R13 6.8 Ω) to slow edges ✓
- Fan flyback diodes (D7, D9) on inductive loads ✓
- Native USB instead of CP2102N — fewer switching domains ✓

**Things to verify at pre-compliance:**
1. **Conducted emissions 150 kHz – 30 MHz** with TEC running at worst-case duty (50 %). Expected fundamental at the PWM frequency (typically 20 kHz, so harmonics at 60/100/140 kHz are *below* 150 kHz — fortunate). HF harmonics from MOSFET ringing (10–50 MHz) need to drop ≥ 6 dB below limit.
2. **Radiated emissions 30 MHz – 1 GHz**. The TEC current loop (+12 V → caps → L4 → CN10 → external peltier → Q4 → GND) is the main emitter. Keep loop tight in layout. Antenna keep-out on ESP32-S3 module.
3. **ESD ±8 kV contact** on every accessible connector (USB-C shell, CN1–CN10, mounting holes if conductive). With TSD03 + ESD441 + ESD122 already on the board, this should pass; verify at the test house.
4. **Surge ±0.5 kV line-to-line** on 12 V input. D13 SMBJ14A should clamp; verify.

**Standards in scope:**
- EN 55032 Class B (residential conducted/radiated emissions)
- EN 55035 (immunity — ESD, surge, RF, EFT)
- EN 62368-1 (electrical safety — 12 V SELV makes this an ES1 product, very light requirements)
- EN 61000-3-2 / -3 (mains harmonics) — **exempt** at < 75 W input

**Test plan (pre-compliance):**
1. Bench bring-up at 12 V, no TEC: verify rails (+3.3 V, 5 V, +12 V_OUT, +12 V), ESP32 boots, USB enumerates.
2. Connect 4 Ω/50 W dummy resistor on CN10. Drive TEC PWM at 50 % duty. Scope Q4 Vds — verify peak ≤ 25 V (snubber check). Measure C22 ripple.
3. With LISN on the 12 V input and a spectrum analyser, sweep 150 kHz – 30 MHz at 50 % duty. Identify peaks. Iterate on input filter (more CMC inductance, X-cap, Y-cap to chassis if there's a metal enclosure).
4. With a near-field probe, scan the board for radiated hot-spots. Usually L4 and Q4 are loudest. Layout fix only.
5. ESD gun ±8 kV contact on USB-C shell, CN1–CN10. Board should keep running.
6. Surge ±0.5 kV line-to-line through a coupling network on the 12 V input. D13 should clamp; board should survive.

External lab pre-compliance day: ~£800–£1500 in the UK/EU. Highly recommended before booking full CE certification.

---

# Quick-fix BOM (cost of fixing every defect)

Assuming you do Option **A** in Issue #1 (delete LDO) and keep IRS44273 and IRF8714 (cheapest path):

| Part                       | LCSC      | Qty | Price (1 pc) | Subtotal |
| -------------------------- | --------- | --- | ------------ | -------- |
| SS54 (source-mux OR) ×2    | C5204950  | 2   | $0.07        | $0.13    |
| Snubber 100 Ω 0805         | C17630    | 1   | $0.001       | $0.001   |
| Snubber 1 nF 50 V 0805     | C28233    | 1   | $0.002       | $0.002   |
| Extra TSD03 (moist ESD)    | existing  | 1   | $0.02        | $0.02    |
| KF2EDGK terminal blocks ×2 | C8417     | 2   | $0.20        | $0.40    |
| **Net new BOM cost**       |           |     |              | **~$0.55** |
| **Net removed**            |           |     |              | TPS2121 (~$1.20), 9 resistors, 1 cap, AMS1117 (~$0.05) ≈ **−$1.50** |
| **Net board cost change**  |           |     |              | **−$1.00** per board |

Plus an SBR8U Schottky upgrade (~$0.30 more) if you want guaranteed 8 A operation.

---

# Pre-prototype checklist (ERC-clean gate)

- [ ] Source-MUX rework: TPS2121 deleted, SS54 diode OR on TPS62932 input, 5 V LDO decided (delete / keep / replace) (#1)
- [ ] R5 deleted, trace shorted (#6)
- [ ] RC snubber across Q4 (100 Ω + 1 nF) added (#7)
- [ ] CN9 / CN10 upgraded to KF2EDGK or equivalent if going to 8 A (#3)
- [ ] D14 upgraded to SBR8U if going to 8 A (#4)
- [ ] C22 ripple-current rating verified (≥ 1 A rms @ 3 A; ≥ 2 A rms @ 8 A) (#5)
- [ ] TPS22811 ON-pin polarity decided (default-OFF preferred for TEC) (#9)
- [ ] `MOS_G` renamed to `RPP_GATE` (#10)
- [ ] Silkscreen for EN_TPS_JP1, JP1–JP5, CN1/CN2 orientation marks (#11, #13)
- [ ] TSD03 added on `moist` line (#14)
- [ ] BOM MPN coverage = 100 %, suggested via kicad-happy LCSC skill (#15)
- [ ] PWR_FLAGs on +12V, +12V_OUT, VBUS, BB_IN (#16)
- [ ] KiCad ERC clean
- [ ] PCB rev sync'd with this schematic

Once the 🔴 item (#1) is closed, the board is in **good shape for a prototype build**. The architecture is sound. Most of the rest is detail polish.
