---
title: Bill of Materials
tags:
- tag1
- tag2
---

## Overview
The project components used in the final PCB were primarily sourced from Digi-Key, PRLTA 109 class supplies, and my personal component kit. The following Bill of Materials reflects the final hardware design and includes the components, quantities, costs, and schematic reference designators.

# Bill of Materials — Pet Feeder Light Sensor Board

| **Part Name/Description** | **Qty** | **Unit Cost** | **Total Cost** | **Manufacturer** | **Manufacturer #** | **Vendor Link** | **Datasheet Link** | **Schematic Reference Designators** |
|:---|---:|---:|---:|:---|:---|:---|:---|:---|
| Ceramic capacitor, 0.1 µF, 50V | 3 | $0.00 | $0.00 | - | - | Class kit | — | C2, C3, C9 |
| Resistor, 1 kΩ, 1/4 W, axial | 2 | $0.00 | $0.00 | — | — | Class kit | — | R10, R11 |
| Resistor, 330 Ω, 1/4 W, axial | 5 | $0.00 | $0.00 | — | — | Class kit | — | R9, R13, R14, R15, R18 |
| Resistor, 10 kΩ, 1/4 W, axial | 14 | $0.00 | $0.00 | — | — | Class kit | — | R1, R4, R6, R7, R8, R12, R16, R17, R19, R20, R21, R22, R23, R24 |
| LED, blue, 5 mm | 1 | $0.00 | $0.00 | — | — | Class kit | — | D1 |
| LED, green, 5 mm | 1 | $0.00 | $0.00 | — | — | Class kit | — | D2 |
| Tactile pushbutton, 6 mm | 2 | $0.00 | $0.00 | — | — | Class kit | — | SW3, SW4 |
| Rectifier diode, 1N4007 | 1 | $0.00 | $0.00 | Diodes Incorprated | - | Class kit | [Datasheet](https://www.diodes.com/assets/Datasheets/products_inactive_data/ds26002.pdf) | D3 |
| DC barrel jack, 2.1 mm | 1 | $0.00 | $0.00 | CUI Devices | PJ-102AH | Class kit | [Datasheet](https://www.sameskydevices.com/product/resource/pj-102ah.pdf) | J1 |
| PIC18F57Q43 Curiosity Nano | 1 | $0.00 | $0.00 | Microchip | DM164150 | Class kit | [Datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/PIC18F27-47-57Q43-Microcontroller-Data-Sheet-XLP-DS40002147.pdf) | U2 |
| 14-pin DIP IC socket | 1 | $0.00 | $0.00 | On Shore Technology | ED14DT | PRLTA 109 | [Datasheet](https://www.on-shore.com/wp-content/uploads/2015/09/ipg2.pdf) | U1 (socket) |
| Female header strip, 1×40, 2.54 mm (cut to 1×28) | 2 | $0.00 | $0.00 | — | — | PRLTA 109 | — | U2 (socket) |
| Male header strip, 1×40, 2.54 mm (cut to size) | 1 | $0.00 | $0.00 | — | — | PRLTA 109 | — | J2, J4 |
| Fuse holder, 5×20 mm, PCB mount | 1 | $0.00 | $0.00 | Keystone | 4628 | Class kit | — | F1 |
|1 A Fuse, 5x20 mm| 1| $0.00| $0.00|-|-|PRLTA 109|-|F1|
| 9V wall power supply | 1 | $0.00 | $0.00 | — | — | Class kit | — | J1 (power) |
| 2×4 IDC ribbon connector| 2 | $0.00 | $0.00 | — | — | Class kit | — | J3, J5|
| 2×4 IDC ribbon cable to teammate's board | 1 | $0.00 | $0.00 | — | — | Class kit | — | J3 or J5 (connection) |
| 5V 1.5A linear voltage regulator, TO-220 | 1 | $1.53 | $1.53 | STMicroelectronics | L7805ABV-DG | [DigiKey](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805ABV-DG/3945936) | [Datasheet](https://www.st.com/content/ccc/resource/technical/document/datasheet/41/4f/b3/b0/12/d4/47/88/CD00000444.pdf/files/CD00000444.pdf/jcr:content/translations/en.CD00000444.pdf)| U3 |
| MCP6004 quad op-amp, 14-PDIP | 1 | $0.60 | $0.60 | Microchip Technology | MCP6004-I/P | [DigiKey](https://www.digikey.com/en/products/detail/microchip-technology/MCP6004-I-P/523060) | [Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP6001-1R-1U-2-4-1-MHz-Low-Power-Op-Amp-DS20001733L.pdf) | U1 |
| CdS photoresistor, 16–33 kΩ | 3 | $0.77 | $2.31 | Advanced Photonix | PDV-P8103 | [DigiKey](https://www.digikey.com/en/products/detail/advanced-photonix/PDV-P8103/480610) | [Datasheet](https://www.advancedphotonix.com/wp-content/uploads/2015/07/DS-PDV-P8103.pdf) | R2, R3, R5 |
| PCB test point, miniature, red | 7 | $0.26 | $1.82 | Keystone | 5000 | [DigiKey](https://www.digikey.com/en/products/detail/keystone-electronics/5000/255326) | [Datasheet](https://www.keyelco.com/userAssets/file/K75p62.pdf) | TP1–TP7 |
| PCB test point, miniature, black | 1 | $0.27 | $0.27 | Keystone | 5001 | [DigiKey](https://www.digikey.com/en/products/detail/keystone-electronics/5001/255327) | [Datasheet](https://www.keyelco.com/userAssets/file/K75p62.pdf) | TP8 |
| Capacitor, 1 µF, 50V| 6 | $0.00 | $0.00 |—  | —| PRLTA 109 | - | C1, C4, C5, C6, C7, C8 |
| **Total (per board, Not including spares)** | | | **$6.53** | | | | | |

*Class kit and PRLTA 109 components are supplied at no cost. *


