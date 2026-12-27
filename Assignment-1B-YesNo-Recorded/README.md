# Assignment 1B — Yes/No Detection Using Recorded Audio Files

- **Course:** CS5396 — Speech Processing, IIT Guwahati
- **Instructor:** Prof. Pradip K. Das
- **Archive:** `264101001_yes_no.zip`

---

## Problem Statement

Implement a C/C++ program in **Visual Studio 2010** to classify pre-recorded speech waveforms as either **`YES`** or **`NO`**:

1. Capture speech data using CoolEdit (`16 kHz`, `16-bit`, Mono channel).
2. Save the captured audio as ASCII text (`.txt`, one sample per line).
3. Open and read the file in Visual Studio 2010 using the class `file_handling.cpp` style (`fopen_s` / `fscanf_s`).
4. Compute and remove the DC shift, then normalize the signal.
5. Divide the signal into frames and compute **Energy** and **ZCR** for every frame, storing both in arrays.
6. Use the computed features to decide whether the word is **`YES`** or **`NO`**.
7. Print the final decision.

---

## How It Works

This implements the flowchart from [Assignment 1A](../Assignment-1A-YesNo-Flowchart):

1. **BOM Check (`skipBOM`):** Safely skips a UTF-8 Byte Order Mark if added by a text editor.
2. **DC Shift Removal (`computeDCShift`, `applyDCShift`):** Averages all samples in `silence.txt` (hardware offset) and subtracts that value from every sample of the word signal.
3. **Normalization (`normalizeSignal`):** Scales the waveform using `factor = 5000.0 / ((max + min) / 2.0)`.
4. **Framing (`FRAME_SIZE = 100`):** Computes Short-Term Energy (`calculateEnergy`) and Zero Crossing Rate (`calculateZCR`) for every 100-sample frame.
5. **Ambient Noise Baseline (`findAmbientNoise`):** Skips the first 4 frames (to avoid mic clicks) and averages Energy and ZCR across frames `4..23`.
6. **Endpoint Detection (`detectStartPoint`, `detectEndPoint`):**
   - Start: Energy exceeds `1.10 × ambEnergy` for 5 consecutive frames (backs up 100 samples).
   - End: Energy drops to `≤ 1.10 × ambEnergy` for 5 consecutive frames (extends 100 samples).
7. **Classification (`classifyWord`):** Averages ZCR over the **last 40%** of the isolated word:
   - `avgZCR > 15` → **`YES`** (high-frequency trailing fricative `/s/`, typically 50+)
   - `avgZCR ≤ 15` → **`NO`** (voiced trailing vowel `/o/`, typically 1–10)

---

## Contents of `264101001_yes_no.zip`

| File | Description |
| :--- | :--- |
| `YesNoDetection/YesNoDetection.sln` | Visual Studio 2010 solution file |
| `YesNoDetection/YesNoDetection/YesNoDetection.cpp` | Complete C/C++ implementation |
| `YesNoDetection/YesNoDetection/YesNoDetection.vcxproj*` | Visual Studio project files |
| `YesNoDetection/YesNoDetection/silence.txt` / `.wav` | Silence recording used for DC shift calibration |
| `YesNoDetection/YesNoDetection/yes1.txt`, `yes2.txt` (+ `.wav`) | Two recorded takes of **YES** |
| `YesNoDetection/YesNoDetection/no1.txt`, `no2.txt` (+ `.wav`) | Two recorded takes of **NO** |
| `YesNoDetection/YesNoDetection/readme.txt` | Original submission readme |

*(Local VS cache files such as `Debug/`, `ipch/`, `.sdf`, and `.suo` have been removed.)*

---

## How to Run

1. Download and **extract** `264101001_yes_no.zip`.
2. Open `YesNoDetection/YesNoDetection.sln` in **Visual Studio 2010** (or newer Visual Studio).
3. Press **`F7`** to build the solution (0 errors).
4. Press **`Ctrl + F5`** to run and view:
   - DC shift
   - Ambient noise energy & ZCR
   - Detected start/end sample indices
   - Average ZCR of the last 40%
   - Final decision: `Detected word : YES` or `Detected word : NO`

### Testing Different Recordings

Near the top of `YesNoDetection.cpp`, change this single line:

```cpp
#define WORD_FILE    "yes2.txt"   /* change to "yes1.txt", "no1.txt", or "no2.txt" */
```

Rebuild (`F7`) and run again (`Ctrl + F5`).

### Sample Output

![Assignment 1B Output](../assets/ass1b_output.png)

### Linux / macOS / MinGW (`g++`) Note

This file uses MSVC-specific `fopen_s` and `fscanf_s` (matching the course `file_handling.cpp` template). To compile with `g++`, replace those calls with standard `fopen` and `fscanf`, then run `g++ YesNoDetection.cpp -o yes_no`.
