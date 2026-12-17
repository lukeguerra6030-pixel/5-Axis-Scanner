# Firmware: motor control

ESP32 code that drives the two rotary axes (pan and tilt) on the scan head. The printer's X/Y/Z are driven by the Sovol SV08's own firmware over G-code and don't belong here.

## What goes here

```
firmware/
├── ME102B_Gimbal_Final/     ← final sketch (Arduino folder: .ino + .h/.cpp + docs)
├── archive/                 ← earlier sketches kept for the record
│   ├── ME102B_Gimbal_Test/
│   ├── ME102B_Pan_Spin/
│   ├── ME102B_Scanner/
│   └── ME102B_Controller/
└── README.md
```

- One folder per Arduino sketch, named the same as its `.ino` (Arduino requires this).
- Keep the docs that belong to a sketch (bring-up, commissioning, protocol guide) inside its folder.
- Don't commit build output, `__pycache__/` or `.pyc` files.

## Final setup (12/7), for reference

| | Pan | Tilt |
|---|---|---|
| Actuator | NEMA 17 stepper, 20T/24T belt (1.2:1) | MS24 servo |
| Driver | TMC2209, 1/16 microstep (STEP 26, DIR 25, EN 4) | PWM on GPIO 27, 1300–2500 µs, zero 1600 µs |
| Feedback | AS5600 on I²C 0 (SDA 22 / SCL 20) | AS5600 on I²C 1 (SDA 32 / SCL 33) |

Board: Adafruit ESP32 Feather V2, Arduino ESP32 core 3.3.8, ArduinoJson 7.4.3. Host link: USB at 115200 baud, newline-delimited JSON.

## When you change something

Add a line to the **Change log** below saying what changed and why, and if it affects the hardware (pins, ratios, motors), also update [`../docs/design-timeline.md`](../docs/design-timeline.md).

## Change log

| Date | Who | Change | Why |
|---|---|---|---|
|  |  |  |  |
