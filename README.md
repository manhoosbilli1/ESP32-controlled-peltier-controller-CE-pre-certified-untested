# v5

ESP32 board (daanmem v5 - Abdulrehman's attempt)

## At a Glance

- **Status**: Routed
- **Board size**: 109.5 x 61.14 mm
- **Layers**: 4
- **Components**: 185
- **Key ICs**:
  - U1: TPS2121RUXR
  - U3: TPS62932
  - U4: ESP32-S3-WROOM-1-N16R8
  - U5: IRS44273LTRPBF
  - U9: TPS22811LRPWR_C17294173
  - U16: AMS1117-5.0

## Schematic

![Schematic](reports/schematic.png)

Full PDF: [reports/schematic.pdf](reports/schematic.pdf)

## PCB

![3D top](reports/board-3d.png)

![3D bottom](reports/board-3d-back.png)

**Top copper**

![PCB top](reports/pcb-top.svg)

**Bottom copper**

![PCB bottom](reports/pcb-bottom.svg)

## Bill of Materials

| Refs | Value | Footprint | Qty | MPN | LCSC |
|------|-------|-----------|----:|-----|------|
| C2-C4,C8,C9,C27,C28 | 10uF | Capacitor_SMD:C_0603_1608Metric | 7 |  | [C6119887](https://www.lcsc.com/product-detail/_C6119887.html) |
| C6,C24,C29-C31,C34,C37,C42,C43 | 100nF | Capacitor_SMD:C_0402_1005Metric | 9 |  | [C131394](https://www.lcsc.com/product-detail/_C131394.html), [C14663](https://www.lcsc.com/product-detail/_C14663.html) |
| C7,C10,C26,C38-C41 | 47uF | Capacitor_SMD:CP_Elec_10x10.5 | 7 |  | [C48937556](https://www.lcsc.com/product-detail/_C48937556.html) |
| C11,C21,C33 | 1uF | Capacitor_SMD:C_0402_1005Metric | 3 |  | [C52923](https://www.lcsc.com/product-detail/_C52923.html) |
| C12 | 33nF | Capacitor_SMD:C_0603_1608Metric | 1 |  | [C21117](https://www.lcsc.com/product-detail/_C21117.html) |
| C13,C16,C18 | 100nF | Capacitor_SMD:C_0603_1608Metric | 3 |  | [C14663](https://www.lcsc.com/product-detail/_C14663.html), [C28233](https://www.lcsc.com/product-detail/_C28233.html) |
| C14 | 68pF | Capacitor_SMD:C_0402_1005Metric | 1 |  | [C76977](https://www.lcsc.com/product-detail/_C76977.html) |
| C15,C20 | 10uF | Capacitor_SMD:C_0402_1005Metric | 2 |  | [C15525](https://www.lcsc.com/product-detail/_C15525.html) |
| C17 | 47uF | Capacitor_SMD:C_0603_1608Metric | 1 |  | [C77101](https://www.lcsc.com/product-detail/_C77101.html) |
| C22 | 470uF | Capacitor_SMD:CP_Elec_10x10 | 1 |  | [C72518](https://www.lcsc.com/product-detail/_C72518.html) |
| C23 | 3.3nF | Capacitor_SMD:C_0603_1608Metric | 1 |  | [C77036](https://www.lcsc.com/product-detail/_C77036.html) |
| C25,C32,C35,C44-C46 | 22uF | Capacitor_SMD:C_2220_5750Metric | 6 |  | [C784103](https://www.lcsc.com/product-detail/_C784103.html) |
| C36 | 0.1uF | Capacitor_SMD:C_0402_1005Metric | 1 |  |  |
| CN1-CN3 | XH-3AW_C2908612 | 3p:CONN-TH_3P-P2.54_HCTL_XH-3AW | 3 | XH-3AW |  |
| CN4-CN6 | XH2.54-4AW | 4p:CONN-TH_XH2.54-4AW | 3 | XH-4AW |  |
| CN7,CN8 | XH-2AW | 2p:CONN-TH_2P-P2.50_XH-2AW | 2 | XH-2AW |  |
| CN9,CN10 | B2PS-VH | 2p_vsf:CONN-TH_B2PS-VH-LF-SN | 2 | B2PS-VH(LF)(SN) |  |
| D1,D5 | Red | Diode_SMD:D_0805_2012Metric | 2 |  | [C84256](https://www.lcsc.com/product-detail/_C84256.html) |
| D2-D4,D6 | ESD441DPLR | ESD441:X2SON-2_L0.6-W0.3-P0.35 | 4 | ESD441DPLR |  |
| D7,D9 | SS34 | Diode_SMD:D_SMA | 2 |  | [C8678](https://www.lcsc.com/product-detail/_C8678.html) |
| D8,D10-D12,D18-D27 | TSD03 | Diode_SMD:D_SOD-323 | 14 |  | [C47002840](https://www.lcsc.com/product-detail/_C47002840.html) |
| D13 | SMBJ14A | SMBJ14A:SMB_L4.6-W3.6-LS5.3-RD | 1 |  | [C29937](https://www.lcsc.com/product-detail/_C29937.html) |
| D15,D16 | SS12 | Diode_SMD:D_SMA | 2 |  | [C22452](https://www.lcsc.com/product-detail/_C22452.html) |
| D17 | ESD122DMYR | ESD122:X2SON-3_L1.3-W0.6-L | 1 | ESD122DMYR |  |
| D28 | SS1040 | Diode_SMD:D_SMB | 1 |  | [C29781473](https://www.lcsc.com/product-detail/_C29781473.html) |
| EN_TPS_JP1 | Jumper_2_Bridged | TestPoint:TestPoint_2Pads_Pitch2.54mm_Drill0.8mm | 1 |  |  |
| F1 | PTC | Fuse:Fuse_2920_7451Metric | 1 |  | [C48392676](https://www.lcsc.com/product-detail/_C48392676.html) |
| JP1 | Jumper_2_Open | TestPoint:TestPoint_2Pads_Pitch2.54mm_Drill0.8mm | 1 |  |  |
| JP3 | Jumper_2_Bridged | Jumper:SolderJumper-2_P1.3mm_Bridged_RoundedPad1.0x1.5mm | 1 |  |  |
| L1 | 470nH | Inductor_SMD:L_0402_1005Metric | 1 |  | [C5788770](https://www.lcsc.com/product-detail/_C5788770.html) |
| L2 | TMPC0624H-6R8MG-D | inductor_6.8u:IND-SMD_L7.0-W6.6 | 1 |  | [C357230](https://www.lcsc.com/product-detail/_C357230.html) |
| L4 | MDA1870-470M | 47uH_L:IND-SMD_L17.8-W16.9 | 1 | MDA1870-470M |  |
| L5 | ACM1211-701-2PL-TL01 | cmc:FILTER-SMD_4P-L12.0-W11.0-BL | 1 | ACM1211-701-2PL-TL01 |  |
| Q1,Q2 | AO3400A | Package_TO_SOT_SMD:SOT-23 | 2 |  |  |
| Q3,Q6,Q7 | BSS138 | Package_TO_SOT_SMD:SOT-23 | 3 |  |  |
| Q4 | IRF8714 | irf8714:SOIC-8_L4.9-W3.9-P1.27-LS6.0-BL | 1 |  | [C5350863](https://www.lcsc.com/product-detail/_C5350863.html) |
| Q5 | G135P04S | PCBLIB_SOIC-8_L5.0-W4.0-P1.27-LS6.0-BL_2026-04-11:SOIC-8_L5.0-W4.0-P1.27-LS6.0-BL | 1 |  | [C49109601](https://www.lcsc.com/product-detail/_C49109601.html) |
| R1 | 2kΩ | Resistor_SMD:R_0402_1005Metric | 1 |  | [C4109](https://www.lcsc.com/product-detail/_C4109.html) |
| R2,R3 | 5.1kΩ | Resistor_SMD:R_0402_1005Metric | 2 |  | [C25905](https://www.lcsc.com/product-detail/_C25905.html) |
| R4 | 18.2k | Capacitor_SMD:C_0402_1005Metric | 1 |  |  |
| R5 | 100m | Resistor_SMD:R_0402_1005Metric | 1 |  | [C713431](https://www.lcsc.com/product-detail/_C713431.html) |
| R6 | 510kΩ | Resistor_SMD:R_0402_1005Metric | 1 |  | [C11616](https://www.lcsc.com/product-detail/_C11616.html) |
| R7 | 88.7k | Resistor_SMD:R_0402_1005Metric | 1 |  | [C477808](https://www.lcsc.com/product-detail/_C477808.html) |
| R8,R14,R15,R32-R34,R37 | 4.7kΩ | Resistor_SMD:R_0402_1005Metric | 7 |  | [C25900](https://www.lcsc.com/product-detail/_C25900.html) |
| R9 | 0Ω | Resistor_SMD:R_0402_1005Metric | 1 |  | [C17168](https://www.lcsc.com/product-detail/_C17168.html) |
| R10,R23,R29,R39 | 5k | Capacitor_SMD:C_0402_1005Metric | 4 |  |  |
| R11 | 30.9k | Resistor_SMD:R_0402_1005Metric | 1 |  | [C2085168](https://www.lcsc.com/product-detail/_C2085168.html) |
| R12,R17,R25,R31,R38,R44-R47 | 10kΩ | Resistor_SMD:R_0402_1005Metric | 9 |  | [C25744](https://www.lcsc.com/product-detail/_C25744.html) |
| R13 | 6.8 | Resistor_SMD:R_0402_1005Metric | 1 |  |  |
| R16,R24 | 100Ω | Resistor_SMD:R_0402_1005Metric | 2 |  | [C25076](https://www.lcsc.com/product-detail/_C25076.html) |
| R18,R21,R27,R48 | 47kΩ | Resistor_SMD:R_0402_1005Metric | 4 |  | [C25792](https://www.lcsc.com/product-detail/_C25792.html) |
| R19 | 11k | Resistor_SMD:R_0402_1005Metric | 1 |  | [C705643](https://www.lcsc.com/product-detail/_C705643.html) |
| R20 | 470kΩ | Resistor_SMD:R_0402_1005Metric | 1 |  | [C25790](https://www.lcsc.com/product-detail/_C25790.html) |
| R22 | 63.4k | Capacitor_SMD:C_0402_1005Metric | 1 |  |  |
| R26 | 10.2k | Capacitor_SMD:C_0402_1005Metric | 1 |  |  |
| R28,R49 | 5.6kΩ | Resistor_SMD:R_0402_1005Metric | 2 |  | [C25908](https://www.lcsc.com/product-detail/_C25908.html) |
| R30 | 585 | Resistor_SMD:R_0805_2012Metric | 1 |  | [C17837](https://www.lcsc.com/product-detail/_C17837.html) |
| R35 | 100k | Resistor_SMD:R_0603_1608Metric | 1 |  |  |
| R36 | 1kΩ | Resistor_SMD:R_0402_1005Metric | 1 |  | [C11702](https://www.lcsc.com/product-detail/_C11702.html) |
| R40 | 23.7k | Capacitor_SMD:C_0402_1005Metric | 1 |  |  |
| R41 | 21.5k | Capacitor_SMD:C_0402_1005Metric | 1 |  |  |
| R42,R43 | 0R | Resistor_SMD:R_0402_1005Metric | 2 |  |  |
| R50,R51 | 10k | Resistor_SMD:R_0805_2012Metric | 2 |  |  |
| S1,S2 | Tactile Button, 160gf | PCBLIB_SW-SMD_4P-L5.1-W5.1-P3.70-LS6.5-TL_H1.5_2026-04-12:SW-SMD_4P-L5.1-W5.1-P3.70-LS6.5-TL_H1.5 | 2 |  | [C318884](https://www.lcsc.com/product-detail/_C318884.html) |
| TH1 | Thermistor_NTC | Resistor_SMD:R_0805_2012Metric | 1 |  | [C3153983](https://www.lcsc.com/product-detail/_C3153983.html) |
| TP2 | 5V | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP4 | +12V_OUT | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP5 | BB_IN | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP6 | VBUS | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP7 | FAN2 | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP8 | FAN1 | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP9 | PELTIER | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP10 | +12V | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP11 | MOS_G | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP12 | BST | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP13 | +3.3V | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP14 | RT | TestPoint:TestPoint_Pad_D1.5mm | 1 |  |  |
| TP15-TP17,TP19-TP24,TP26-TP29 | TestPoint | TestPoint:TestPoint_Pad_D1.5mm | 13 |  |  |
| U1 | TPS2121RUXR | TPS2121:VQFN-HR-12_L2.5-W2.0-P0.50-BL | 1 | TPS2121RUXR |  |
| U3 | TPS62932 | Package_TO_SOT_SMD:SOT-583-8 | 1 |  | [C3032935](https://www.lcsc.com/product-detail/_C3032935.html) |
| U4 | ESP32-S3-WROOM-1-N16R8 | RF_Module:ESP32-S3-WROOM-1 | 1 |  | [C2913202](https://www.lcsc.com/product-detail/_C2913202.html) |
| U5 | IRS44273LTRPBF | irs44273:SOT-23-5_L3.0-W1.7-P0.95-LS2.8-BR | 1 |  | [C126909](https://www.lcsc.com/product-detail/_C126909.html) |
| U9 | TPS22811LRPWR_C17294173 | tps22811:VQFN-10_L2.0-W2.0-P0.45-TL | 1 |  | [C17294173](https://www.lcsc.com/product-detail/_C17294173.html) |
| U16 | AMS1117-5.0 | Package_TO_SOT_SMD:SOT-223-3_TabPin2 | 1 |  |  |
| USB1 | TYPE-C 16P(073) | usbc_16p:USB-C-SMD_TYPE-C16PIN_C668624 | 1 |  | [C668624](https://www.lcsc.com/product-detail/_C668624.html) |
| ZD1 | MMSZ5240B | PCBLIB_SOD-123_L2.8-W1.8-LS3.7-RD_2026-04-08:SOD-123_L2.8-W1.8-LS3.7-RD | 1 |  | [C21564](https://www.lcsc.com/product-detail/_C21564.html) |

_39 of 86 line items don't have an LCSC code in the schematic - search [LCSC](https://www.lcsc.com/) or [JLC parts search](https://jlcsearch.tscircuit.com/) by MPN or footprint when sourcing._

## Files

- `daanmem_esp32_board_FO2DABBFD842.kicad_pro` - KiCad project
- `daanmem_esp32_board_FO2DABBFD842.kicad_sch` - schematic source
- `daanmem_esp32_board_FO2DABBFD842.kicad_pcb` - PCB layout source
- `reports/schematic.pdf` - full schematic (printable)
- `reports/bom.csv` - bill of materials
- `reports/pcb-top.svg`, `reports/pcb-bottom.svg` - copper artwork
- `reports/board-stats.json` - KiCad-generated board statistics

---

_Renders and metadata auto-generated by `Backup-KiCadProject.ps1` using KiCad 10.0._

