# Reference: where everything else lives

## Google Drive: *5-axis Laser Projection Scanner (Group 21)*
| Folder / file | What's there |
|---|---|
| [CAD → Final CAD](https://drive.google.com/drive/folders/1RNhVLFCNqcDX1eNiyReYH-a6hRttk_DR) | Source of the final parts in `cad/solidworks/` |
| [CAD → Full Mount (OLD)](https://drive.google.com/drive/folders/1K1_i0koigydmJPcEonftffKrf8IJ9OlA) | Zip of the October SV08 gimbal assembly |
| [CAD → Redone CAD (old)](https://drive.google.com/drive/folders/19LE7m5sxSe7L5YHfMte437QBGTJJtK0k) | Eric's October SV08 CAD incl. Sovol frame and vendor STEP files |
| [CAD → CAD V1 (old)](https://drive.google.com/drive/folders/1BawlCMLUfY9gM0YEV5b6H3c9_aXll8Te) | Jason's turntable / GoRail drafts v1–v2 |
| [scanner_head_v15.zip](https://drive.google.com/file/d/1iZ90oX_GXjpUGkRfvIVA1SC68b7aKHsT) | Latest scan-head software (12/16) |
| [Meetings & Presentations](https://drive.google.com/drive/folders/1dweEgTPcJVm23_oBRFK23i7T7KG7cGJX) | Pitch deck, Design Review, Shop Staff Presentation, meeting doc |
| [Parts/Costs](https://drive.google.com/drive/folders/17LWYGyQiSFe_7EVhZF02McPl_q-ROHOi) | Info Sheet (BOM) and receipts |
| [Software → ESP32](https://drive.google.com/drive/folders/11cZ6U_h9lcfVKrSykcUb-2PBisgaH7rp) | Firmware: *ME102B_Gimbal_Final* (final), Gimbal_Test, Pan_Spin, older Scanner/Controller sketches |
| [Pics/Vids](https://drive.google.com/drive/folders/1V_dpg-3DaCQUGINchw8P5H-Xzbc-QlST) | Build photos and test videos (Nov 9, Nov 21) |

## Earlier GitHub repository
- [lukerox474-web/CAD](https://github.com/lukerox474-web/CAD) (9/24): open-source research, ten scored concepts, and a parametric CadQuery trunnion-table design on an Ender-3. Phase 2 of the [timeline](../docs/design-timeline.md).

## Final firmware at a glance (*ME102B_Gimbal_Final*, 12/7)
- Board: Adafruit ESP32 Feather V2, Arduino core 3.3.8, ArduinoJson 7.4.3, USB at 115200 baud, newline-delimited JSON.
- Pan: TMC2209 STEP/DIR (GPIO 26/25, enable 4), 1/16 microstep, 1.2:1 ratio, AS5600 on I²C 0 (SDA 22 / SCL 20), closed loop with stall recovery.
- Tilt: MS24 servo PWM on GPIO 27, 1300–2500 µs window, zero at 1600 µs; AS5600 on I²C 1 (SDA 32 / SCL 33).
- Browser dashboard for bench testing; calibration saved to flash.
