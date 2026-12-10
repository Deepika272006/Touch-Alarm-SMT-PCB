# Single-Layer vs Double-Layer PCB

## Verified Routing Statistics

| Parameter | Single Layer | Double Layer |
|---|---:|---:|
| Front copper segments | 116 | 55 |
| Back copper segments | 0 | 44 |
| Total track segments | 116 | 99 |
| Vias | 0 | 13 |
| Native KiCad design | Available | Available |
| Manufacturing files | Available | Available |

## Single-Layer Design

- Front-copper routing only.
- No vias.
- Two copper layers configured in KiCad.

## Double-Layer Design

- Front and back copper routing.
- 13 vias for interlayer connections.
- Increased routing flexibility.

## Validation

Routing statistics were extracted from the original
KiCad PCB files.

Electrical performance and manufacturing qualification
require separate verification.
