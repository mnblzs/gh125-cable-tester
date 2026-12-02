# GH125 Series Harness Pinout Tester

[简体中文](README.md) | **English**

A GH125-series harness test tool for day-to-day robot maintenance and debugging. It helps check wire continuity and pin order, reducing the effort of probing pins one by one with a multimeter. Connector orientation and pin numbering must be taken from the engineering drawings.

## 1. Main Functions and Hardware

| Item | Configuration / purpose |
| --- | --- |
| Application | Robot harness repair and inspection |
| Connector series | GH125 |
| Primary use | Wire continuity and pinout checking |

### Schematic Component and Connector Index

| Ref. | Project annotation |
| --- | --- |
| U1 | TP4059, charging circuit device |
| USB1 | TYPE-C 6P(073) |
| CN1, CN2 | GH125-S04DCA-00, 4-pin |
| CN3, CN4 | GH125-S02CCA-00, 2-pin |
| X1, X2 | GH125 6-pin, different footprint variants |
| X3, X4 | GH125-S07CCA-00, 7-pin |
| CN5 | A1251WR-S-4P-LCP |
| SW1 | MST22D18G2 |

The connector part numbers include vertical and horizontal mounting variants; the same pin count does not mean they are interchangeable. The tool checks connection relationships only — it is not a substitute for withstand-voltage, insulation, current-carrying or high-speed communication tests on a harness.

## 2. Files

- [Full EasyEDA Pro project](hardware/%E5%B8%B8%E7%94%A8gh125%E7%B3%BB%E5%88%97%E6%8E%A5%E5%8F%A3%E7%BA%BF%E5%BA%8F%E6%A3%80%E6%B5%8B.epro2): schematics, PCB and associated design resources.
- [Original open-source project](https://oshwhub.com/donnan/chang-yong-gh125-xi-lie-jie-kou-xian-xu-jian-ce): original description and platform attachments.
- [Schematic component index](docs/hardware-guide.md): part numbers and hand-entered values by reference designator.
- [Component list CSV](hardware/component-list.csv): for filtering and checking purchasing information.
- [LICENSE](LICENSE): full CERN-OHL-S v2 license text.

The project was exported from EasyEDA Pro 4.1.97 in .epro2 format. Import the project file in the Pro edition to view the schematic and PCB. Web-page attachments are not part of the .epro2 export; they remain available from the original project link above.

## Repository Structure

```text
gh125-cable-tester/
├── README.md                              # Project documentation (Chinese)
├── README_EN.md                           # English README (this file)
├── LICENSE                                # CERN-OHL-S-2.0 license text
├── NOTICE                                 # Copyright, license notice and sources
├── SHA256SUMS                             # Checksums for design files
├── docs/
│   └── hardware-guide.md                  # Component index by ref (part no. / value / LCSC no.)
└── hardware/
    ├── component-list.csv                 # Component list exported from EasyEDA
    └── 常用gh125系列接口线序检测.epro2      # EasyEDA Pro project (schematic + PCB)
```

`docs/` holds reading material; `hardware/` holds the project and BOM that can be imported and ordered directly. Verify checksums with `sha256sum -c SHA256SUMS`.

## 3. Replication and Use

1. Import the project and check the schematic, PCB revision, part numbers and footprints.
2. Verify supply polarity, signal levels and connector orientation against schematic pin numbers; do not rely on wire colour or photos alone.
3. Run ERC and DRC before fabrication; review board outline, hole positions and manufacturing parameters.
4. After assembly, check for shorts and component orientation first; confirm the supply is correct before connecting external equipment and validating functions one by one.

Disconnect the harness under test from the robot, power supply and all other equipment before testing. Validate each channel with a known-good harness first; do not infer current-carrying capability or signal integrity from the indicator results alone.

### Recommended Debug Records

Record the PCB revision, actual MCU and oscillator, supply voltage, firmware version, wiring photos and test results. When reporting problems, include reference designators, reproduction steps and expected/observed behaviour.

### File and Verification Status

This release covers project archiving, component attribute cleanup and documentation. No standalone Gerbers, schematic PDF or full board test report is included; export manufacturing files from the EDA tool after reviewing the project. No physical power-up, accuracy, communication or protection testing was performed for this release.

## 4. Open Source License

Copyright (C) 2026 mnblzs（东南）

The original design files and accompanying documentation in this project that the author is entitled to license are released under the **CERN Open Hardware Licence Version 2 – Strongly Reciprocal (CERN-OHL-S-2.0)**. The full text is in [LICENSE](LICENSE). Source location: this repository and the original project link above.

Use, study, modification, manufacturing and commercial use are permitted under the license. When redistributing source files or related products, retain notices, provide the applicable complete source, and meet the modification-notice and strong-reciprocity requirements; the license text governs the exact conditions.

Third-party code, component libraries, footprints, models, markings and reference designs remain subject to their own licenses and are not automatically relicensed by this repository's adoption of CERN-OHL-S v2. Existing third-party notices must be preserved.

## 5. Project Notes and Scope of Use

This is an early personal learning and practice project, shared here mainly as hardware design files and functional documentation. Given the experience level at the time, the circuit design, component selection, file annotations and documentation may contain oversights; comments and corrections are welcome.

Functional descriptions explain hardware structure and design intent. They do not represent verification of whole-board performance, reliability or fitness for a particular application. Nominal device values and design settings are not measured specifications, and the released project does not imply production readiness. Before replicating, modifying or using it in a real product, verify it against the actual load and environment.

To the extent permitted by applicable law, the project is provided "as is"; warranty and liability limitations are governed by the CERN-OHL-S v2 text and applicable law.

## 6. Discussion and Acknowledgements

Design inspiration came from 月亮管理员小胡's [cable tester](https://oshwhub.com/jic-h/shu-ju-xian-ce-shi-qi); thanks to the original author. The original project specifically notes that the horizontal-mount connector soldered on the cover photo was a temporary display choice — when replicating, check the vertical-mount connector and the actual mating orientation against the design.

If a reference is missing, a statement is inappropriate, or ownership is in question, please point to the specific file and source so it can be checked and corrected promptly. Issues, suggestions and ideas for discussion are welcome via GitHub Issues.

## Related Repositories

Other hardware projects in the same series share the same structure, license and organization:

- [`stm32f4-dev-board`](https://github.com/mnblzs/stm32f4-dev-board) — 2025 season infantry robot STM32F407 development board (ME3121 / AMS1117 supply, SN65HVD232D CAN)
- [`mt6835-magnetic-encoder`](https://github.com/mnblzs/mt6835-magnetic-encoder) — RM25 engineering robot MT6835 magnetic encoder module (STM32F103 acquisition, CAN output)
- [`usb3-redriver-pi3eqx7502`](https://github.com/mnblzs/usb3-redriver-pi3eqx7502) — USB 3.0 long-cable repeater board (PI3EQX7502, DIP-switch EQ / DE)
- [`solar-car-hardware`](https://github.com/mnblzs/solar-car-hardware) — 2024 solar car three-board solution (CN3305 charging / supercapacitor storage / TPS63070 + DRV8837 control board)
