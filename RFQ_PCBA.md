# Request for Quotation – PCB fabrication and assembly (PCBA)

**Project:** GTX_PCB_ORT_001_R01 (motor controller board, revision R01)
**Customer:** Geletronix GmbH, Campusallee 24a, 51379 Leverkusen, Germany (VAT ID DE453357990)
**Contact:** Gerhard Lechner, info@geletronix.com, +49 172 2998673
**Date:** 15 December 2026

Dear Sir or Madam,

we ask for your quotation for the fabrication and turnkey assembly of the board described below.
This is the first production run of this board. All production files are in the attached archive
`GTX_PCB_ORT_001_R01_fertigung.zip`.

## 1. Quantity

**100 assembled boards.**

Please state: PCB price, component price, assembly price, tooling/stencil (one-time), and lead time.

## 2. Bare board (PCB)

| Item | Requirement |
|---|---|
| Board size | 154.0 mm × 90.0 mm, rectangular, 1 board per unit (panel is your choice) |
| Layers | 4 |
| Material | FR-4, Tg ≥ 150 °C |
| Finished thickness | 1.6 mm |
| Copper, all 4 layers | 35 µm (1 oz) finished. Inner layers must be 1 oz, not 0.5 oz – they carry motor current. |
| Stack-up | Your standard 4-layer stack-up. No impedance control. |
| Minimum track / space | 0.15 mm / 0.15 mm |
| Vias | 0.6 mm pad / 0.3 mm drill (746 pcs) and 0.8 mm / 0.4 mm (256 pcs), tented with solder mask |
| Smallest drill | 0.2 mm (36 thermal vias inside component pads, not filled) |
| Plated slots | 4 (USB-C connector shell, 0.6 mm wide) |
| Non-plated holes | 13 (8 × 3.2 mm mounting holes) |
| Copper to board edge | ≥ 0.4 mm |
| Surface finish | ENIG |
| Solder mask | Green, both sides |
| Silkscreen | White, both sides |
| Electrical test | 100 % |
| Standard | IPC-A-600 Class 2, RoHS, lead-free |

## 3. Assembly

| Item | Value |
|---|---|
| SMD parts | 304, **all on the bottom side** (file name "B" / "bottom") |
| SMD pads | 1103 |
| Through-hole parts | 16 (52 solder joints): 12 on the bottom side, 4 connectors on the top side |
| BOM lines | 107 |
| Smallest passive | 0603 |
| Fine pitch | 2 × QFN-64, 0.5 mm pitch, 9 × 9 mm, with exposed pad (STSPIN32G4); 1 × FPC connector 0.5 mm pitch, 24 pins |
| Other | 1 × ESP32-S3-WROOM-1U module; 15 × power MOSFET TDSON-8 (5 × 6 mm) |
| Solder | Lead-free (SAC305), no-clean |
| Inspection | AOI for all boards; X-ray for the two QFN-64 |
| Standard | IPC-A-610 Class 2 |

Notes:

- The top side has only 4 through-hole connectors (J1, J2, J3, J4). Their solder joints are on the bottom side, between SMD parts. We expect hand or selective soldering for them.
- 8 electrolytic capacitors (10 mm diameter, radial) and one axial power resistor (body 25 mm × 9 mm) are through-hole parts on the bottom side.
- J5 is **not populated** (marked DNP in the BOM). We solder a cable into these holes ourselves.
- No programming, no functional test, no conformal coating.

## 4. Components

Please quote **turnkey**: you buy all parts.

- The BOM file gives manufacturer and manufacturer part number (MPN) for every line.
- Semiconductors and connectors: original manufacturer part only. The main parts are also listed below.
- Resistors and ceramic capacitors: the MPN in the BOM is our proposal. You may use another brand (for example Yageo, Samsung, Murata) if value, tolerance, voltage, dielectric and package are the same.
- Electrolytic capacitors 220 µF / 63 V (C123–C126, C223–C226): Rubycon 63ZLJ220M10X16, body 10 mm × 16 mm, lead pitch 5 mm. If you propose another part: **maximum height 20 mm** above the board, low-impedance type, 105 °C.
- Please send us your sourced BOM with manufacturer part numbers for approval **before** you buy.
- If a part is not available or has a long lead time, please tell us. Do not replace it without our approval.

| Qty | Reference | Part | Manufacturer |
|---|---|---|---|
| 2 | U101, U201 | STSPIN32G4 | STMicroelectronics |
| 1 | U6 | ESP32-S3-WROOM-1U-N16R8 | Espressif |
| 13 | Q101… Q207 | BSC030N08NS5 | Infineon |
| 2 | Q1, Q4 | BSC040N10NS5 | Infineon |
| 1 | U1 | LM5060 | Texas Instruments |
| 1 | U2 | TPS54360DDA | Texas Instruments |
| 1 | U3 | LM5164DDA | Texas Instruments |
| 2 | U10, U11 | TLV75528PDBV, TLV75515PDBV | Texas Instruments |
| 1 | U7 | AP7361C-33E | Diodes Inc. |
| 1 | U102 | MCP1416 | Microchip |
| 1 | U9 | USBLC6-2SC6 | STMicroelectronics |
| 2 | L1, L2 | SRR1260-470M | Bourns |
| 1 | J6 | FH12-24S-0.5SH | Hirose |
| 1 | J7 | USB4105 (USB-C, 16 pin) | GCT |
| 2 | J1, J2 | 1-770182-1 (Mini-Universal MATE-N-LOK, 9 pos.) | TE Connectivity |
| 1 | J4 | 1-770870-1 (Mini-Universal MATE-N-LOK, 3 pos.) | TE Connectivity |
| 1 | J3 | XT60-M (PCB, vertical) | AMASS |

The complete list with MPNs is in the BOM file.

## 5. Files in the archive

| File | Content |
|---|---|
| `gerber/*.gtl, .g1, .g2, .gbl` | Copper: top, inner 1, inner 2, bottom |
| `gerber/*.gts, .gbs` | Solder mask top, bottom |
| `gerber/*.gtp, .gbp` | Solder paste top, bottom |
| `gerber/*.gto, .gbo` | Silkscreen top, bottom |
| `gerber/*.gm1` | Board outline |
| `gerber/*-PTH.drl, *-NPTH.drl` | Drill files (Excellon, mm), with drill maps as PDF |
| `bestueckung/GTX_PCB_ORT_001_R01_bom.csv` | Bill of materials with manufacturer and MPN |
| `bestueckung/GTX_PCB_ORT_001_R01_pos.csv` | Pick-and-place file (mm, both sides) |
| `ansicht/GTX_PCB_ORT_001_R01.step` | 3D model of the assembled board (STEP), for reference only |
| `ansicht/*.png` | Pictures: top, bottom, 3D views |

Layer order from top to bottom: F_Cu – In1_Cu – In2_Cu – B_Cu.

## 6. Delivery

- Delivery address: Geletronix GmbH, Campusallee 24a, 51379 Leverkusen, Germany
- Please quote DAP (delivered, duties not paid) by express courier.
- Packing: ESD bags, one board per bag.

## 7. Please answer in your quotation

1. Price and lead time for 100 boards.
2. Can you make 1 oz finished copper on the inner layers with 0.15 mm / 0.15 mm track and space?
3. Is the 0.2 mm drill for the thermal vias in pads acceptable, or do you need a larger drill?
4. Which parts have a lead time longer than 2 weeks?
5. Which data are missing for you?

Please run your DFM check and send us the result before production starts.

Thank you and best regards,

Gerhard Lechner
Geletronix GmbH
