# Meeting 2026-11-17: functionality check plan

**Source:** [102B Meeting Doc](https://docs.google.com/document/d/13k79KuHOIKK4J1o_mgE9eUoBTiPNAtO2qaWhIHp0N7E)
**Design phase:** 4 (functionality-check build on the Sovol SV08)
**Initials:** L = Luke, M = Mariam, E = Eric

## Plan
| Day | Goals |
|---|---|
| 11/17 | Print camera + laser mounts (L); print new rig housing (L); ask Etch shop about shrink fit and shaft support (L); CAD the camera/laser system (M); fix wiring and test (E) |
| 11/18 | Assemble everything on the printer (L); cut the shaft and shrink-fit it to the pancake motor (L); command the printer (G-code) and the rig (JSON) at the same time (M); build a generic scan path (M); test movement commands (M & E) |
| 11/20 | Eric away |

## Work list
- Housing for camera and laser on the pulley rig
- Fix motor wiring
- Fit shafts to the motor at Etch (possible shrink fit); notch shafts for snap rings
- Design and print the mount that attaches the rig to the printer → became `EXTRUDERMOUNT` and `monoblock` (11/19)
- Software: printer moves by **G-code**, the rig by separate **.json** commands, so the rig moves independently of the printer
- Enclosure around the printer for low light

## Questions for course staff
- Does a DC brushed motor count? What exactly do they want to see?
- Can the camera count as the digital sensor?
- Laser safety switch? Motor-driver power switch?
