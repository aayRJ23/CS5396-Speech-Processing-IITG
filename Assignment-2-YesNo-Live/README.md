# Assignment 2 — Yes/No Detection Using Live Microphone Input

- **Course:** CS5396 — Speech Processing, IIT Guwahati
- **Instructor:** Prof. Pradip K. Das
- **Archive:** `264101001_yes_no_2.zip`

---

## Problem Statement

Modify the **Assignment 1B Yes/No Detection** program to accept **live audio input from the microphone** instead of reading pre-recorded word text files. Integrate the provided 3-second microphone recording utility (`live_recording.cpp`, Win32 `waveIn` API) with the existing Yes/No detection pipeline so the program records audio live and correctly detects **`YES`** or **`NO`**.

---

## What Changed from Assignment 1B

| Step | Assignment 1B (Recorded) | Assignment 2 (Live Mic) |
| :--- | :--- | :--- |
| **DC Shift Calibration** | Reads `silence.txt` | Unchanged — reads `silence.txt` |
| **Word Input** | Reads `yes1.txt` / `no1.txt` etc. | Live 3-second capture (`16025 Hz`, 16-bit mono) via Win32 `waveIn` API + playback confirmation via `waveOut` |
| **Buffer Completion** | N/A | Polls `WHDR_DONE` flag (up to 1000 ms) so OS scheduling never clips the tail of the word |
| **Ambient Noise Estimation** | Fixed frames `4..23` | **2-pass robust estimate:** finds grand mean frame energy, then averages only frames at or below that mean |
| **End-point Tail Buffer** | `i + 1` frames | Widened to `i + 8` frames so a soft trailing fricative `/s/` is never cut off |
| **Debug Output** | Basic stats | Optional `#define DEBUG_MODE 1` prints normalization factor and start/end timestamps in seconds |

> **Note:** Set `#define DEBUG_MODE 0` near the top of `YesNoDetection.cpp` if you want minimal output without `[debug]` lines.

---

## Contents of `264101001_yes_no_2.zip`

| File | Description |
| :--- | :--- |
| `YesNoDetection/YesNoDetection.sln` | Visual Studio 2010 solution file |
| `YesNoDetection/YesNoDetection/YesNoDetection.cpp` | Complete live-capture + detection source code (links `winmm.lib`) |
| `YesNoDetection/YesNoDetection/YesNoDetection.vcxproj*` | Visual Studio project files |
| `YesNoDetection/YesNoDetection/silence.txt` / `.wav` | Silence recording used for DC shift removal |

---

## How to Run

1. Download and **extract** `264101001_yes_no_2.zip`.
2. Open `YesNoDetection/YesNoDetection.sln` in **Visual Studio 2010** (or newer Visual Studio).
   - *Windows only:* uses `<Windows.h>` and `winmm.lib` for microphone recording/playback.
3. Press **`F7`** to build.
4. Make sure a working microphone and speaker/headphones are connected.
5. Press **`Ctrl + F5`** to run:
   - Press **`ENTER`** when prompted and clearly say **"YES"** or **"NO"** within 3 seconds.
   - The program plays back your recording once so you can verify it by ear.
   - It then prints the ambient noise stats, start/end indices, average trailing ZCR, and the detected word (`YES` or `NO`).

### Cross-Platform Note

This assignment is **Windows-only** because it captures and plays back live audio through the Win32 Multimedia API (`<Windows.h>`, `winmm.lib`).
