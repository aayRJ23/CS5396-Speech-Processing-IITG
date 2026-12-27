# Assignment 3 — Vowel Recognition (`/a/, /e/, /i/, /o/, /u/`)

- **Course:** CS5396 — Speech Processing, IIT Guwahati
- **Instructor:** Prof. Pradip K. Das
- **Archive:** `AS3_264101001.zip`

---

## Problem Statement

Build a single Visual Studio C++ program (with an interactive menu selecting **Training** or **Testing**) to recognize the five English vowels:

| Phonetic | English Example | Hindi Equivalent |
| :---: | :--- | :---: |
| `/a/` | Bath | अ |
| `/e/` | Am | ए |
| `/i/` | See | ई |
| `/o/` | Boat | ओ |
| `/u/` | Boot | ऊ |

### Training (Reference Generation)
1. Record **30 samples** of each vowel (`16 kHz`, `16-bit`, Mono) and trim manually in CoolEdit keeping ~400 silence samples before and after the vowel.
2. Follow naming convention: `RollNo_vowel_utteranceNo.txt` (e.g., `264101001_u_7.txt`).
3. For each of the first **20 recordings** per vowel:
   - Perform DC shift removal and normalization.
   - Select **5 steady frames** (`320` samples each).
   - Compute `Ri` (autocorrelation), `Ai` (LPC via Levinson-Durbin), `Ci` (cepstrum) without Hamming window, and `Ci` with Hamming window.
   - Save each recording's values to `output/`.
4. Average corresponding frames of Hamming-windowed `Ci` across all 20 recordings (`20 × 5 × 12` → `5 × 12` matrix per vowel) and save as `reference/ref_<vowel>.txt`.
5. Validate `Ri`, `Ai`, and `Ci` (with and without Hamming) against the instructor-provided 320-sample `test.txt` file.

### Testing
1. Take the remaining **10 unseen utterances** (`21..30`) per vowel (50 total).
2. Extract 5 steady frames and compute Hamming-windowed `Ci`.
3. Compute **Tokhura distance** between corresponding frames against all 5 reference files and average across the 5 frames:
   ```text
   Tokhura weights: 1.0, 3.0, 7.0, 13.0, 19.0, 22.0, 25.0, 33.0, 42.0, 50.0, 56.0, 61.0
   ```
4. Predict the vowel with the smallest average Tokhura distance.

---

## Method & Key Parameters

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `FRAME_SIZE` | `320` | Samples per frame (20 ms at 16 kHz) |
| `P` | `12` | LPC & cepstral order (`12` coefficients) |
| `FRAMES_PER_FILE` | `5` | Consecutive frames picked from middle of high-energy steady region |
| `SILENCE_SAMPLES` | `400` | Initial silence samples used to estimate DC shift |
| `NORM_PEAK` | `10000.0` | Peak absolute amplitude after normalization |
| `TRAIN_FIRST..LAST` | `1..20` | Utterances used to build references |
| `TEST_FIRST..LAST` | `21..30` | Held-out utterances used for testing |

- **Steady region threshold:** `max(10 × silenceEnergy, 0.25 × maxEnergy)`, where `silenceEnergy` is the mean energy of the first and last frames.
- **Hamming window:** `w[n] = 0.54 - 0.46 × cos(2πn / (N - 1))`
- **Levinson-Durbin recursion:** `x^[n] = Σ a_i · x[n - i]`
- **Cepstral recursion:** `c[m] = a[m] + Σ (k/m) · c[k] · a[m - k]`

---

## Contents of `AS3_264101001.zip`

| Path Inside Zip | Included? | Notes |
| :--- | :-: | :--- |
| `code_part/assignment3.sln` | Yes | Visual Studio 2010 solution file |
| `code_part/assignment3/main.cpp` | Yes | Single source file (Training + Testing + Validation) |
| `code_part/assignment3/assignment3.vcxproj*` | Yes | Project configuration files |
| `code_part/assignment3/recordings/` | Yes (150 files) | All 5 vowels × 30 trimmed recordings (`264101001_<v>_<n>.txt`) |
| `code_part/assignment3/reference/` | Yes (5 files) | Pre-generated `ref_a.txt` … `ref_u.txt` (`5 × 12` matrices) — **kept so Testing can be run right away**; re-running Training overwrites them |
| `code_part/assignment3/output/` | Empty folder | **Intermediate generated files removed** (400 `_ri/_ai/_ci/_ciHam` files) to keep the archive compact — running Option `1 = Training` regenerates all of them automatically |
| `code_part/assignment3/test.txt` | Yes | Instructor-provided 320-sample single-frame validation file |
| `code_part/assignment3/dump_Ri_test.txt`, `dump_Ai_test.txt`, `dump_Ci_test.txt`, `dump_Ci_test (1).txt` | Yes | Instructor validation reference dumps (both `dump_Ci_test` files are kept because they hold distinct values — without and with Hamming window) |
| `README.txt` | Yes | Original submission readme |

---

## How to Run

1. Download and **extract** `AS3_264101001.zip`.
2. Open `code_part/assignment3.sln` in **Visual Studio 2010** (or newer Visual Studio).
3. Press **`F7`** to build.
4. Press **`Ctrl + F5`** to run. Choose one of the three menu options:
   - **`1 = Training`**: Processes utterances `1..20` for all 5 vowels, regenerates all 400 feature files inside `output/`, and writes `ref_a.txt` … `ref_u.txt` inside `reference/`.
   - **`2 = Testing`**: Evaluates utterances `21..30` (50 unseen files), prints Tokhura distances to every vowel reference, displays a confusion matrix, and reports overall accuracy. *(Can be run immediately because `reference/` is included, or after running Training.)*
   - **`3 = Validation`**: Prompts for a 320-sample test file path (enter `test.txt`) and prints `Ri`, `Ai`, and `Ci` (with and without Hamming window) without DC shift/normalization so you can compare against the `dump_*_test.txt` files.

---

## Results

- **Validation (`test.txt`):** `Ri`, `Ai`, and `Ci` (without Hamming) match the instructor's values to 6 decimal places; `Ci` (with Hamming) matches to ~4 decimal places (`~1e-4` difference).
- **Testing (50 unseen utterances `21..30`):** **`50 / 50 = 100.00%` accuracy**. *(Note: `/o/` and `/u/` are acoustically close — e.g., for `264101001_o_28`, distances are `o = 2.90` vs `u = 3.22`.)*

![Assignment 3: Vowel Recognition Results](../assets/vowel_recognition_results.png)

### Linux / macOS / MinGW (`g++`)

This code uses standard C++ with `#ifdef _WIN32` directory handling, so it compiles directly with `g++` (run inside `code_part/assignment3/`):

```bash
g++ -std=c++11 main.cpp -o vowel_recognition
./vowel_recognition
```
