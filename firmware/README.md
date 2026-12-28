# Firmware

| Sketch | Purpose |
|---|---|
| `DrowsinessDiag/` | Checks Flash/PSRAM, identifies the camera model, and tests for an IR-cut filter (locks exposure, then counts bright pixels) |
| `BenchTest/` | Tests the LEDs, LDR, OLED, buzzer and IR (+ counts camera pixels) on the v1 board without the module plugged in. Wire it as in [docs/hardware/bench-wiring-v1.md](../docs/hardware/bench-wiring-v1.md) |
| `DrowsyFW/` | The real firmware: face detection (ESP-DL) + eye model + drowsiness logic + Alert + Trip saved to FFat + Sync to Supabase + Device Dashboard + OTA · no OLED yet · the plan is in [docs/firmware-plan.html](../docs/firmware-plan.html) · for the cloud side see [cloud/README.md](../cloud/README.md) |
| `archive/DrowsyFW-pio/` | First version of DrowsyFW (PlatformIO, 8 Oct, from PR #1): fixed eye box + MobileNetV2 96×96, ~3 fps · kept for reference, no longer developed, see [README](archive/DrowsyFW-pio/README.md) |

## Toolchain

- Arduino IDE 2.3.x + core `esp32 by Espressif Systems` **3.3.12**
- Board: ESP32-S3-CAM N16R8 (GOOUUU)

```bash
FQBN="esp32:esp32:esp32s3:PSRAM=opi,CDCOnBoot=cdc,FlashSize=16M,PartitionScheme=app3M_fat9M_16MB"
arduino-cli compile --fqbn "$FQBN" firmware/DrowsinessDiag
arduino-cli upload -p COM6 --fqbn "$FQBN" firmware/DrowsinessDiag
```

- **`PSRAM=opi` is required.** The N16R8 has Octal PSRAM. If it is set to QSPI, `psramFound()` returns false
- **`upload` does not compile.** After changing code, compile first, or you will flash the old binary (the sign is `No changed sectors found`)
- The `app3M_fat9M_16MB` partition works for the test sketches, but **DrowsyFW uses `PartitionScheme=custom`** with the `partitions.csv` in the sketch folder (app 6 MB × 2 + FFat ~3.9 MB), because face detection + WiFi already take 3.18 MB

### DrowsyFW code structure

```
DrowsyFW/
  DrowsyFW.ino              setup() creates the tasks
  partitions.csv            partition table, must sit at the top level of the sketch
  secrets.example.h         template for secrets.h
  src/
    core/                   settings, data types, shared state, task declarations
    vision/                 camera, face detection, eye cropping, eye model
    logic/                  drowsiness logic
    device/                 buzzer, LED, LDR, IR, OLED
    trip/                   Trip file format and saving to FFat
    net/                    WiFi, Sync, Device Dashboard
```

Arduino compiles only the top-level files and the `src/` folder, so the code must sit under `src/` · `#include` across folders uses relative paths

### DrowsyFW

```bash
cp firmware/DrowsyFW/secrets.example.h firmware/DrowsyFW/secrets.h   # then fill in the real WiFi/passwords · never commit
FQBN="esp32:esp32:esp32s3:PSRAM=opi,CDCOnBoot=cdc,FlashSize=16M,PartitionScheme=custom"
arduino-cli compile --fqbn "$FQBN" --export-binaries firmware/DrowsyFW
arduino-cli upload -p COM6 --fqbn "$FQBN" firmware/DrowsyFW      # the first time must be over USB because the partitions change
```

- Later updates can be done from the web: join WiFi `Drowsy-XXXX` → open `http://192.168.4.1/update` (user `admin`, password `OTA_PASSWORD`) → upload `build/esp32.esp32.esp32s3/DrowsyFW.ino.bin`
- `arduino-cli` shows a maximum size of 16 MB with `custom`, but the real program slot is **6 MB**, so check the size yourself every time
- Libraries to install: `arduino-cli lib install "Async TCP" "ESP Async WebServer"` (from ESP32Async)

## Flashing over USB

The board has 2 USB ports, and they behave differently

| VID:PID | What it is | Can it flash? |
|---|---|---|
| `303A:1001` | USB-Serial-JTAG in the S3 ROM | ✅ (= in download mode) |
| `303A:4001` | USB CDC created by the sketch | ❌ esptool cannot reset it |
| `1A86:55D3` | CH343 chip (UART) | ⚠️ auto-reset does not work, press the buttons yourself |

If the module is plugged into the PCB, slide **SW1 to OFF** before connecting the computer cable (the module's 5V pin connects directly to the board's 5V rail). The USB-C port on the PCB (USB1) is for power only and cannot flash

Sequence that works: unplug the cable → hold BOOT → plug into the native USB port → wait 2 s → release BOOT → check that `303A:1001` appears → compile + upload → press RST once

| Error | Cause |
|---|---|
| `Invalid head of packet (0x1B)` | Still running the old firmware, not in download mode |
| `No serial data received` | The port opens but the chip is not in download mode |
| `Hard resetting via RTS pin`, then silence | Native USB has no RTS line to the EN pin, press RST yourself |
| `A device attached to the system is not functioning` | USB-Serial-JTAG is stuck, unplug and plug in again |

## OV5640 camera

- Use `FRAMESIZE_SVGA`. High resolution is not needed because the image is scaled down to 96×96
- No need to load the AF firmware. Leave it fixed-focus, because the driver sits at a constant distance
- **Always lock exposure/gain before measuring brightness.** With AGC/AEC on, the camera compensates for the IR light and the value does not move
- **Do not use the peak value of a single pixel.** One hot pixel can push the value to maximum. Count the pixels above a threshold instead
