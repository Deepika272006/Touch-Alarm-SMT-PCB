# Touch Alarm with LED Indication — SMT PCB Design

Academic project — SASTRA Deemed to be University, EEE330 SMT Assembly Line, November 2026.

## Overview
An NE555-based touch-triggered alarm design with audible buzzer and visual LED indication, developed in single-layer and double-layer PCB variants.

## Circuit architecture
```mermaid
flowchart LR
 A[Touch input] --> B[NE555 timing stage]
 B --> C[Transistor driver]
 C --> D[Buzzer]
 B --> E[LED indication]
```

## Main components
| Component | Function |
| --- | --- |
| NE555PWR | Timing and trigger response |
| BC817-40 | NPN switching stage |
| LED | Visual indication |
| Buzzer | Audible indication |
| RC network | Timing and bias |
| Seven test points | Electrical access for debugging |

## PCB design comparison
Both single-layer and double-layer implementations are documented. The project explores component placement, routing, footprint selection and manufacturing-file preparation using KiCad.

## SMT engineering
The academic documentation covers solder-paste printing, component placement, reflow, SPI, AOI and design-for-manufacture, assembly and test considerations.

## Validation and limitations
The documentation distinguishes design stages from manufacturing and inspection results. Quantitative inspection measurements and final functional validation are not established by this README.

## Repository status
Native KiCad project, schematic, PCB, BOM and Gerbers are uploaded. The available layout uses front-copper routing in a two-copper-layer configuration. A separate double-layer routed source is not verified. Preview images remain pending.

- [Project file guide](Documentation/Project-Files.md)
- [PCB implementation comparison](Documentation/PCB-Comparison.md)

## Author
Deepika Suravarapu — B.Tech Electronics and Communication Engineering.
