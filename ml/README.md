# ML

The ML runs in 2 steps

1. **Find the face and eye positions** with ESP-DL's `HumanFaceDetect` (MSR+MNP), which also returns the left/right eye points. ESP-IDF is not needed, because Arduino core 3.3.12 already ships `esp-dl` 3.3.11. Tested successfully on the board on 16–17 Oct (see `docs/firmware-plan.html`, item 4)
2. **Decide eye open/closed**: crop the Eye Region around the eye point → grayscale → resize to N×N → a small INT8 CNN we trained ourselves in Keras → TFLite Micro (`esp-tflite-micro` 1.4.0, included with the core) → P(eye closed)

## Files

| File | Purpose |
|---|---|
| `train.ipynb` | The whole pipeline: download MRL → split by subject → preprocess → train 32/48/64 → INT8 → `model_data.h` + `golden_data.h` |
| `preprocess.py` | PC-side preprocessing (integers only), used both for training and for building the golden test |
| `eye_preprocess.h` | The same preprocessing for the ESP32 (C, header-only) — copy it into the sketch |
| `test_preprocess.py` | Compiles `eye_preprocess.h` with gcc and checks that it gives the same bytes as `preprocess.py` |
| `golden_test/golden_test.ino` | Sketch that runs the golden test on the board (first copy `eye_preprocess.h`, `model_data.h` and `golden_data.h` next to it) · compiles with core 3.3.12, not flashed yet |
| `requirements.txt` | Package versions used for local runs |

Results are in `output/` (not committed): `train_executed.ipynb` (notebook with the output of the latest run), `size_N/model_int8.tflite`, `size_N/model_data.h`, `size_N/golden_data.h`, `size_N/model_float.keras`, `size_comparison.csv`, `test_by_group.csv`, `results.json`, `subject_split.csv`, and the images `samples.png` / `augment.png` / `curves.png`

## How to run

**Colab:** upload `train.ipynb` → Runtime → Run all · the first cell clones the repo branch `REPO_BRANCH` (set to `firmware`) to get `preprocess.py`. If that branch does not have the file yet, upload `preprocess.py` to Colab yourself first · the dataset downloads automatically

**Local (Windows, Python 3.12):**

```bash
cd ml
uv venv --python 3.12 .venv
uv pip install --python .venv/Scripts/python.exe -r requirements.txt
.venv/Scripts/python.exe -m ipykernel install --sys-prefix --name ddd-ml
.venv/Scripts/python.exe test_preprocess.py
.venv/Scripts/python.exe -m nbconvert --to notebook --execute --inplace train.ipynb --ExecutePreprocessor.kernel_name=ddd-ml --ExecutePreprocessor.timeout=-1
```

Set `EYE_QUICK=1` before running for a quick trial (1 epoch, 3,000 images per set) · TensorFlow on Windows does not use the GPU (since 2.11), so training runs on the CPU

## Dataset

| Dataset | Use |
|---|---|
| [MRL Eye Dataset](https://mrl.cs.vsb.cz/eyedataset.html) | **Main set.** 84,898 grayscale IR eye images from 37 people, taken in a driving context · file `https://mrl.cs.vsb.cz/data/eyedataset/mrlEyes_2018_01.zip` (341,866,898 bytes, checked 17 Oct 2026) · square images of 50–270 px, mostly 60–130 px · closed 41,946 / open 42,952 |
| [CEW](https://parnec.nuaa.edu.cn/_upload/tpl/02/db/731/template731/pages/xtan/ClosedEyeDatabases.html) | Extra set, 24×24 daytime eye images (not used yet) |
| Images from our own camera | **Required** for fine-tuning, about 300–500 images per class, covering day, night, with and without glasses |

MRL file names: `subject_image_gender_glasses_eyestate_reflections_lighting_sensor`, where `eyestate` 0 = closed, 1 = open · the model's target is `closed = 1 − eyestate`

- **Train/val/test are split by subject ID**, not by random image (seed 42, test ≥15% of images, val ≥15%). The list is in `output/subject_split.csv`
- If MRL is used in a report, cite R. Fusek, *"Pupil localization using geodesic distance"*, ISVC 2018

## Preprocessing — every step must match between the PC and the board

Every step uses integers. `preprocess.py` and `eye_preprocess.h` give the same result byte for byte (`test_preprocess.py`: 300 random crops of 8–199 px → 32/48/64, all pass)

| Step | Formula | Board (`eye_preprocess.h`) | PC (`preprocess.py`) |
|---|---|---|---|
| 1. grayscale | Expand RGB565 to 8 bits (`r8 = r5<<3 \| r5>>2`, `g8 = g6<<2 \| g6>>4`, `b8` same as r), then `gray = (77·r8 + 150·g8 + 29·b8 + 128) >> 8` | `eye_rgb565_to_gray(px)` | `rgb565_to_gray` |
| 2. resize | Bilinear at pixel centers, 8 fractional bits: `s = ((2d+1)·src·256) / (2·dst) − 128`, clamped to `[0, (src−1)·256]` · `i0 = s>>8`, `f = s&255`, `i1 = min(i0+1, src−1)` · weighted sum of 4 points `+32768 >> 16` | `eye_resize_bilinear(src, w, h, stride, dst, N, N)` | `resize_bilinear` |
| 3. normalize | `int8 = gray − 128` (= quantizing `gray/255` with scale 1/255, zero_point −128) | `eye_to_int8` | `to_int8` |

- MRL images are already grayscale, so they start at step 2 · the board starts at step 1
- **RGB565 byte order:** the esp32-camera frame buffer stores the high byte first → `px = (buf[2i] << 8) | buf[2i+1]` · if this is swapped, the golden test still passes but live images are distorted. Check by looking at the crops the board sends out
- The `stride` of `eye_resize_bilinear` lets it read a crop straight from the large frame without copying (convert the frame to gray first, or convert only the crop area)
- The input/output quantization values are embedded in `model_data.h`, and the notebook asserts that they really are 1/255 and −128. If the assert fails after retraining, do not use the `gray − 128` formula
- output: `P(eye closed) = (q + 128) / 256`

### Eye Region size

MRL images are cropped with the eye in the center, about 55–70% of the image width, and some include the edge of the eyebrow (see `output/samples.png`). A human eye is about 0.47 times as wide as the distance between the pupils, so the starting point is **Eye Region side ≈ 0.8 × distance between the two eye points**, with the eye point at the center. This is an estimate. Compare real crops with `samples.png` before using it · at 40–60 cm the eye points are ~30 px apart on QVGA, giving a crop of ~24 px (which is why the golden test uses 24×24 crops)

## Golden test (not run on the board yet)

`output/size_N/golden_data.h` holds 16 test images (8 closed, 8 open) scaled to 24×24 gray crops, with the values expected by the PC. On the board, for each image:

1. `eye_resize_bilinear(g_golden_crops[i], 24, 24, 24, tmp, N, N)` → `eye_to_int8(tmp, input->data.int8, N*N)`
2. The 32-bit FNV-1a of the input tensor must equal `g_golden_input_fnv1a[i]` → if not, the preprocessing does not match
3. `Invoke()`, then compare `output->data.int8[0]` with `g_golden_expected_q[i]` (computed with the reference kernels) → a difference of **±20 LSB** is allowed (≈ ±0.08 of P)

Why not ±1: even on the PC, the reference and optimized kernels differ by 1–2 LSB in every earlier op, and LOGISTIC turns 1 LSB of the logit into 6–9 LSB near P ≈ 0.5 (measured maximum differences: base 32px 6, 48px 9, 64px 7, deep2 7, deep2_half 15) · a real bug like the one in the old DrowsyFW (P = 1.00 on every frame) would differ by hundreds of LSB, so it is caught clearly

`golden_test/golden_test.ino` is ready to use. It prints the arena actually used, the inference time and the comparison for each image

## Results (local run, 17 Oct 2026, CPU, TF 2.21 / Keras 3.15, seed 42)

**Data split:** train 18 people, 51,456 images · val 12 people, 13,109 images · test 7 people, 20,333 images (24% — subject s0037 has 10,257 images, which pushes test above 15%) · all test images come from the RealSense sensor (`sensor=01`)

**Comparing input sizes** — measured on test (people never seen), threshold 0.5 · the same network at every size (23,697 parameters)

| Input | float acc | **INT8 acc** | **INT8 closed-eye recall** | INT8 closed-eye precision | INT8 AUC | MACs | `.tflite` | peak activation* | training |
|---|---|---|---|---|---|---|---|---|---|
| **32×32** | 94.19% | **94.07%** | **90.94%** | 97.92% | 0.989 | 2.51 M | 30.6 KB | 20 KB | 18 epochs, 2.4 min |
| 48×48 | 88.59% | 88.84% | 81.21% | 97.69% | 0.977 | 5.64 M | 30.6 KB | 45 KB | 16 epochs, 4.8 min |
| 64×64 | 90.44% | 89.33% | 84.28% | 95.37% | 0.964 | 10.03 M | 30.6 KB | 80 KB | 20 epochs, 9.9 min |

\* in+out of the largest op = the minimum tensor arena · read the real value from `golden_test.ino` · `model_data.h` is 189 KB as text but uses only ~31 KB of flash

INT8 32×32 confusion matrix on test: closed eyes 9,963 correct / 993 missed as open · open eyes 9,165 correct / 212 wrongly called closed

**By group (INT8, accuracy / closed-eye recall)**

| Group in test | Images | 32×32 | 48×48 | 64×64 |
|---|---|---|---|---|
| No glasses | 13,506 | 96.5% / 93.9% | 94.0% / 88.9% | 93.1% / 87.9% |
| Glasses | 6,827 | 89.3% / 86.2% | 78.6% / 68.9% | 81.9% / 78.5% |
| Strong reflections | 1,386 | 86.7% / 83.5% | 74.3% / 53.0% | 77.4% / 74.3% |
| s0037 (half of test) | 10,257 | 90.7% / 85.0% | 83.6% / 72.9% | 83.6% / 74.8% |
| s0019 | 6,175 | 99.9% / 100% | 99.9% / 100% | 99.3% / 100% |

The full table is in `output/test_by_group.csv`

**Conclusion for choosing a size:** 32×32 is the best on every measure in this run. It is more accurate, uses 4 times fewer MACs than 64×64, and needs a smaller arena. It is also close to the real eye size on QVGA (~20–30 px), so the image hardly needs enlarging. 48/64 do worse, probably because the same network sees only a small part of the eye as the image gets larger (this is a hypothesis; we have not tested it by adding layers)

Cautions
- One training run with one seed. We have not measured how much the results vary between seeds
- Closed-eye recall (90.9%) is lower than precision (97.9%). To catch more closed eyes, lower the threshold from 0.5, choosing it from val or from our own images
- No results on OV5640 images yet, while MRL images are IR · glasses and reflections are clear weak points → fine-tuning with real images is needed
- INT8 lowers accuracy by only 0.1 points (32×32) · the only ops used are `CONV_2D, MAX_POOL_2D, MEAN, FULLY_CONNECTED, LOGISTIC` (a resolver with 5 ops)
- Inference time on the board has not been measured yet

### Experiments to improve 32×32 (17 Oct — finished)

We ran 12 variants (seed 42), picked 4 to run with 3 seeds each, and then tried 3 more. Raw results are in `output/experiments/` (`exp_results.jsonl`, `seed_summary.csv`, `RESUME.md`)

**INT8 on test (7 people, 20,333 images), threshold 0.5 · mean ± sd across seeds**

| config | Change from base | Runs | accuracy | closed-eye recall | AUC | params | MACs | INT8 |
|---|---|---|---|---|---|---|---|---|
| base | — | 3 | 93.60 ± 0.71% | 91.27 ± 0.93% | 0.984 | 23.7 k | 2.51 M | 30.5 KB |
| base_p8 | EarlyStopping patience 8 | 2 | 93.65 ± 0.20% | 90.71 ± 0.27% | 0.986 | 23.7 k | 2.51 M | 30.5 KB |
| deep2_half | 2 convs per stage, 8/16/32 filters | 3 | 95.21 ± 0.64% | 92.16 ± 1.19% | 0.994 | 18.4 k | 2.43 M | 27.5 KB |
| **deep2_half_p8** | deep2_half + patience 8 | 2 | **96.24 ± 0.07%** | **94.32 ± 0.37%** | **0.995** | 18.4 k | **2.43 M** | **27.5 KB** |
| deep2 | 2 convs per stage, 16/32/64 filters | 3 | 96.41 ± 0.15% | 94.23 ± 0.33% | 0.995 | 72.5 k | 9.58 M | 83.0 KB |
| deep2_p8 | deep2 + patience 8 | 2 | 96.14 ± 0.56% | 93.71 ± 1.23% | 0.994 | 72.5 k | 9.58 M | 83.0 KB |
| mon_auc | EarlyStopping on val AUC | 3 | 94.38 ± 1.23% | 93.49 ± 4.58% | 0.989 | 23.7 k | 2.51 M | 30.5 KB |
| ls01 | label smoothing 0.1 | 3 | 93.25 ± 1.93% | 90.63 ± 5.03% | 0.985 | 23.7 k | 2.51 M | 30.5 KB |

Other variants (one seed, not repeated):
- light / strong augmentation / no simulation of small images
- wider, 32/64/128
- cosine LR
- depthwise separable
- 4 stages at 48 / 64 px — 64 px reached 96.3% but uses 14.8 M MACs

**Recommended for the board: `deep2_half_p8`** (`output/size_32_deep2half/`)
- **Clearly more accurate than base:** +2.6 points accuracy, +3 points closed-eye recall, AUC 0.984 → 0.995 · the gap is more than 3 times the sd
- **No added cost:** slightly fewer MACs than base (2.43 M vs 2.51 M) · smaller file · the same 5 ops · with similar MACs, the time on the board should stay near the current ~21 ms per eye (not measured yet)
- **Where the gain comes from:** mainly the network with 2 convs per stage (patience 8 did not help base at all)
- **The full deep2 is not worth it:** the same accuracy for almost 4 times the MACs

**Exported files:**
- `output/size_32_deep2half/` and `output/size_32_deep2/` contain `model_data.h`, `golden_data.h` and `model_int8.tflite`
- Both sets compile with `golden_test.ino`
- `output/size_32/` (base) is unchanged and was not overwritten
- The exported deep2_half_p8 is seed 2 (chosen by val AUC 0.9931): test 96.19%, closed-eye recall 94.06%, AUC 0.9955
- Script: `output/experiments/make_headers.py`

**Cautions:**
- **Results vary between runs:** training on the CPU is not deterministic · the base run in the notebook got 94.1%, but 3 new seeds averaged 93.6% · the "Comparing input sizes" table above comes from a single run
- **EarlyStopping may stop too early:** one deep2 run stopped at epoch 6 with only 94.1%, although its val AUC of 0.993 matched the good runs → val AUC cannot be used to filter out bad runs; check the number of epochs too
- **val does not agree with test** (see also `output/threshold_note.md`)
- **golden test:** for deep2_half, rounding in ref and optimized can differ by up to 15 LSB, so the tolerance in `golden_test.ino` was widened to ±20
- **The notebook is not updated yet:** `train.ipynb` still builds only base 16/32/64. To train the recommended model from the notebook, add `convs=2`, filters 8/16/32 and patience 8
