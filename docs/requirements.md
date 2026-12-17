# What we wanted the scanner to do

Pulled from the pitch deck, project doc, design review, shop presentation and meeting notes. Requirements changed as the concept changed, so each one notes when it was set and whether it held.

## Problem

> Converting physical parts into editable CAD is still costly and labor-intensive. Accurate scanners are expensive and often only found in specialised shops, and parts that were never modelled in CAD (or whose files were lost between contractors) have to be redesigned by hand.
> *(Design Review, 9/29; Shop Staff Presentation, 10/11)*

**Opportunity statement (Deliverable 2):** streamline scanning and modelling 3D parts so a component can be redesigned or its design saved for later use.

**Need:** an affordable, repeatable way to turn physical parts into CAD.

## Core requirements

| # | Requirement | Set | Status in final design |
|---|---|---|---|
| R1 | Capture a part's geometry with structured light / laser triangulation (camera + line laser) | 9/14 pitch | ✅ Basler dart + 520 nm line laser |
| R2 | Get scans into **Autodesk Fusion** (via Autodesk Drive / Platform Services) without a vendor-specific scanner OS | 9/14 pitch | 🟡 Software side, see scanner_head on Drive |
| R3 | Control scanner distance and projection angle (fixed, repeatable geometry instead of handheld) | 9/18 | ✅ Printer holds the head on known X/Y/Z |
| R4 | Motorised motion with **encoder position feedback** | 9/18 (turntable), kept | ✅ AS5600 on pan and tilt outputs |
| R5 | **Five axes**: printer X/Y/Z plus two rotary axes | 10/11 | ✅ Pan (NEMA 17) + tilt (servo) |
| R6 | Wireless or single-computer control of sensors and motors from one program | 9/15 | 🟡 ESP32 over USB JSON; printer over G-code |
| R7 | Stay within budget: about **$400 camera system + $300 hardware** | 9/22 | Printer ($500) added in final BOM |
| R8 | Publish the CAD openly (e.g. GitHub) so others can print their own mounts | 10/11 | ✅ This repository |
| R9 | Mount to the printer without permanent modification | Nov (inferred from CAD, not in notes) | ✅ Clamps on the extruder (`nozzlemount`, `EXTRUDERMOUNT`) |

## Stretch goals (⭐ in the 9/18 notes)

- Adaptable platform height
- Portable design
- Stabilising base plate
- Raspberry Pi on the machine so files don't need exporting to a remote computer
- AI in the loop: object tracking, laser/aperture adjustment, next-best-view planning (pitch deck; tutor feedback "push AI harder")

## Working volume

- 9/18: 18 × 18 × 18 in enclosure
- 9/22: reduced to **12 × 12 × 12 in** (rails not included)
- 10/11 on: whatever the Sovol SV08 build volume allows; the shop presentation dimensions the gimbal + printer at 557 × 534 mm

## Measurable objective

The pitch deck left it as a template: *hold aim within [X]° across a full pan/tilt sweep, and point-cloud accuracy within [X] cm at [X] m*. **This was never filled in.** The earlier research repo suggested ±0.2 mm on a reference part as a target. Put the agreed number here if one was set.

## Functionality-check criteria (11/17)

From the 11/17 meeting, these were still being confirmed with course staff:
- Does a DC brushed motor satisfy the actuator requirement, or is a stepper/servo needed?
- Can the camera count as the digital sensor?
- Is a **laser safety switch** and a **motor-driver power switch** required?

## Team roles (9/15)

| Role | Scope | Preference stated |
|---|---|---|
| Software integration | Sensor data → Autodesk (AutoDrive / Fusion) | Eric |
| Hardware integration | Power, switches, motor + transmission, wireless motor control | Eric, Jason |
| Designer | CAD, fasteners, packaging the components | Jason |
| PM & assistant | Scope, meetings, help whichever subsystem is busiest | Luke |

In practice (from the CAD and notes): Luke led most of the later CAD, Eric the firmware and early SV08 CAD, Mariam the camera/laser selection and scan software, Jason the V1 frame.
