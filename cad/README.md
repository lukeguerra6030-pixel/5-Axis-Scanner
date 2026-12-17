# CAD index

All SolidWorks 2023 files live flat in [`solidworks/`](solidworks) so assemblies find their parts by name. **Open `Assem1.SLDASM` for the final design.**

Previews in [`previews/`](previews) were pulled from the thumbnail stored inside each file. Dates (2026) and authors come from the file's own metadata.

| Status | Meaning |
|---|---|
| ✅ final | Part of the final design (`Assem1` or `NozzleAssem_REV_B`) |
| ⬜ superseded | Earlier iteration, kept for the record |
| 🧪 test | Fit / print test piece |
| 📐 reference | Model of a bought part or printer part, not printed |

## Assembly trees

```
Assem1.SLDASM  (final, 12/7)
├── monoblock_revD      pan block
├── Nema17 + MotorSpacer + NemaShaft   pan motor stack
├── encoderstand + ENCODERCAP         AS5600 pan encoder
├── OnePiece            camera / laser / tilt housing
├── Electronic Housing + ELECTRONICCAP
└── extruder            SV08 extruder (reference)

NozzleAssem_REV_B.SLDASM  (12/4)
├── OnePiece, ServoMount, encoderstand, monoblock_revD
└── extruder

NozzleAssem.SLDASM  (rev A, 11/29)
└── nozzlemount, nozzlehat, extruder

Shaft Collar.SLDASM  (10/12) - GoBilda vendor assembly; its STEP sub-parts are on Drive
```

## Parts by phase

### Phase 3 - Gimbal on Sovol SV08 (Oct)

| Preview | File | Status | Created → modified | By | Used in | What it is |
|---|---|---|---|---|---|---|
| <img src="previews/Camera_Bracket.png" width="120"> | [`Camera Bracket.SLDPRT`](solidworks/Camera%20Bracket.SLDPRT) | ⬜ superseded | 10-12 → 10-12 | Eric | Full Mount (Drive) | Bent bracket holding the camera on the first gimbal |
| <img src="previews/Nema11_Pancake.png" width="120"> | [`Nema11 Pancake.SLDPRT`](solidworks/Nema11%20Pancake.SLDPRT) | ⬜ superseded | 10-12 → 10-12 | Eric | Full Mount (Drive) | Vendor model, NEMA 11 pancake stepper (original pan motor) |
| <img src="previews/Shaft_Collar.png" width="120"> | [`Shaft Collar.SLDASM`](solidworks/Shaft%20Collar.SLDASM) | ⬜ superseded | 10-12 → 10-12 | Eric | Full Mount (Drive) | GoBilda 2910 clamping collar (vendor STEP sub-parts not included) |
| <img src="previews/ExtruderPlate.png" width="120"> | [`ExtruderPlate.SLDPRT`](solidworks/ExtruderPlate.SLDPRT) | ⬜ superseded | 10-12 → 10-14 | Luke | Full Mount (Drive) | Plate replacing the extruder on the SV08 carriage |
| <img src="previews/Pan_Shaft.png" width="120"> | [`Pan Shaft.SLDPRT`](solidworks/Pan%20Shaft.SLDPRT) | ⬜ superseded | 10-12 → 10-14 | Luke | Full Mount (Drive) | 8 mm pan output shaft |

### Phase 4 - Functionality-check build (Nov 17-20)

| Preview | File | Status | Created → modified | By | Used in | What it is |
|---|---|---|---|---|---|---|
| <img src="previews/EXTRUDERMOUNT.png" width="120"> | [`EXTRUDERMOUNT.SLDPRT`](solidworks/EXTRUDERMOUNT.SLDPRT) | ⬜ superseded | 11-19 → 11-19 | Luke | — | Arms hanging the rig off the extruder (functionality check) |
| <img src="previews/monoblock.png" width="120"> | [`monoblock.SLDPRT`](solidworks/monoblock.SLDPRT) | ⬜ superseded | 11-19 → 11-19 | Luke | — | Pan block, rev A |
| <img src="previews/monoblock_revB.png" width="120"> | [`monoblock_revB.SLDPRT`](solidworks/monoblock_revB.SLDPRT) | ⬜ superseded | 11-19 → 11-20 | Luke | — | Pan block, rev B |
| <img src="previews/pancakespacer.png" width="120"> | [`pancakespacer.SLDPRT`](solidworks/pancakespacer.SLDPRT) | ⬜ superseded | 11-20 → 11-20 | Luke | — | Spacer for the pancake motor |

### Phase 5 - Nozzle mount, servo tilt (Nov 25 - Dec 1)

| Preview | File | Status | Created → modified | By | Used in | What it is |
|---|---|---|---|---|---|---|
| <img src="previews/nozzlemount.png" width="120"> | [`nozzlemount.SLDPRT`](solidworks/nozzlemount.SLDPRT) | ⬜ superseded | 11-25 → 11-29 | Luke | NozzleAssem | Clamp around the nozzle with tilt arm |
| <img src="previews/nozzlehat.png" width="120"> | [`nozzlehat.SLDPRT`](solidworks/nozzlehat.SLDPRT) | ⬜ superseded | 11-29 → 11-29 | Luke | NozzleAssem | Cap that sits over the extruder |
| <img src="previews/NozzleAssem.png" width="120"> | [`NozzleAssem.SLDASM`](solidworks/NozzleAssem.SLDASM) | ⬜ superseded | 11-29 → 11-29 | Luke | — | Nozzle mount sub-assembly, rev A |
| <img src="previews/monoblock_revC.png" width="120"> | [`monoblock_revC.SLDPRT`](solidworks/monoblock_revC.SLDPRT) | ⬜ superseded | 11-19 → 11-29 | Luke | — | Pan block, rev C |
| <img src="previews/ServoMount.png" width="120"> | [`ServoMount.SLDPRT`](solidworks/ServoMount.SLDPRT) | ✅ final | 11-29 → 12-01 | Luke | NozzleAssem_REV_B | Mount for the tilt servo |
| <img src="previews/extruder.png" width="120"> | [`extruder.SLDPRT`](solidworks/extruder.SLDPRT) | 📐 reference | 11-29 → 12-01 | Luke | NozzleAssem_REV_B, Assem1 | Reference body of the SV08 extruder (not printed) |
| <img src="previews/ONEPIECETEST.png" width="120"> | [`ONEPIECETEST.SLDPRT`](solidworks/ONEPIECETEST.SLDPRT) | 🧪 test | 12-01 → 12-01 | Luke | — | Fit-test plate, rev A |
| <img src="previews/ONEPIECETEST_REV_B.png" width="120"> | [`ONEPIECETEST_REV_B.SLDPRT`](solidworks/ONEPIECETEST_REV_B.SLDPRT) | 🧪 test | 12-01 → 12-01 | Luke | — | Fit-test plate, rev B |
| <img src="previews/ONEPIECETEST_REV_C.png" width="120"> | [`ONEPIECETEST_REV_C.SLDPRT`](solidworks/ONEPIECETEST_REV_C.SLDPRT) | 🧪 test | 12-01 → 12-01 | Luke | — | Fit-test plate, rev C |
| <img src="previews/OnePiece.png" width="120"> | [`OnePiece.SLDPRT`](solidworks/OnePiece.SLDPRT) | ✅ final | 12-01 → 12-01 | Luke | NozzleAssem_REV_B, Assem1 | One-piece camera + laser + tilt housing |

### Phase 6 - Final (Dec 1-7)

| Preview | File | Status | Created → modified | By | Used in | What it is |
|---|---|---|---|---|---|---|
| <img src="previews/NozzleAssem_REV_B.png" width="120"> | [`NozzleAssem_REV_B.SLDASM`](solidworks/NozzleAssem_REV_B.SLDASM) | ✅ final | 12-01 → 12-04 | Luke | — | Head sub-assembly, rev B |
| <img src="previews/encoderstand.png" width="120"> | [`encoderstand.SLDPRT`](solidworks/encoderstand.SLDPRT) | ✅ final | 12-01 → 12-06 | Luke | NozzleAssem_REV_B, Assem1 | Stand holding the AS5600 encoder over the shaft magnet |
| <img src="previews/Electronic_Housing_Cap.png" width="120"> | [`Electronic Housing Cap.SLDPRT`](solidworks/Electronic%20Housing%20Cap.SLDPRT) | ⬜ superseded | 12-03 → 12-03 | team | — | First lid for the electronics housing (replaced by ELECTRONICCAP) |
| <img src="previews/Electronic_Housing.png" width="120"> | [`Electronic Housing.SLDPRT`](solidworks/Electronic%20Housing.SLDPRT) | ✅ final | 12-03 → 12-07 | Luke | Assem1 | Box for ESP32 Feather, drivers and wiring |
| <img src="previews/IMU_cap.png" width="120"> | [`IMU_cap.SLDPRT`](solidworks/IMU_cap.SLDPRT) | ✅ final | 12-04 → 12-04 | Luke | — | Cover plate for the IMU board (not placed in `Assem1`) |
| <img src="previews/Nema17.png" width="120"> | [`Nema17.SLDPRT`](solidworks/Nema17.SLDPRT) | 📐 reference | 12-04 → 12-04 | Luke | Assem1 | Simplified NEMA 17 body (final pan motor) |
| <img src="previews/NemaShaft.png" width="120"> | [`NemaShaft.SLDPRT`](solidworks/NemaShaft.SLDPRT) | ✅ final | 12-04 → 12-04 | Luke | Assem1 | Shaft / spacer tube on the NEMA 17 |
| <img src="previews/monoblock_revD.png" width="120"> | [`monoblock_revD.SLDPRT`](solidworks/monoblock_revD.SLDPRT) | ✅ final | 11-19 → 12-05 | Luke | NozzleAssem_REV_B, Assem1 | Pan block, rev D (NEMA 17 + belt) |
| <img src="previews/MotorSpacer.png" width="120"> | [`MotorSpacer.SLDPRT`](solidworks/MotorSpacer.SLDPRT) | ✅ final | 12-05 → 12-05 | Luke | Assem1 | Spacer under the NEMA 17 |
| <img src="previews/ENCODERCAP.png" width="120"> | [`ENCODERCAP.SLDPRT`](solidworks/ENCODERCAP.SLDPRT) | ✅ final | 12-06 → 12-06 | Luke | Assem1 | Cap over the encoder stand |
| <img src="previews/ELECTRONICCAP.png" width="120"> | [`ELECTRONICCAP.SLDPRT`](solidworks/ELECTRONICCAP.SLDPRT) | ✅ final | 12-07 → 12-07 | Luke | Assem1 | Lid for the electronics housing |
| <img src="previews/Assem1.png" width="120"> | [`Assem1.SLDASM`](solidworks/Assem1.SLDASM) | ✅ final | 12-04 → 12-07 | Luke | — | **Top-level final assembly** |

## Not in this repo (on Drive)

- **CAD V1 (old)** – Jason's turntable/GoRail assembly drafts v1–v2 (Sep 26 – Oct 11)
- **Redone CAD (old) → SOVOL CAD** – Eric's first SV08 gimbal: *Full Mount - OPEN THIS.SLDASM*, gimbal motor/laser drafts, Sovol frame and vendor STEP files
- **Full Mount (OLD)** – zipped copy of the above (19 MB)
- The earlier parametric CadQuery concept lives in the [`CAD` repo](https://github.com/lukerox474-web/CAD)

See [`../reference/README.md`](../reference/README.md) for links.
