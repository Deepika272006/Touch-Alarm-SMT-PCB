# PCB implementation comparison

The academic project describes single-layer and double-layer variants. The available KiCad 9 project declares F.Cu and B.Cu, but the inspected routed archive revisions use F.Cu tracks only and no vias. A separate double-layer routed source has not been verified.

| Aspect | Available front-routed design | Separate double-layer variant |
|---|---|---|
| Native source | Available | Not verified |
| Routing | Front copper | Not verified |
| Vias | None in inspected revisions | Not verified |
| Manufacturing outputs | Available for archived project | Not independently identified |

Do not interpret the presence of a back-copper Gerber as proof of back-copper routing.
