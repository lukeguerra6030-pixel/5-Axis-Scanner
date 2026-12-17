# Software: camera and laser scanning

Host-side code that runs a scan: moves the printer (G-code) and the scan head (JSON to the ESP32), triggers the camera and laser, and turns images into a point cloud or mesh for Fusion.

## What goes here

```
software/
├── scanner_head/        ← current scan software (from scanner_head_v15.zip)
├── calibration/         ← camera intrinsics, laser plane, axis calibration
├── examples/            ← small scripts, e.g. scanner_client.py
└── README.md
```

- Put a `requirements.txt` (or `pyproject.toml`) next to anything Python, and a short "how to run" section in this README.
- Don't commit captured images, point clouds or meshes bigger than a few MB. Link to them on Drive instead, or ask before setting up Git LFS.
- Don't commit API keys or Autodesk credentials. Use environment variables.

## Hardware this talks to

- Camera: Basler dart daA1920-160um, 8 mm lens, optional BP525 band-pass filter
- Laser: TZ12X20 520 nm line laser
- Printer: Sovol SV08 (G-code)
- Scan head: ESP32 firmware in [`../firmware`](../firmware/README.md) (USB, 115200 baud, newline-delimited JSON)

## Change log

| Date | Who | Change | Why |
|---|---|---|---|
|  |  |  |  |
