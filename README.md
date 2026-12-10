# Touch Alarm - Single and Double Layer SMT PCB Design

## Project Overview

An NE555-based touch alarm circuit with buzzer and LED
indication, implemented using two PCB routing approaches.

## Author

- Deepika Suravarapu
- SASTRA Deemed to be University
- Electronics and Communication Engineering

## Circuit Architecture

```mermaid
flowchart TD
    A[Touch Input] -->|Trigger Signal| B[NE555 Timer]
    B -->|Output Signal| C[Transistor Driver]
    B --> D[LED Indicator]
    C --> E[Buzzer]

    style A fill:#475569,color:#fff,stroke:#334155
    style B fill:#2563eb,color:#fff,stroke:#1d4ed8
    style C fill:#0d9488,color:#fff,stroke:#0f766e
    style D fill:#d97706,color:#fff,stroke:#b45309
    style E fill:#0d9488,color:#fff,stroke:#0f766e
```

The touch input triggers the NE555 timer. The timer output
controls the transistor-driven buzzer and LED indicator,
providing audible and visual alarm indications.


## PCB Design Comparison

| Parameter | Single Layer | Double Layer |
|---|---:|---:|
| Front copper segments | 116 | 55 |
| Back copper segments | 0 | 44 |
| Total track segments | 116 | 99 |
| Vias | 0 | 13 |

The single-layer design uses front-copper routing only,
with two copper layers configured in KiCad.

The double-layer design uses both copper layers.

## Single-Layer PCB

- [Design Files](Single-Layer/Design/)
- [Gerber Files](Single-Layer/Gerber/)
- [Bill of Materials](Single-Layer/BOM/)

## Double-Layer PCB

- [Design Files](Double-Layer/Design/)
- [Gerber Files](Double-Layer/Gerber/)
- [Bill of Materials](Double-Layer/BOM/)


## PCB Design Gallery


### 3D Top Views

| Single Layer | Double Layer |
|---|---|
| ![Top](Single-Layer/Images/3D-Top.png) | ![Top](Double-Layer/Images/3D-Top.png) |

### 3D Bottom Views

| Single Layer | Double Layer |
|---|---|
| ![Bottom](Single-Layer/Images/3D-Bottom.png) | ![Bottom](Double-Layer/Images/3D-Bottom.png) |

### Front Copper Routing

| Single Layer | Double Layer |
|---|---|
| ![Front](Single-Layer/Images/PCB-Front.svg) | ![Front](Double-Layer/Images/PCB-Front.svg) |

### Back Copper Routing

| Single Layer | Double Layer |
|---|---|
| ![Back](Single-Layer/Images/PCB-Back.svg) | ![Back](Double-Layer/Images/PCB-Back.svg) |

### Circuit Schematics

- [Single-Layer Schematic](Single-Layer/Images/Schematic.svg)
- [Double-Layer Schematic](Double-Layer/Images/Schematic.svg)

## Engineering Skills

- Schematic capture
- PCB layout and routing
- SMT component selection
- Footprint assignment
- Via placement
- Gerber and drill file generation
- DFM, DFA and DFT
- SMT assembly and inspection planning

## Software

KiCad 9.0

## Technical Documentation

- [Project File Guide](Documentation/Project-Files.md)
- [PCB Comparison](Documentation/PCB-Comparison.md)
- [Circuit Working](Documentation/Circuit-Working.md)
- [SMT Assembly Process](Documentation/SMT-Assembly-Process.md)
- [DFM DFA DFT](Documentation/DFM-DFA-DFT.md)

## Validation and Limitations

Routing statistics were verified from the native PCB files.
Electrical qualification requires separate verification.

BOM files and KiCad-generated design previews are available for both variants.

Custom footprint libraries and associated 3D models may be required for full reproducibility.
