# Hardware

## Latest files (v2, 3 Oct 2026)

| File | Use |
|---|---|
| `fabrication/2026-10-03_v2/Gerber_PCB1_1_v2_2026-10-03.zip` | Upload to JLCPCB to order the PCB |
| `fabrication/2026-10-03_v2/BOM_PCB1_1_v2_2026-10-03.xlsx` | Parts list + LCSC part numbers for PCBA |
| `fabrication/2026-10-03_v2/PickAndPlace_PCB1_1_v2_2026-10-03.xlsx` | Part placement for PCBA |
| `easyeda/DriverDrowsiness_v2_2026-10-03.epro2` | EasyEDA Pro project file, open with File → Import |

## Board PCB1_1 v2

| Item | Value |
|---|---|
| Size | 58.55 × 73.03 mm, 2-layer FR4 |
| Parts | 37, all assembled on the top side |
| DRC | 0 errors |
| Design rules | Signal traces 0.30 mm · clearance 0.20 mm · via 0.61/0.30 mm |
| Power traces | 0.80 mm where clearance allows (share of length at 0.80 mm: 5V 62% · GND 46% · 3V3 38% · VIN 34%), the rest 0.30–0.60 mm |
| Copper | GND pour on both layers + 58 GND stitching vias (~8.4 mm apart), 82 vias in total |
| Mounting holes | M3 (Ø3.2) at 4 corners: (11.2, −19.5), (61.8, −19.5), (11.2, −84.5), (61.8, −84.5) + MOUNT1 Ø7.5 at (36.4, −83.2) for the windshield mount |
| Power input | USB-C (USB1) → CH221K requests 5V → switch SW1 → 5V rail |

### Changes from v1

| # | v1 (31 Aug) | v2 |
|---|---|---|
| 1 | **Headers U5/U6 were a mirror image of the module.** With the module face up, the pins did not match | Swapped U5/U6 to match the module when plugged in face up (camera up), with the USB end toward the top edge |
| 2 | Board length 65.66 mm | 73.03 mm long. MOUNT1 moved down to clear the end of the module, which sticks out ~10 mm |
| 3 | No M3 holes | Added M3 holes at four corners, and moved H2 to a horizontal position at (14.1, −24.5) |
| 4 | H2 (buzzer) powered from 5V | Powered from **3V3**, so a 3.3V GPIO can reliably turn the sound off |
| 5 | Traces at the JLCPCB minimum rules | 0.30 mm traces / 0.20 mm clearance, following the instructor's rules |
| 6 | — | Silkscreen arrows `MODULE USB` + `CAMERA SIDE UP`, and `DDD v2 2026-10` |

⚠️ **Never plug the module into a v1 board.** The module's 5V/GND pins land on the board's GND/5V nets, so power goes in with reversed polarity

### Placing the ESP32-S3-CAM module

- Plug it in face up, with the camera facing up and the USB end toward the top edge of the board (follow the silkscreen arrow)
- The USB end is level with the top pin row. The 3V3 end sticks out ~10 mm past the bottom pin row, ~20 mm wide. This part is the WiFi antenna
- Before connecting a computer cable to the module's USB port, slide SW1 to OFF (the module's 5V pin connects directly to the board's 5V rail)

## Old files

| Folder | Contents |
|---|---|
| `fabrication/archive/2026-08-31_v1_ordered/` | The v1 that was ordered (mirrored headers) |
| `fabrication/archive/2026-08-31_1142/` | An intermediate export, before the C7/H2 fix |
| `fabrication/archive/2026-08-28/` | First set |
| `easyeda/archive/DriverDrowsiness_v1_2026-08-31.epro2` | v1 project |

## Open issues

1. **The actual buzzer module** has not been checked for a PNP transistor. If it does not use one, the sound at 3V3 may be quieter than before. Check the pin order before plugging it in
2. **The green LED1 is dim.** R11 = 470Ω gives ~1 mA. To make it brighter, change it to 120Ω when soldering
3. **IR LED in the BOM.** TSAL6200 is 940 nm (Vishay doc 81010), not 850 nm. For 850 nm use TSHG6400 instead. It is through-hole, so it can be swapped by hand
4. **The camera's IR-cut filter** has not been fully tested. If the camera has the filter, the IR LEDs will have no effect. Test with `firmware/DrowsinessDiag`
5. **Temperature.** The chip is rated up to 65°C, but a car in the sun reaches 70–80°C, so remove the device when parked
