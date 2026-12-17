# 5-Axis Laser Projection Scanner (ME 102B, Group 21)

A laser line scanner that rides on the toolhead of a **Sovol SV08** 3D printer. The printer supplies three linear axes (X, Y, Z) and a 2-DOF pan/tilt head adds the other two, so a camera and line laser can be pointed at a part from almost any angle. Scans are meant to end up as meshes in Autodesk Fusion.

This repository is the record of **how the design got there**: every CAD iteration in order, the meeting notes that drove each change, and the requirements the team set at the start.

![Final assembly](docs/img/final-assembly.png)

*Final assembly (`Assem1.SLDASM`, 7 Dec 2026): stepper pan block, encoder stand, servo tilt, electronics housing.*

**Team:** Luke Guerra, Eric Smith, Mariam Sargsyan, Jason Dang

## Start here

| If you want to… | Go to |
|---|---|
| See how the design evolved, phase by phase | [`docs/design-timeline.md`](docs/design-timeline.md) |
| Know what the scanner was supposed to do | [`docs/requirements.md`](docs/requirements.md) |
| Read the meeting notes (summarised) | [`meeting-notes/`](meeting-notes/README.md) |
| Open the CAD | [`cad/`](cad/README.md) (index of every part, with previews) |
| See what was bought | [`docs/bom.md`](docs/bom.md) |
| Motor control firmware | [`firmware/`](firmware/README.md) |
| Camera / laser scanning software | [`software/`](software/README.md) |
| Add something to this repo (people or Claude) | [`CONTRIBUTING.md`](CONTRIBUTING.md) |
| Find the original Drive files and earlier repo | [`reference/`](reference/README.md) |

## Design evolution at a glance

```mermaid
timeline
    title From handheld idea to printer-mounted 5-axis scanner
    Sep 14 : Pitch - handheld LiDAR scanning gun
    Sep 18-29 : Enclosed turntable scanner - CAD V1 and Design Review
    Sep 24 : Advice - retrofit a 3D printer instead of building motion from scratch
    Oct 11-14 : Gimbal on Sovol SV08 - pancake pan + gimbal-motor tilt
    Nov 17-20 : Functionality check build - extruder mount, monoblock A-B
    Nov 25-Dec 1 : Nozzle-mounted head - servo tilt, one-piece housing tests
    Dec 1-7 : Final - NEMA17 belt pan, AS5600 encoders, electronics housing
```

| Phase | Dates | Concept | Key CAD |
|---|---|---|---|
| 0 | Sep 9–14 | Handheld LiDAR "scanning gun" with 2-DOF sensor head | (pitch deck sketch only) |
| 1 | Sep 18–29 | Enclosed scanner: fixed camera + laser, motorised turntable, GoRail vertical axis | CAD V1 (Drive) |
| 2 | Sep 24 | Research: modify an open-source 3D printer; 10 concepts scored | [earlier `CAD` repo](https://github.com/lukerox474-web/CAD) |
| 3 | Oct 11–14 | Retrofit Sovol SV08; pan/tilt gimbal on the toolhead | `Camera Bracket`, `Nema11 Pancake`, `Pan Shaft`, `ExtruderPlate`, `Shaft Collar` |
| 4 | Nov 17–20 | Functionality-check build | `EXTRUDERMOUNT`, `monoblock` A/B, `pancakespacer` |
| 5 | Nov 25–Dec 1 | Mount directly on the nozzle carriage; tilt moves to a servo | `nozzlemount`, `nozzlehat`, `NozzleAssem`, `ServoMount`, `monoblock_revC`, `ONEPIECETEST` A–C, `OnePiece` |
| 6 | Dec 1–7 | **Final design** | `NozzleAssem_REV_B`, `monoblock_revD`, `encoderstand`, `ENCODERCAP`, `MotorSpacer`, `Electronic Housing`, `Assem1` |

## Final design summary

| Axis | Provided by | Drive | Feedback |
|---|---|---|---|
| X, Y, Z | Sovol SV08 (stock) | printer steppers, G-code | printer |
| Pan | `monoblock_revD` on the toolhead | NEMA 17 + TMC2209, 20T/24T belt (1.2:1) | AS5600 magnetic encoder on the output shaft (`encoderstand`) |
| Tilt | `ServoMount` / `OnePiece` camera-laser housing | MS24 servo (PWM 1300–2500 µs) | AS5600 on a second I²C bus |

Controller: Adafruit ESP32 Feather V2 over USB, newline-delimited JSON commands; the printer gets G-code separately. Optics: Basler dart daA1920 camera, 8 mm lens, 520 nm TZ12X20 line laser, optional BP525 band-pass filter.

## Repository layout

```
.
├── README.md                 ← you are here
├── CONTRIBUTING.md           ← how to add work (people and Claude)
├── CLAUDE.md                 ← rules Claude follows in this repo
├── docs/
│   ├── design-timeline.md    ← every iteration, why it changed
│   ├── requirements.md       ← what we wanted the scanner to do
│   ├── bom.md                ← final and earlier parts lists
│   └── img/                  ← phase strips and final render
├── cad/
│   ├── README.md             ← part index: phase, revision, date, used-in
│   ├── solidworks/           ← all .SLDPRT / .SLDASM (flat, so references resolve)
│   └── previews/             ← preview image pulled from each CAD file
├── firmware/                 ← ESP32 motor control (pan / tilt)
├── software/                 ← camera + laser scanning, host side
├── meeting-notes/            ← one summarised file per meeting
└── reference/                ← links to Drive folders, earlier repo, firmware
```

## Conventions for new work

- **Revisions:** keep the base name and add `_revB`, `_revC`… (`monoblock_revD`). Don't overwrite a revision that was printed or presented.
- **Log it:** when a revision is made, add a row to [`cad/README.md`](cad/README.md) and a line under the right phase in [`docs/design-timeline.md`](docs/design-timeline.md) saying *what changed and why*.
- **Meetings:** add `meeting-notes/YYYY-MM-DD-topic.md` using [`meeting-notes/TEMPLATE.md`](meeting-notes/TEMPLATE.md) and link it from the index.
- **Keep CAD flat:** SolidWorks finds parts by file name in the assembly's folder, so all parts stay in `cad/solidworks/`. Organise with the index, not subfolders.
