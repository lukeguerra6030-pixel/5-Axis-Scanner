# Design timeline

How the scanner went from a handheld idea to a 5-axis head on a 3D printer. Each phase lists what was designed, the CAD that came out of it, and **why the design changed**. Dates come from the meeting notes, Drive upload dates and the created/modified dates stored inside each SolidWorks file.

> Where the notes don't say why something changed, mark the entry **_(reason not recorded)_** until someone fills it in.

---

## Phase 0: Handheld LiDAR scanning gun (Sep 9–14)

**Concept.** A one-hand, 3D-printed PLA body (about 10 in × 3 in) with a 2-DOF LiDAR + camera head on top, a joystick and button on the front, an LCD for feedback, and an ESP32, IMU, battery and two encoder motors inside. Scans would be converted to CAD in Fusion 360, partly with AI feature recognition.

**Why this concept.** In the Deliverable 3 scoring (mechanical design 20%, scan accuracy 25%, software integration 25%, portability 15%, cost 15%) the scanning gun scored 5.0 against 2.9 for a scanning robot and 3.05 for a scanning drone.

**Sources:** [ME 102B Pitch Deck](https://docs.google.com/presentation/d/1xco_oQ5EN-9Sw6bQ8Dh6-kXUN9q_Q2R2PFUAT_QQbkk), [ME102B Project doc](https://docs.google.com/document/d/105LndKQ5a2VkJON4cIemgtlUKQdGy_2fVOUxNUIGceI), [meeting 9/15](../meeting-notes/2026-09-15-roles-and-direction.md)

---

## Phase 1: Enclosed turntable scanner (Sep 18–29)

**Concept.** A "microwave" style enclosure: the camera and projector/laser sit at fixed points, and the part turns on a motorised platform with an encoder counting rotations. A lead-screw GoRail vertical axis adjusts height. Working volume first set at 18 × 18 × 18 in, then cut to 12 × 12 × 12 in (rails not included) on 9/22.

**Why it changed from Phase 0.** Fixing the scanner in an enclosure controls distance and projection angle, which a handheld device can't. Core vs stretch goals were split on 9/18 (see [requirements](requirements.md)).

**CAD.** Jason's *ME102B Project Assembly Draft* v1 → v1.1 → v2 (Sep 26 – Oct 11), with GoBilda rails, lead screws and a laser draft part. Presented at the **Design Review (9/29)**: laser module, camera, GoRail legs, worm gear, encoder motor, turntable platform, vertical rail.

**Sources:** [meeting 9/18](../meeting-notes/2026-09-18-enclosure-pivot.md), [meeting 9/22](../meeting-notes/2026-09-22-working-area-and-tasks.md), Design Review.pdf and *CAD V1 (old)* on Drive.

---

## Phase 2: "Don't reinvent the wheel" (Sep 24)

**Feedback.** The design tutor said building 3D-printer-style mechanics from scratch was reinventing the wheel, and suggested finding an open-source printer to modify into a 5-axis scanner (and pushing AI harder).

**Result.** A research pass surveyed open-source 5-axis printers and scanners (Rep5x, Open5x, OpenScan, FabScan, Ciclop/Horus…) and scored ten concepts. That work, including a parametric trunnion-table model on an Ender-3, lives in the earlier [`CAD` repository](https://github.com/lukerox474-web/CAD). The team took the core idea (use a printer for X/Y/Z, add two rotary axes) but put the rotary axes on the toolhead instead of the bed.

**Sources:** [tutor recap](../meeting-notes/2026-09-24-tutor-recap.md), [`CAD` repo README](https://github.com/lukerox474-web/CAD)

---

## Phase 3: Gimbal on a Sovol SV08 (Oct 11–14)

![Phase 3 parts](img/phase3-gimbal-on-printer.png)

**Concept.** Buy a Sovol SV08 for X/Y/Z, replace the extruder with a 2-DOF gimbal carrying the camera and laser.

| Function | Part |
|---|---|
| Pan | NEMA 11 pancake stepper, 12T → 60T gear, TMC2209 driver |
| Tilt | GM2804 brushless gimbal motor (AS5048A encoder), DRV8313 driver |
| Optics | Basler dart daA1920 + band-pass filter, TZ12X20 520 nm line laser |
| Structure | Flanged bearing / 8 mm shaft, shaft collar, extruder adapter plate |
| Control | ESP32 with Bluetooth, Adafruit magnetic encoder |

Presented to shop staff on **10/11** with a BOM and mounting zones (M2/M2.5/M3/M4). Check on the tilt motor: 250 g·cm stall torque against a 100 g rotating assembly.

**CAD (this repo):** `Camera Bracket`, `Nema11 Pancake`, `Shaft Collar` (Eric, 10/12); `ExtruderPlate`, `Pan Shaft` (Luke, 10/12–14). The full assembly (*Full Mount – OPEN THIS.SLDASM*, with the Sovol frame) is in *Redone CAD (old)* / *Full Mount (OLD)* on Drive.

**Sources:** [Shop Staff Presentation](https://docs.google.com/presentation/d/13nZus9KCigXt6EmeZohAxmqE5brOjCX3rdO-6BlJe3M), Info Sheet (second tab)

---

## Phase 4: Functionality-check build (Nov 17–20)

![Phase 4 parts](img/phase4-functionality-check.png)

**Goal.** Get a working rig on the printer for the functionality check: print camera/laser mounts and a new housing, shrink-fit the shaft to the pancake motor, cut snap-ring notches, and command the printer (G-code) and the rig (JSON) at the same time with a generic scan path.

**CAD.**
- `EXTRUDERMOUNT` (11/19): arms that hang the rig off the extruder.
- `monoblock` → `monoblock_revB` (11/19–20): a single printed block holding the pan motor and bearing.
- `pancakespacer` (11/20): spacer for the pancake motor.

**Open questions from that meeting:** does a DC brushed motor count, can the camera count as the digital sensor, and do we need a laser safety switch / motor driver power switch?

**Sources:** [meeting 11/17](../meeting-notes/2026-11-17-functionality-check.md)

---

## Phase 5: Nozzle-mounted head and servo tilt (Nov 25 – Dec 1)

![Phase 5 nozzle mount](img/phase5-nozzle-mount.png)

**Changes.**
- The head now clamps around the printer's extruder/nozzle (`nozzlemount`, `nozzlehat`, `NozzleAssem`, 11/25–29) rather than replacing it. `extruder` is a reference body of the SV08 extruder.
- **Tilt moved from the gimbal motor to a servo** (`ServoMount`, 11/29 – 12/1). **Why:** the team couldn't get the GM2804 brushless gimbal motor working, so tilt switched to a hobby servo. The final BOM lists an MS24 replacement servo and a servo power supply.
- `monoblock_revC` (11/29): reworked motor pocket and shaft bore.

![Phase 5 one-piece housing tests](img/phase5-onepiece.png)

**One-piece camera/laser housing (12/1).** Three quick test plates (`ONEPIECETEST`, `_REV_B`, `_REV_C`) changed the slot and pin hole, then `OnePiece` combined camera, laser and tilt into one printed housing.

---

## Phase 6: Final design (Dec 1–7)

![Phase 6 parts](img/phase6-final.png)

**Changes.**
- **Pan motor: NEMA 11 pancake → NEMA 17**, on a 20T/24T belt (1.2:1), with `MotorSpacer`, `NemaShaft` and `monoblock_revD` (12/4–5). **Why:** the NEMA 11 pancake (rated 0.5 A) burned out when about 2 A was run through it during testing, so it was replaced with a NEMA 17. The 12/7 firmware assumes this setup.
- **Encoders on the output shafts:** `encoderstand` + `ENCODERCAP` hold an AS5600 over a diametric magnet (12/1–6). `IMU_cap` (12/4) covers an IMU board.
- **Electronics housing:** `Electronic Housing`, `Electronic Housing Cap`, `ELECTRONICCAP` (12/3–7) for the ESP32 Feather, drivers and wiring.
- `NozzleAssem_REV_B` (12/4): sub-assembly of `OnePiece`, `ServoMount`, `encoderstand`, `monoblock_revD`, `extruder`.
- **`Assem1` (12/7): top-level final assembly** of `monoblock_revD`, `OnePiece`, `encoderstand`, `ENCODERCAP`, `MotorSpacer`, `Nema17`, `NemaShaft`, `Electronic Housing`, `ELECTRONICCAP`, `extruder`.

**Firmware that matches this CAD** (*ME102B_Gimbal_Final*, Drive, 12/7): pan on a TMC2209 at 1/16 microstepping, 1.2:1 ratio, closed loop on the AS5600; tilt on an MS24 servo, 1300–2500 µs, zero at 1600 µs; USB JSON protocol at 115200 baud. Latest scan-head software: *scanner_head_v15.zip* (12/16).

### Monoblock, all four revisions

![monoblock revisions](img/monoblock-revisions.png)

| Rev | Date | What changed |
|---|---|---|
| A `monoblock` | 11/19 | First one-piece pan block for the pancake motor |
| B `monoblock_revB` | 11/20 | Motor pocket and mounting tabs reworked |
| C `monoblock_revC` | 11/29 | Larger round bore, simplified pocket |
| D `monoblock_revD` | 12/5 | Re-sized for NEMA 17 + belt; final |

_(The "what changed" column is read from the preview images; correct it if the intent was different.)_
