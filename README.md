# RMCS-3303 BLDC motor drive | EAGLE to KiCad

During my hardware internship at Dazzle Robotics, I recreated the schematic of the Rhino Motion Controls RMCS-3303 brushless DC drive in KiCad and mapped components to footprints. My work focused on schematic migration. The reference drive is the Rhino Motion Controls 300 W model.

[View both sheets as a PDF](docs/schematic.pdf) · [Review footprint assignments](docs/footprints.csv) · [Read the electrical rules report](docs/erc.txt)

| 1 · Control and communications | 2 · Motor drive and feedback |
| --- | --- |
| [![STM32, power supplies and RS-485 interface](docs/sheet-1.png)](docs/sheet-1.png) | [![Gate driver, MOSFET bridge and feedback circuits](docs/sheet-2.png)](docs/sheet-2.png) |
| [Root schematic](hardware/Dazzle_project_1.kicad_sch) | [Linked child schematic](hardware/untitled.kicad_sch) |

## Reading the circuit

Start with U1, the STM32G030K6T6 on sheet 1. The surrounding blocks show the control supply, status indicators, external control signals and the SN75176AD transceiver for RS-485. Sheet 2 groups the EG2134 gate driver with six IRFB4127 MOSFETs, Q1 through Q6, arranged in three phase legs. The Hall sensor and current sensing circuits appear below the driver.

## Migration review

The exported netlist contains 146 component entries and 97 nets. Of those entries, 98 have a footprint field populated and 48 have a blank field. The [mapping table](docs/footprints.csv) preserves the schematic values, including placeholders. A populated field still needs a package and pinout check.

KiCad CLI 10.0.8 reported **0 errors and 460 warnings** in the review environment.

| Warning group | Count | Review task |
| --- | ---: | --- |
| Symbol libraries and footprint links | 369 | Restore missing libraries and verify mappings. |
| Open wire ends | 63 | Trace the endpoints against the original drawing. |
| Pin-to-pin connections | 17 | Check pin types and intended connections. |
| Isolated pin labels or conflicting label names | 10 | Verify net names across the two sheets. |
| Connected no-connect pin | 1 | Inspect IC2 hidden pin 8 on sheet 1. |

The archive contained no original EAGLE source for a net-by-net comparison. Both PCB files were empty, so this repository contains schematics only. The 300 W rating in the internship report describes the reference drive. Electrical equivalence and hardware performance remain unverified.

## Open in KiCad

Download the repository and open [Dazzle_project_1.kicad_pro](hardware/Dazzle_project_1.kicad_pro). Keep both schematic files together. The root sheet references the original filename `untitled.kicad_sch` for sheet 2.

To regenerate the PDF and electrical check from the repository root, run

```sh
kicad-cli sch export pdf -o schematic-local.pdf hardware/Dazzle_project_1.kicad_sch
kicad-cli sch erc -o erc-local.txt hardware/Dazzle_project_1.kicad_sch
```
