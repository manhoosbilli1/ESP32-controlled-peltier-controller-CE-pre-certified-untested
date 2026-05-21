# CE Technical File

**Project:** daanmem ESP32-S3 Peltier (TEC) Temperature Controller — board rev v5

> **Scope & status — read first.** This document is a **design-stage pre-compliance assessment**, not evidence of conformity. The EMC and thermal results below come from **heuristic static analysis** of the KiCad schematic and layout (kicad-happy EMC/thermal analyzers), **not from accredited-lab measurements**. No radiated/conducted emissions, immunity, or surge testing has been performed. A valid CE Technical File and Declaration of Conformity require actual test evidence (or a justified test plan under the EMC Directive). Treat this as a prioritized engineering punch-list to de-risk the board *before* it goes to a test house. This is consistent with the project's "CE pre-certified, untested" status.

## Product Identification

| Field               | Value |
| ------------------- | ----- |
| Product Name        | ESP32-S3 Peltier (TEC) Temperature Controller |
| Model / Part Number | daanmem-v5 (PCB: `daanmem_esp32_board`) |
| Revision            | v5 (routing complete, ERC/DRC clean) |
| Manufacturer        | Capistor |
| Intended Use        | Indoor benchtop / light-commercial thermoelectric temperature controller |

**Intended use & environment.** The unit is an indoor, low-voltage DC-powered controller that drives a Peltier (thermoelectric) element and cooling fans, with ESP32-S3 supervisory control and JST-XH headers for temperature/humidity/moisture sensors. It is intended for operation by a technically competent user in a residential or light-commercial *indoor* environment. All on-board rails are SELV (≤ ~12 V DC); the product is powered from USB-C / an external low-voltage DC source, so any mains-to-DC adapter carries its own CE marking and is outside the boundary of this assessment.

## Essential Requirements

Mapping of EU directive essential requirements to design evidence.

| Directive       | Applies? | Requirement                     | Harmonized Standard | Evidence / Status |
| --------------- | -------- | ------------------------------- | ------------------- | ----------------- |
| EMC 2014/30/EU  | **Yes**  | Electromagnetic compatibility (emissions + immunity) | EN 55032 Class B, EN 55035 | ⚠ Pre-compliance only — EMC risk score 43/100, 13 errors. **Lab emissions/immunity testing required.** See EMC Considerations. |
| RoHS 2011/65/EU | **Yes**  | Hazardous substance restriction | EN IEC 63000        | ☐ Pending — collect RoHS declarations for every BOM line (most LCSC parts are RoHS, but the file needs documented evidence). |
| LVD 2014/35/EU  | **Likely N/A** | Electrical safety             | EN 62368-1          | Out of scope while the product is SELV (≤ ~12 V DC, < 75 V DC). LVD applies 50–1000 V AC / 75–1500 V DC. Re-evaluate if a mains-integrated PSU is ever added. |

**Notes on applicability.**
- **EMC** is the binding directive for this board and the focus of this file. Conformity cannot be declared until measured against EN 55032 (emissions) and EN 55035 (immunity); the design assessment below identifies the dominant risk areas to fix first.
- **LVD** does not apply to a SELV DC product on its own. The external power source (USB-C charger / DC adapter) must already be CE-marked.
- **RoHS** applies. Action: assemble a compliance folder of supplier RoHS/REACH declarations keyed to the BOM, then EN IEC 63000 technical documentation can be completed.

## Harmonized Standards Applied

| Standard     | Category      | Description                                                |
| ------------ | ------------- | ---------------------------------------------------------- |
| EN 55032     | EMC emissions | Limits for electromagnetic disturbances                    |
| EN 55035     | EMC immunity  | Immunity requirements for multimedia equipment             |
| EN 62368-1   | Safety        | Audio/video, IT and communication technology equipment     |
| EN IEC 63000 | RoHS          | Technical documentation for hazardous substance assessment |

## Risk Assessment

| Hazard             | Details                                         | Risk Level | Mitigation                |
| ------------------ | ----------------------------------------------- | ---------- | ------------------------- |
| Electrical shock   | All rails SELV (≤ ~12 V DC). No mains on-board. | LOW        | SELV design; no user-accessible hazardous voltage. |
| Overheating / fire | Hottest device U16 (AMS1117-5.0 LDO), Tj ≈ 67 °C @ 25 °C ambient (margin ≈ 58 °C); board dissipation ≈ 0.8 W. PTC fuse F1 on input. | LOW | Thermal margins adequate (score 97/100). Verify Peltier-stage MOSFET/inductor temps under full load — see Thermal Analysis. |
| EMI emissions      | EMC risk score **43/100**, **13 errors** (plane gaps, missing stitching via, buck harmonics in 30 MHz–1 GHz band) + 9 unfiltered I/O ports. | **MEDIUM–HIGH** | **Not yet mitigated.** Highest CE risk on this board. Address layout/return-path and I/O filtering before emissions testing — see EMC Considerations. |
| ESD / transient immunity | Input has TVS (D13 SMBJ), CM choke (L5 ACM1211); USB/data lines have ESD arrays (D2–D4, D6 ESD441; D17 ESD122). Sensor/fan JST-XH headers (CN2/3/5/6/7/8) have **no** local ESD/filter within 25 mm. | MEDIUM | Good on input & USB; add TVS/ferrite at the unprotected external connectors for IEC 61000-4-2/-4-5 immunity. |
| Mechanical hazard  | Low-power benchtop PCB; no moving parts on-board (external fans/Peltier). | LOW | Enclosure responsibility lies with the final product integrator. |

**Risk mitigation summary.** Electrical and thermal risks are low (SELV, healthy thermal margins). The dominant CE risk is **EMC emissions/immunity**, driven by (1) switching-converter harmonics from the 2.2 MHz TPS62932 buck reaching into the EN 55032 30 MHz–1 GHz radiated test band, (2) reference-plane discontinuities that turn signal return paths into loop antennas, and (3) external I/O cables leaving the board without common-mode filtering — the classic dominant radiator. These are addressed as a prioritized action list in the EMC section.

## EMC Considerations

**Target standards:** EN 55032 Class B (CISPR 32) emissions — radiated + conducted; immunity per EN 55035 / IEC 61000-4-2 (ESD), -4-4 (EFT/burst), -4-5 (surge).
**EMC Risk Score:** **43 / 100** | **Errors:** 13 | **Warnings:** 49 | **Info:** 13 (75 findings total)
**Analyzer coverage (honesty note):** radiated EN 55032 = *minimal* (6 of 23 rule families checked), conducted = *partial*. Static analysis flags **radiation sources and structural risks**; it **cannot predict absolute dB µV/m emission levels**. EFT and surge are lab-only.

### Findings by Category

| Category          | Count | Severity Breakdown          |
| ----------------- | ----- | --------------------------- |
| Ground Plane      | 34    | 11×error, 23×warning        |
| Return Path       | 22    | 1×error, 20×warning, 1×info |
| Io Filtering      | 9     | 9×info                      |
| Clock Routing     | 4     | 4×warning                   |
| Switching EMC     | 3     | 1×error, 2×warning          |
| Emission Estimate | 2     | 2×info                      |
| EMI Filter        | 1     | 1×info                      |

### What's already good

- **Input EMI filtering:** common-mode choke **L5 (ACM1211)** + TVS **D13 (SMBJ)** on the DC input; the TPS62932 input LC filter provides ≈ 81 dB attenuation at the switching frequency (EF-002). This is the right architecture for conducted emissions.
- **ESD on input & high-speed lines:** ESD441 arrays (D2–D4, D6) and ESD122 (D17) protect USB/data; PTC fuse F1 on input.
- **4-layer stack-up** with dedicated plane layers (In1/In2.Cu) — the correct foundation for controlling return paths.

### Key emissions risks (the 13 errors)

1. **Reference-plane gaps (11× GP-001, errors).** Several nets route over voids/splits in the reference plane, so return current must detour — forming loop antennas that radiate. Worst offenders:
   - `Net-(C26-Pad1)` — **0%** plane coverage over 18.2 mm
   - `/humid1_SDA` (I²C SDA) — 78% coverage over a very long **101.9 mm** run
   - `/DS-DAT_2` — 78% over 57.0 mm; `Net-(C26-Pad2)` — 78% over 24.2 mm
   - plus `/PD_SCK`, `/PD_SCK_MCU`, `/moist`, `/BB_IN`, `Net-(U9-PGTH)`, `Net-(U1-SS)`, `Net-(U1-PR1)`
   **Fix:** ensure a continuous reference plane directly under these traces; remove plane splits/voids beneath signal routing, or bridge intentional splits with a stitching cap. Re-pour and re-check coverage.

2. **Missing return-via stitching (RP-001, error).** `/PD_SCK_MCU` changes layers (F.Cu↔B.Cu) without a ground stitching via within 1 mm, so the return current has no nearby path. **Fix:** add a ground via adjacent to each signal via on a plane-referenced net.

3. **Buck-converter harmonics in the test band (SW-001, error).** **U3 (TPS62932), 2.2 MHz**, produces 27 harmonics in 30–88 MHz (and hundreds extending above 200 MHz) — squarely inside the EN 55032 30 MHz–1 GHz radiated window. **Fix:** minimize the buck hot-loop area (input cap pads as tight as possible to VIN/GND/SW), keep the SW node small, ensure a solid plane under the converter; consider a part/option with spread-spectrum and a small ferrite/π on the output if pre-scan shows margin issues.

### Immunity & I/O (dominant radiator)

- **9× IO-001 (info):** external connectors **CN2, CN3, CN5, CN6, CN7, CN8** (sensor/fan JST-XH) have **no ferrite bead, common-mode choke, or ESD device within 25 mm**. Attached cables act as antennas for common-mode current — in practice the **single largest contributor to radiated emissions** and a weak point for ESD/EFT immunity. **Fix (high value):** add a ferrite bead (or small RC/π) and a TVS/ESD diode at each external header; this often buys the most dB of radiated-emissions headroom on a board like this.
- **Clock/SPI routing (CK-001/-003, warnings):** `/PD_SCK*` clock nets run 100% on outer (microstrip) layers and one passes within 4.1 mm of connector **CN6**, coupling harmonics onto cables. **Fix:** route clocks on an inner stripline layer where possible and keep them away from connector pin fields.
- **Board cavity resonances (EE-001):** (1,0) ≈ 645 MHz, (0,1) ≈ 1156 MHz, etc. — relevant if pre-scan shows peaks; mitigate with plane stitching vias around the board edge.

### Prioritized EMC action list (do before test-house)

1. **Add I/O filtering** (ferrite + TVS) at the 6 unfiltered external connectors — biggest radiated-emissions win.
2. **Fix the 11 plane-gap nets** — continuous reference plane under signal/clock routing; re-pour and re-run the analyzer.
3. **Add the missing stitching via** on `/PD_SCK_MCU` and audit other layer-transition nets.
4. **Tighten the TPS62932 switching loop** and add edge/area ground stitching.
5. **Move clock nets to stripline** and away from CN6.
6. Re-run `analyze_emc.py --market eu --standard cispr-class-b` and confirm the score climbs before booking a pre-scan.

## Thermal Analysis

**Thermal Score:** 97/100 | **Hottest component:** U16 (AMS1117-5.0 LDO), Tj ≈ 67 °C | **Components > 85 °C:** 0 | **Components > Tj(max):** 0 | **Ambient assumed:** 25 °C | **Estimated board dissipation:** ≈ 0.8 W

The board runs cool by static estimate. The hottest device is the **AMS1117-5.0 linear regulator (U16)** at an estimated junction temperature of ~67 °C (≈ 58 °C margin to its limit) while dropping its rail in a SOT-223 package. No component is projected above 85 °C or its Tj(max), so there is no thermal *safety* hazard for CE purposes.

**Caveat — load coverage.** This estimate assesses only steady-state device self-heating from the analyzable parts (2 components assessed). It does **not** model the **Peltier drive stage under full current** — the power MOSFETs (Q4/Q5), gate driver (U5 IRS44273), and the large output inductor **L4 (47 µH, MDA1870)** can dominate real-world heat when driving a TEC at amps. Before sign-off, bench-measure those parts at maximum Peltier load and worst-case enclosure ambient. If the LDO drop proves significant at load, consider feeding 5 V from the switcher rather than a linear regulator.


## EU Declaration of Conformity

> **DRAFT — DO NOT SIGN OR ISSUE.** A Declaration of Conformity may only be signed once the supporting evidence exists (EMC test reports / a justified technical assessment, and RoHS documentation). The EMC errors above are unresolved and **untested**, so the product is **not** demonstrably conformant yet. This block is a template for when the file is complete.

**EU DECLARATION OF CONFORMITY** *(template)*

**Manufacturer:** Capistor
**Product:** ESP32-S3 Peltier (TEC) Temperature Controller
**Model:** daanmem-v5

We declare under our sole responsibility that the product described above is in conformity with the relevant Union harmonisation legislation:

- Directive 2014/30/EU (EMC Directive) — *pending test evidence*
- Directive 2011/65/EU (RoHS Directive) — *pending supplier declarations*
- Directive 2014/35/EU (Low Voltage Directive) — *not applicable (SELV product, ≤ 75 V DC)*

Harmonized standards applied: EN 55032 Class B, EN 55035 *(see Harmonized Standards section)*

Signed: ________________  Date: ________________

Name: ________________  Position: ________________

## BOM Summary

| References                 | Value                | Footprint                                         | MPN                  | Qty |
| -------------------------- | -------------------- | ------------------------------------------------- | -------------------- | --: |
| C12                        | 33nF                 | C_0603_1608Metric                                 |                      |   1 |
| C14                        | 68pF                 | C_0402_1005Metric                                 |                      |   1 |
| C15, C20                   | 10uF                 | C_0402_1005Metric                                 |                      |   2 |
| C16, C18, C13              | 100nF                | C_0603_1608Metric                                 |                      |   3 |
| C17                        | 47uF                 | C_0603_1608Metric                                 |                      |   1 |
| C21, C11, C33              | 1uF                  | C_0402_1005Metric                                 |                      |   3 |
| C22                        | 470uF                | CP_Elec_10x10                                     |                      |   1 |
| C23                        | 3.3nF                | C_0603_1608Metric                                 |                      |   1 |
| C3, C2, C28, C9, C27 +2    | 10uF                 | C_0603_1608Metric                                 |                      |   7 |
| C35, C25, C46, C44, C45 +1 | 22uF                 | C_2220_5750Metric                                 |                      |   6 |
| C36                        | 0.1uF                | C_0402_1005Metric                                 |                      |   1 |
| C38, C7, C26, C39, C10 +2  | 47uF                 | CP_Elec_10x10.5                                   |                      |   7 |
| C43, C30, C6, C29, C24 +4  | 100nF                | C_0402_1005Metric                                 |                      |   9 |
| CN1, CN2, CN3              | XH-3AW_C2908612      | CONN-TH_3P-P2.54_HCTL_XH-3AW                      | XH-3AW               |   3 |
| CN5, CN6, CN4              | XH2.54-4AW           | CONN-TH_XH2.54-4AW                                | XH-4AW               |   3 |
| CN8, CN7                   | XH-2AW               | CONN-TH_2P-P2.50_XH-2AW                           | XH-2AW               |   2 |
| CN9, CN10                  | B2PS-VH              | CONN-TH_B2PS-VH-LF-SN                             | B2PS-VH(LF)(SN)      |   2 |
| D1, D5                     | Red                  | D_0805_2012Metric                                 |                      |   2 |
| D13                        | SMBJ14A              | SMB_L4.6-W3.6-LS5.3-RD                            | SMBJ5.0CA            |   1 |
| D16, D15                   | SS12                 | D_SMA                                             |                      |   2 |
| D17                        | ESD122DMYR           | X2SON-3_L1.3-W0.6-L                               | ESD122DMYR           |   1 |
| D18, D10, D19, D23, D22 +9 | TSD03                | D_SOD-323                                         |                      |  14 |
| D28                        | SS1040               | D_SMB                                             |                      |   1 |
| D3, D6, D2, D4             | ESD441DPLR           | X2SON-2_L0.6-W0.3-P0.35                           | ESD441DPLR           |   4 |
| D7, D9                     | SS34                 | D_SMA                                             |                      |   2 |
| F1                         | PTC                  | Fuse_2920_7451Metric                              |                      |   1 |
| JP3                        | Jumper_2_Bridged     | SolderJumper-2_P1.3mm_Bridged_RoundedPad1.0x1.5mm |                      |   1 |
| L1                         | 470nH                | L_0402_1005Metric                                 |                      |   1 |
| L2                         | TMPC0624H-6R8MG-D    | IND-SMD_L7.0-W6.6                                 |                      |   1 |
| L4                         | MDA1870-470M         | IND-SMD_L17.8-W16.9                               | MDA1870-470M         |   1 |
| L5                         | ACM1211-701-2PL-TL01 | FILTER-SMD_4P-L12.0-W11.0-BL                      | ACM1211-701-2PL-TL01 |   1 |
| Q2, Q1                     | AO3400A              | SOT-23                                            |                      |   2 |
| Q4                         | IRF8714              | SOIC-8_L4.9-W3.9-P1.27-LS6.0-BL                   |                      |   1 |
| Q5                         | G135P04S             | SOIC-8_L5.0-W4.0-P1.27-LS6.0-BL                   |                      |   1 |
| Q6, Q7, Q3                 | BSS138               | SOT-23                                            |                      |   3 |
| R1                         | 2kΩ                  | R_0402_1005Metric                                 |                      |   1 |
| R11                        | 30.9k                | R_0402_1005Metric                                 |                      |   1 |
| R13                        | 6.8                  | R_0402_1005Metric                                 |                      |   1 |
| R16, R24                   | 100Ω                 | R_0402_1005Metric                                 |                      |   2 |
| R19                        | 11k                  | R_0402_1005Metric                                 |                      |   1 |
| R2, R3                     | 5.1kΩ                | R_0402_1005Metric                                 |                      |   2 |
| R20                        | 470kΩ                | R_0402_1005Metric                                 |                      |   1 |
| R22                        | 63.4k                | C_0402_1005Metric                                 |                      |   1 |
| R26                        | 10.2k                | C_0402_1005Metric                                 |                      |   1 |
| R27, R18, R48, R21         | 47kΩ                 | R_0402_1005Metric                                 |                      |   4 |
| R29, R10, R39, R23         | 5k                   | C_0402_1005Metric                                 |                      |   4 |
| R30                        | 585                  | R_0805_2012Metric                                 |                      |   1 |
| R32, R33, R8, R37, R14 +2  | 4.7kΩ                | R_0402_1005Metric                                 |                      |   7 |
| R35                        | 100k                 | R_0603_1608Metric                                 |                      |   1 |
| R36                        | 1kΩ                  | R_0402_1005Metric                                 |                      |   1 |
*... and 34 more line items.*

## Appendix A: Schematic & Layout Drawings

Full design drawings and supporting data accompany this file in `reports/`:

- **Schematic:** [`schematic.pdf`](schematic.pdf) (printable) / [`schematic.png`](schematic.png)
- **PCB 3D render:** [`board-3d.png`](board-3d.png) (top), [`board-3d-back.png`](board-3d-back.png) (bottom)
- **Copper artwork:** [`pcb-top.svg`](pcb-top.svg), [`pcb-bottom.svg`](pcb-bottom.svg)
- **ERC / DRC reports:** [`erc-report.txt`](erc-report.txt) (0 violations), [`drc-report.txt`](drc-report.txt) (0 violations; 6 minor footprint-parity warnings)
- **Bill of materials:** [`bom.csv`](bom.csv)

## Appendix B: Analysis Provenance

| Item | Detail |
| ---- | ------ |
| Tooling | kicad-happy (EMC/PCB/thermal analyzers) + kidoc CE scaffold; KiCad 10.0 `kicad-cli` for ERC/DRC/renders |
| EMC command | `analyze_emc.py --market eu --standard cispr-class-b` |
| EMC result | 43/100 — 13 error, 49 warning, 13 info (75 findings) |
| Thermal result | 97/100 — 0 error, 1 warning, 4 info; hottest U16 ≈ 67 °C |
| Method | Static heuristic analysis of schematic + layout. **No physical EMC/immunity/thermal measurements performed.** |
| Board | 109.5 × 61.1 mm, 4-layer, 1.6 mm, 187 components, 94 nets, 251 vias |

*Generated as a pre-compliance engineering aid — not a substitute for accredited testing.*
