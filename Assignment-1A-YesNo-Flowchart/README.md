# Assignment 1A — Flowchart & Code Snippets for Yes/No Detection

- **Course:** CS5396 — Speech Processing, IIT Guwahati
- **Instructor:** Prof. Pradip K. Das
- **File:** `AAYUSH_RAJ_264101001_SpeechProcessing_Assign-1A.pdf`

---

## Problem Statement

Using the concepts taught in class, prepare a flowchart describing how to implement a **Yes/No Word Detection** program. Also include the algorithm and core code snippets for key helper functions such as:

- DC shift computation and correction
- Amplitude normalization
- Frame-wise Short-Term Energy calculation
- Frame-wise Zero Crossing Rate (ZCR) calculation

The submission was required to be handwritten on A4 sheets and scanned as a PDF.

---

## Overview

This design document lays out the exact algorithm implemented later in:
- **[Assignment 1B](../Assignment-1B-YesNo-Recorded):** Offline Yes/No detection on recorded `.txt` audio files
- **[Assignment 2](../Assignment-2-YesNo-Live):** Live 3-second microphone Yes/No detection

### High-Level Flow

1. Read a short silence recording to estimate hardware **DC offset**.
2. Read the spoken word (`YES` or `NO`) and subtract the DC offset.
3. Normalize sample amplitudes to a consistent scale.
4. Split the signal into 100-sample frames and compute **Energy** and **ZCR** for every frame.
5. Estimate ambient noise energy from quiet initial frames and detect start/end word boundaries.
6. Compute average ZCR over the last 40% of the isolated word:
   - High trailing ZCR (fricative `/s/`) → **`YES`**
   - Low trailing ZCR (vowel `/o/`) → **`NO`**

---

## Contents

| File | Description |
| :--- | :--- |
| `AAYUSH_RAJ_264101001_SpeechProcessing_Assign-1A.pdf` | Scanned handwritten A4 flowchart, algorithm steps, and function snippets |
