# Bill of materials

Source: the **Info Sheet** spreadsheet on Drive (Parts/Costs folder). Prices are what the team recorded, before tax. Receipts are in *Parts/Costs → Reciepts* on Drive.

## Final BOM (tab "FINAL Purchase Sheet/BOM")

| Category | Part | Qty | Unit $ | Total $ | Notes |
|---|---|---|---|---|---|
| Electronics | Magnetic encoder (Adafruit #6357; AS5600 in firmware) | 1 | 5.95 | 5.95 | |
| Electronics | Servo power supply | 1 | 18.99 | 18.99 | |
| Electronics | Replacement servo | 1 | 15.59 | 15.59 | Tilt servo |
| Electronics | NEMA 17 stepper | 1 | 0.00 | 0.00 | Pan motor (on hand) |
| Electronics | TMC2209 driver | 1 | 8.95 | 8.95 | Pan driver |
| Electronics | ESP32 | 2 | 0.00 | 0.00 | ME100 kits; motor comms |
| Hardware | Shaft hub (GoBilda 1309 Sonic Hub, 8 mm) | 1 | 7.99 | 7.99 | |
| Hardware | Flanged ball bearing 8 × 14 × 5 (2-pack) | 1 | 3.99 | 3.99 | Pan and tilt bearings |
| Hardware | 8 mm shaft, 50 mm | 1 | 2.79 | 2.79 | Cut to length |
| Hardware | Shim 8 × 11 × 0.25 (12-pack) | 3 | 2.69 | 8.07 | |
| Hardware | M2 screws | 1 | 5.87 | 5.87 | Motor mounting |
| Hardware | M3 low-profile screws | 1 | 24.66 | 24.66 | Camera mounting |
| Hardware | M4 × 14 mm screws | 1 | 3.69 | 3.69 | Transmission mounting |
| Hardware | 24-tooth pulley | 1 | 11.99 | 11.99 | Pan belt drive |
| Hardware | 20-tooth pulley | 1 | 13.99 | 13.99 | Pan belt drive (1.2:1) |
| Hardware | Diametric magnet | 1 | 2.04 | 2.04 | For the magnetic encoder |
| Hardware | Wago connectors | 1 | 21.45 | 21.45 | Wiring |
| Hardware | **Sovol SV08 3D printer** | 1 | 500.00 | 500.00 | 3 of the 5 axes |
| Kit | Camera/laser housing | 1 | 0 | 0 | 3D printed, PLA |
| Kit | Bearing housing fork | 1 | 0 | 0 | 3D printed, PLA |

Optics bought earlier and carried into the final design:

| Part | Unit $ | Notes |
|---|---|---|
| Basler dart daA1920-160um, CS-mount | 289 | Camera |
| 8 mm C-mount lens (Arducam) | 50 | + C-to-CS adapter ring |
| TZ12X20-520L green line laser | 40 | 520 nm |
| MidOpt BP525 band-pass filter | 60 | Optional |

## How the BOM changed

| Stage | Motion hardware | Why it changed |
|---|---|---|
| Sep 22 (turntable, tab "Sheet1") | GoBilda lead screws + Open GoRail for height, 2× Yellow Jacket planetary gear motors with encoders, Cytron DC driver, thrust + flanged bearings | Built every axis from scratch |
| Oct 11 (gimbal, tab "Purchase Sheet/BOM") | NEMA 11 pancake (pan) + TMC2209, GM2804 gimbal motor w/ AS5048A (tilt) + DRV8313, Sonic Hub, 8 mm shaft, shaft clamp | Printer now provides X/Y/Z |
| Dec (final) | NEMA 17 (pan) on 20T/24T belt + TMC2209, servo (tilt), AS5600 + magnet | NEMA 11 burned out at ~2 A (rated 0.5 A); gimbal motor couldn't be made to work. See Phase 5–6 in the [timeline](design-timeline.md) |
