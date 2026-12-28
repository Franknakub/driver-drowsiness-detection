# In-car test (before deciding whether to fine-tune)

Measures whether the firmware now on the board (**0.3.18-p50**) really works in a car,
using results from the board itself (`/api/status` + the Trip log on the board), not a simulation. We then decide whether the eye model needs fine-tuning.

> **Status, 4 Nov:** We chose to use the code in the repo and flashed 0.3.18-p50 over the partner's 0.3.15-p15. The parked-car results were accepted, so there is no fine-tuning
> - Settings: `P_CLOSED_ON/OFF` 0.5 · `PERCLOS_LEVEL2` 0.40 · TIRED level removed
> - Parked, daytime: no glasses (0.3.16) 6/6 alerts · with glasses (0.3.18) 6/6 alerts according to the board's log · the OLED matched the status in every pose (0.3.17)
> - Accepted limitations: turning the head can cause a false alert (the board crops the cheek as an eye, depending on the camera and seating position) · PERCLOS ≥ 0.40 can keep `SLEEPY` and the sound on for about 11 s after the eyes open · half-closed eyes for 2 s trigger the same alert as closed eyes
> - In the last run with glasses, the board read the eyes as closed 3–6 s after the beep · repeated indoors with 6 voice-prompted rounds (4.9 fps): it read the eyes as closed about 1.4 s after the voice prompt began, before the prompt ended (~1.8 s), including human reaction time. So we found no sign that the board lags by several seconds · not yet measured with fps down to 3 and only 7 KB of internal RAM left, as in the car
> - Cause still unknown: the board's web page freezes at times in some runs · not tested at night yet
> - First real drive (7.5 min, glasses, daytime): 9 alerts. The driver did close their eyes at some points while driving, but the times were not confirmed, so not all alerts can be sorted into true or false · from the eye images, 3 were head turns and 2 were very bright or very dark light · do not use this run for fine-tuning without checking the labels, and never close your eyes while the car is moving
> - We tried a 2 s microsleep threshold and went back to 3 s, because the camera and model do not detect well enough yet (replaying the drive at 2 s gave 11 sustained loud alerts)
> - The partner's original flash is backed up at `Desktop\esp32-flash-backup\DrowsyFW_0.3.15-p15_flash16MB_2026-11-04.bin`

| File | Purpose |
|---|---|
| `cartest.py` | Prints the pose sequence before starting, speaks each pose, reads `/api/status` 2 times/s, saves eye images from `/eyes.raw`, pulls the log from the board, then scores the run |
| `oled_check.py` | Shows what the OLED should display according to `/api/status`, to compare with the real screen |
| `score.py` | Scores saved runs again: `python score.py <run name>` (no name = every run) · fills gaps in the status data from the board's log · the closed-eye window ends 1.5 s after the "open" beep, so if the person closed their eyes late, also check the events in `board_trip.json` |
| `fake_board.py` | Simulated board for trying the scripts on a PC (the results mean nothing) |
| `review.py` | Page for checking eye-image labels (local browser) before fine-tuning |
| `finetune.py` | Trains on MRL + in-car images, split by run → INT8 → `model_data.h` + a per-eye comparison with the model on the board |
| `replay.py` | Replays saved runs through the real `DrowsinessJudge` on a PC (`firmware/tests/replay.cpp`), with P from the board / old model / new model |
| `common.py` | The poses (protocol), the `/eyes.raw` format, and reading run data |

Data is stored in `ml/data/incar/<run name>/`, which is in `.gitignore` · **face/eye images must never go into git**

## Preparation

1. **No flashing needed.** Use the 0.3.18-p50 already on the board · when the script starts, it must report board firmware 0.3.18-p50 and that `/eyes.raw` is available (eye images are saved too)
2. Mount the enclosure in its real position: windshield, driver's left side, near the rear-view mirror, IR row on top
3. Turn on the board (push SW1 with a toothpick), connect the laptop to WiFi `Drowsy-XXXX`, open `http://192.168.4.1` and sit in the driving position.
   Check in the live view that the green face box and the eye boxes appear steadily. If the face is not found, fix the angle/position of the enclosure first
4. Turn on the laptop's sound (the script speaks the poses in English + beeps: 2 high beeps = close eyes, 1 low beep = open eyes)

## Parked test (~3.7 min) ⚠️ Only with the car parked

```bash
cd ml/incar
../.venv/Scripts/python.exe cartest.py --name 2026-11-05_day_noglasses --person frank --light day --glasses none
```

- Part A (2.2 min, no eye closing): look at the road · glance at the mirrors 3 times · look down at a phone · blink normally for 40 s · squint → counts **false alerts**
- Part B (1.5 min): close eyes for 5 s × 5 times, with eyes open for 10 s in between, + close eyes for 8 s → checks whether **every closure is alerted** and how many seconds after closing
- Follow the voice, no need to rush. The script drops the transitions between poses · press Ctrl+C to stop; the data collected so far is still saved

Repeat at least: daytime without glasses · daytime with glasses (if the driver wears them) · cloudy/evening · night (the on-board IR is weak and the face may not be found, see open issue #5)

## Real drive (counts false alerts per hour)

```bash
../.venv/Scripts/python.exe cartest.py --protocol drive --name 2026-11-05_drive1 --person frank --light day --glasses none
```

The driver drives normally with eyes open and no voice prompts. A passenger runs the computer and presses Ctrl+C at the end · every alert in this run counts as false (unless the driver was really drowsy, in which case note the time)

## Reading the results and deciding

The script prints the results at the end of the run and writes `report.json` · decide as follows:

| Result | Meaning | Next step |
|---|---|---|
| 6/6 closures alerted · 0 false alerts in part A · few false alerts in the real drive | This firmware works | **No fine-tuning needed**, ready to demo |
| No alert, and the report says the face was not found more than 40% of the time | Face detection / camera angle problem | Fine-tuning will not help → fix the enclosure position/light |
| No alert, and the report says the face was seen but the eyes were read as open (low P while closed) | The eye model fails on our camera | **fine-tune** |
| Alerts with the eyes open, high P while open | Threshold too low | Try moving `P_CLOSED_ON` in `config.h` with `replay.py --on --off` before fine-tuning |
| A 2–3 s glance shows the "not looking at the road" message | The 3 s Distraction threshold | Not related to the eye model, see `DISTRACTION_MS` |

Results from one person are not enough to conclude that it works for everyone. If there is time, have another person sit in (ask for consent before collecting images)

## Trying the scripts on a PC (no board)

```bash
../.venv/Scripts/python.exe fake_board.py 8795        # in one window
../.venv/Scripts/python.exe cartest.py --host 127.0.0.1:8795 --name dryrun --yes --no-voice
```

## If the test fails because of the eye model: fine-tune

Use the eye images in `eyes.npy`, which `cartest.py` saves from `/eyes.raw` · if the board's web page freezes, the images for that period are lost, so collect more runs.
`replay.py` reads the thresholds from `config.h` in the repo, or set them with `--on` / `--off` · run every command in `ml/incar` with `../.venv/Scripts/python.exe`

1. **Check the labels** with `review.py` → <http://127.0.0.1:8797/>. Choose a run, turn on the "suspicious only" filter, then click images with a wrong label (as posed → open → closed → discard). Changes are saved at once.
   Only open/closed labels can be used for training · glances, squints, blinks and real drives are left out unless you relabel them as open/closed yourself
2. **Split the runs**: at least 2 runs for train · 1 for val · 1 never-used run for test (a different day/light, or a different person) · the same run must never be in two sets
3. **Train**
   ```bash
   ../.venv/Scripts/python.exe finetune.py --train run1 run2 --val run3 --test run4 --run 2026-11-06_a
   ```
   About 5–15 min on a CPU · produces `ml/output/incar/<run>/report.md`, which compares closed-eye recall / open eyes called closed between the new model and the one on the board, per eye, at thresholds 0.3 and 0.5, together with the MRL test (which must not drop much)
4. **Replay before flashing**
   ```bash
   ../.venv/Scripts/python.exe replay.py run4 --run 2026-11-06_a           # thresholds from config.h
   ../.venv/Scripts/python.exe replay.py run4 --run 2026-11-06_a --on 0.5 --off 0.3   # try other thresholds
   ```
   Compare the `new` line with `board_actual` (the board's real results): it must alert on more closures without adding false alerts.
   The `board` row should be close to `board_actual`. If they are far apart, the replay did not see enough frames (/eyes.raw could not keep up), so do not trust the numbers much
5. **Put it on the board**: copy `ml/output/incar/<run>/model_data.h` over `~/Documents/Arduino/DrowsyFW/src/vision/eye_model_data.h` → change `FW_VERSION` → compile → flash → test in the car again with `cartest.py`
   (if the thresholds changed, also edit `P_CLOSED_ON` / `P_CLOSED_OFF` in `config.h`)

The whole chain can also be tried on a PC with a run from `fake_board.py` and `--quick` (1 epoch, the results mean nothing)
