# Driver Drowsiness Detection

Detects driver drowsiness with a camera and TinyML on an ESP32-S3
Embedded System course project 03603323 · Group 17 · Kasetsart University, Sriracha Campus · Submitted 3–5 Nov 2026

**Team:** Built as a pair by Franknakub and Krairawee Buntud (Rommie22194). We sometimes worked together on one computer, so some shared work appears under a single account.

```
OV5640 camera → 4:3 ROI around the face → ESP-DL finds the face and eye points → 32×32 eye crop
   → INT8 CNN decides eye open/closed → eyes closed for 2 / 3 seconds, and PERCLOS
   → buzzer + LED + OLED → Trip saved to Flash → Supabase Sync → Cloud Dashboard
```

The PCB in this project is a **carrier board** and does no processing itself. The ESP32-S3-CAM module (N16R8) plugs into a 2×20 header. The board supplies power and routes the wiring to the sensors and alert parts. The camera plugs straight into the module's FPC connector, not through the PCB.

## Status (5 Nov 2026)

| Part | Status |
|---|---|
| Schematic + PCB | **v2 = final board**, manufactured and assembled, 0 DRC errors. Production files are in `hardware/fabrication/2026-10-03_v2/` |
| Firmware | `firmware/DrowsyFW` version 0.3.20-dash runs on the board |
| ML | Eye model `deep2_half_p8`, INT8, 27.5 KB, 96.2% accuracy on people the model has never seen (MRL Eye Dataset) |
| Cloud | Supabase + [Cloud Dashboard](https://franknakub.github.io/driver-drowsiness-detection/dashboard/) |
| 3D enclosure | Printed in ASA. The files sent to the print shop are in `enclosure/print/` |
| In-car test | Parked in daylight, plus one real drive (4 Nov). Results are in [ml/incar/README.md](ml/incar/README.md) |
| Main limitations | Does not work in the dark yet, because the on-board IR is not bright enough · Cannot detect the eyes when the driver turns away from the camera, and may raise a false alert |

## Repository structure

```
firmware/
  DrowsyFW/                 the real firmware (Arduino sketch) · code is in src/, split by function
  BenchTest/ DrowsinessDiag/ hardware test sketches
  tests/                    logic and Trip tests that run on a PC
  archive/                  old code
ml/
  train.ipynb               trains the eye model and converts it to INT8
  incar/                    in-car test tools and results
cloud/
  sql/                      Supabase tables, ingest RPC and RLS
  test/                     SQL tests and Dashboard preview
hardware/
  easyeda/                  EasyEDA Pro v2 project files (.epro2) · archive/ = v1
  fabrication/              Gerber + BOM + Pick and Place · archive/ = older sets
enclosure/
  cad/                      build123d scripts
  print/                    files sent to the print shop, by date
docs/
  dashboard/                Cloud Dashboard (GitHub Pages)
  status/STATUS.md          status and remaining work
  hardware/                 test wiring diagrams
  adr/                      decision records
  reviews/                  schematic and PCB reviews
  firmware-plan.html        plan for firmware, ML, web and 3D enclosure
  archive/                  early documents, kept for reference
GLOSSARY.md                 project vocabulary
```

## GPIO

```
Camera DVP:  XCLK=15 PCLK=13 VSYNC=6 HREF=7 · D0-D7=11,9,8,10,12,18,17,16 · SCCB SDA=4 SCL=5
OLED I2C:    SDA=42 SCL=1         LDR (ADC1): 3
Buzzer: 14   IR LED array: 21     Green LED: 47   Red LED: 40
```

Do not use GPIO 26–37 (Flash + Octal PSRAM inside the module) · GPIO 2 = LED on the module · GPIO 48 = WS2812 on the module

## Getting started

- Firmware: see [firmware/README.md](firmware/README.md)
- Hardware and production files: see [hardware/README.md](hardware/README.md)
- Full plan: open [docs/firmware-plan.html](docs/firmware-plan.html)
- Latest status: see [docs/status/STATUS.md](docs/status/STATUS.md)
