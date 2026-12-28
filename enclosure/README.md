# 3D enclosure

> ⚠️ **The files in `cad/out/` are a draft (18 Oct 2026). Do not order the real print yet** — some values are still assumed (see "Before ordering the print")

| File | Contents |
|---|---|
| [DESIGN_INPUTS.md](DESIGN_INPUTS.md) | Trusted values (Gerber v2 + real measurements) · conflicting values C1–C6 · values to measure again |
| [DESIGN_PROPOSAL.md](DESIGN_PROPOSAL.md) | The design approved on 17 Oct (overall layout, height cross-section, details of every opening) |
| `cad/enclosure.py` | build123d script — every value is at the top of the file, tagged `MEAS` / `DESIGN` / `ASSUMED` |
| `cad/check.py` | Checks for clashes with dummy models of the parts + exports top-view SVGs |
| `cad/out/` | `lid` (front cover) · `base` · `sw1_extender` (switch extension) as `.step` and `.stl` (rebuilt each time the script runs) |
| `print/2026-10-18/` | **Set sent to the print shop** (fixed copy of cad/out from 18 Oct) + `ข้อความส่งร้าน.txt` (message to the shop) · the SW1 extension in this set does not work (see the row below) |
| `print/2026-10-26/` | **SW1 rocker** (`sw1_rocker`) + **pin bracket** (`sw1_bracket`), replacing the sliding extension, + `ข้อความส่งร้าน.txt` (message to the shop) · the lid/base are from the 18 Oct set · **broke after printing (4 Nov), not used** |

The old draft https://claude.ai/artifact/W44j3wrijPSJBLZRLcjgHY used guessed dimensions and is **no longer used**

## Rebuilding the files after changing values

```bash
uv venv --python 3.12 "$LOCALAPPDATA/ddd-enclosure-venv"
uv pip install --python "$LOCALAPPDATA/ddd-enclosure-venv/Scripts/python.exe" build123d
cd enclosure/cad
PYTHONIOENCODING=utf-8 "$LOCALAPPDATA/ddd-enclosure-venv/Scripts/python.exe" enclosure.py
PYTHONIOENCODING=utf-8 "$LOCALAPPDATA/ddd-enclosure-venv/Scripts/python.exe" check.py
```

You must get `lid solids 1 valid True` and `no clashes` before sending the files (the venv at `%LOCALAPPDATA%\ddd-enclosure-venv` is already installed)

## Current draft

- Outside size **64.5 × 120.3 × 36.8 mm** (measurements up to 18 Oct) (not counting the USB1 cable strap ear, which sticks out 12 mm from the base)
- Heights (z from the inner floor): back of the enclosure −6 · PCB top 7.69 · top of the lens 28.46 · inside of the lid 28.76 · outside of the lid 30.76
- The USB-C cable strap ear is raised as a solid block up to just under the cable head, with a 0.8 mm gap (18 Oct) · the zip tie runs through a groove on top of the ear, around its end, and over the cable head
- The OLED is rotated 90° in the extension (18 Oct): when mounted, the display pins are at the top and the image is a normal 128×64 landscape, so the firmware does not need to rotate it
- Mounted horizontally with the **IR row on top** (chosen on 18 Oct): the suction-mount nut is at the top · the USB-C cable enters from below · the OLED is on the driver's right · the module's USB opening is on the left · the engraved labels read horizontally
- **Tested on 18 Oct:** in this orientation (camera facing the driver, module USB opening on the left) the raw image is turned 90° → the firmware keeps using `CAM_ROTATE_CW 270`, and the image at `/snapshot.jpg` is upright · the horizontal layout was confirmed (accepting ~31 ms/frame of image rotation at HVGA) over a vertical enclosure

### Mount (chosen on 18 Oct)

A dashcam-style windshield suction mount: ~70–80 mm suction cup + PRESS lever → a joint adjusted with 2 wing nuts → a round knurled plate **Ø30.36** (measured) with a **1/4"-20** male thread (measured Ø 6.3–6.4)

- **The back of the enclosure faces the windshield**, the front (camera/IR/display) faces the driver, and the enclosure hangs from the suction mount
- The 1/4"-20 nut is embedded in the base at (48.0, 47.5), roughly in the middle lengthwise and offset toward the IR side. It is ~5.5 mm horizontally from the edge of the module and antenna, and ~20 mm below the antenna
  - The true center of the enclosure is right at the antenna, so that point is not used
- The whole back is 6 mm thicker, so the nut sits entirely below the inner floor
  - Through-hole pins of the header/IR stick out under the board above the nut, so a raised post is not possible
  - A raised pad only at the screw point is not possible either, because it would need support when printing
- **Usable thread length:** measured from the face of the knurled plate to the tip of the thread, it must be **5.8–11.5 mm**
  - 5.8 mm engages 3 turns; ≥ 7.6 mm engages the full nut
  - If it is longer than 11.5 mm, the tip hits the underside of the PCB. Turn the locking ring on the mount down to cover the excess
  - **Measured 10.16 mm** (18 Oct) → engages the full nut, and the tip is still ~1.3 mm below the PCB

## Parts

| Item | Quantity |
|---|---|
| ✅ Bought · M3 × 10 socket-head screw, **cylindrical head** (DIN 912 · HSHMS-M3x10 · head Ø5.5, height 3 · not countersunk) (MH1–MH4) | 4 |
| ✅ Bought · M3 × 6 cylindrical socket-head screw (DIN 912 · HSHMS-M3x6) (extension corners) | 2 |
| ✅ Bought · heat-set insert M3 × 5.7 (D1 4.6 · formflex on Shopee · hole 4.0, depth 6.7) · ordered 10 to allow for losses | 6 |
| ✅ Bought · M2 × 5 socket-head self-tapping screw (HSHTS-M2x5 · OLED · the display is set back 0.8 from the inside of the lid, so 0.8 of the lid remains beyond the screw tip) | 4 |
| ✅ Bought · M3 × 6 socket-head self-tapping screw (HSHTS-M3x6 · buzzer) | 1 |
| ✅ Bought · 1/4"-20 hex nut, 7/16" (11.1 mm) across, ≤ 5.6 thick (embedded in the base, inserted from inside before placing the PCB) | 1 |
| ✅ Bought · clear acrylic rod Ø3 (light pipe) · LED1 length ~23.4 mm, inserted at a 15° tilt · LED2 ~22.6 mm · measure the real Ø on arrival (lid hole 3.2) | 2 |
| ✅ Bought · small zip tie (holds the USB-C cable to the ear on the base) | 1 |
| ✅ Already have · hex keys 2.5 (M3 socket head) and 1.5 (M2 self-tapping) | 1 set |
| ✅ Bought · temperature-controlled soldering iron (TASKTOOL 150W, 18-piece set) | 1 |
| ✅ Bought · 600-grit wet sandpaper | 1 |
| ✅ Bought · UHU 5-minute epoxy, clear (holds the acrylic rods; do not use superglue) | 1 |

## Ordering the print (print shop)

- **Solid black ASA** (chosen · resists UV and ~95°C) — never PLA (softens at 55–60°C, while a car in the sun reaches 70–80°C)
- FDM, 0.4 nozzle · 0.2 mm layers · ≥ 4 perimeters so the 2 mm walls are fully solid (940 nm IR light can pass through thin plastic) · 30% infill
- `lid`: front face down on the print bed · `base`: floor down · neither part needs support (the module USB opening is a ~24 mm bridge)
- `sw1_rocker`: upright, fork down · `sw1_bracket`: support allowed · `sw1_pin`: upright, head down (order 2, 1 spare) · 100% infill for all parts · the pin holes must go all the way through
- **The sliding extension (18 Oct) does not work** (tested 26 Oct): pushing at its end tilts the extension and pries on the lever, and the switch does not move (pushing at the base does move it) · the SW1 lever itself can also tilt inside the switch · the version with a long plate under the lid (commit ce36122) is not enough either: its handle is ~18 mm above the lever and the plate is 12 mm long → friction absorbs the push (μ ~0.3, needs ~10 times the force). It was not printed
- **The SW1 lever bends/tilts a lot** (26 Oct): pushing the tip only tilts the lever until it almost breaks, and the switch does not move · pushing the base of the lever, close to the switch body, does move it → anything that drives SW1 must push at the base of the lever
- **Rocker (26 Oct):** a lever that turns on a printed ASA pin (`sw1_pin` Ø1.8, head Ø3.2 × 0.8 · cheek holes 1.9 · rocker hole 2.1 in a round boss R2.15, with the top of the boss 0.4 below the glue plate · a printed pin was chosen over paper-clip wire) at height z 25.0, in a bracket epoxied under the lid around the slot (tabs at both ends fit into the lid slot for alignment) · the fork touches the lever **only on a 1 mm high band at the bottom** (gap 1.95, wall 0.8), and the bottom of the fork is 0.4 above the back of the switch body · above the band there is a 3.5 gap so it does not touch the tip of the lever (≥ 0.28 clearance at full tilt) · rocking ±8.9° = lever travel ±1.88 · the handle moves ±1.17 **in the opposite direction to the lever** (on the table: handle toward the module = OFF) · force at the handle is ~1.6 times the switch force · it can rock up to ~15° before hitting the bracket · the fork stays ≥ 0.28 from the switch body at every angle · `check.py` shows no clash at any angle, and the bracket is 0.28 mm from post MH3 · the 0.8 thin legs of the contact band may be brittle · **broke after printing (4 Nov)**
- Assembly: push the handle up through the bracket opening → insert the pin from the low-y cheek (the side away from post MH3) through cheek-rocker-cheek; the pin tip sticks out 0.3, fix it to the cheek with a dot of epoxy (keep it off the rocker) → push the handle up into the lid slot from inside so the tabs sit in the slot → apply epoxy only to the face of the glue plate (keep it off the pin) · when closing the lid, rock the handle so the fork lines up with the lever (SW1 = OFF) · dupont wires must not cross the bracket
- **What is used now:** **4 Nov: the 3D-printed SW1 parts broke and the new switch we bought does not work → we use the original SW1 on the board, moved with a toothpick through the lid slot, pushing at the base of the lever**

## Assembly

1. Put the 6 M3 inserts into the lid posts (soldering iron) · put the 1/4"-20 nut into the hex pocket in the base from inside
2. Fix the OLED under the lid (glass against the window) with M2 × 4 · fix the buzzer on the base post
3. Plug the module into the PCB → place the PCB on the base posts · connect the dupont wires H1→display, H2→buzzer (pin order as in CLAUDE.md, open issues #1 and #7)
4. SW1 needs no extension (turn it on/off with a toothpick through the lid slot, pushing at the base of the lever) · insert the acrylic rods into the LED holes · close the lid and tighten the 6 screws from the back
5. Screw the enclosure onto the suction-mount thread, turn it until the image is upright, then lock the ring
6. ⛔ **Always set SW1 = OFF before plugging a USB cable into the module** (a label is engraved on the lid)

## Before ordering the print

Decided on 18 Oct: **no test print · measure all the assumed values first, then order in ASA** (0.45 mm clearance)

1. Fill in the fields marked "measure again" in the [measurement table](https://claude.ai/artifact/4DLjDZ4ykqrCnTMR8mrWsw), then have Claude read the db and put the values at the top of `enclosure.py`:
   SW1 lever (`sw_lw`, `sw_lt`) · display PCB (`oled_pt`) · display hole positions (`oled_hx`, `oled_hy`) · display area (`view_w/h`, `view_dx/dy`) · buzzer dupont connector (`bz_dup`) · (insert already chosen: M3 × 5.7, no need to fill in `ins_spec`)
2. ~~Test the image orientation~~ ✅ Done on 18 Oct (no firmware change needed)
3. Test the camera angle in a real car with the suction mount — the enclosure will sit above the driver's eyes and look down, and face detection has never been tested that way (only at eye level, 100%, and looking up from below, 20%)
4. Run `enclosure.py` + `check.py` again. You must get `no clashes`, and `ok` for both LED rods

The 17 Oct measurements (lens height, lens position, USB, SW1, cable head) and the suction-mount thread length of 10.16 are already entered · LED1 is under the corner of the module, so its rod tilts 15° toward the bottom edge of the board (length ~23.4 mm)
