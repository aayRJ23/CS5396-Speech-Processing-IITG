# Assignment 4B — LBG (Linde-Buzo-Gray) Codebook Generation

- **Course:** CS5396 — Speech Processing, IIT Guwahati
- **Instructor:** Prof. Pradip K. Das
- **Archive:** `264101001_LBG_Assignment4.zip`

---

## Problem Statement

Design a vector quantization codebook of size **`k = 8`** from the given **`Universe.csv`** (`M = 6340` vectors, `12` values each) using the **LBG (splitting) algorithm**:

1. Start with a single-vector codebook containing the **centroid (mean)** of the entire universe.
2. Double the codebook size by splitting every entry `Yi` into two vectors:
   - `Yi × (1 + epsilon)`
   - `Yi × (1 - epsilon)`
   *(applied to all 12 components with `epsilon = 0.03`)*.
3. Refine the doubled codebook using **K-Means** with Tokhura distance until `|previous avg_dist - current avg_dist| ≤ delta`.
4. Repeat steps 2–3 until the codebook size reaches `k = 8` (`1 → 2 → 4 → 8`).

---

## Parameters (`main.cpp`)

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `K` | `8` | Final codebook size |
| `P` | `12` | Vector dimensionality |
| `DELTA` | `0.00001` | K-Means refinement stopping threshold |
| `EPSILON` | `0.03` | Splitting perturbation factor |
| `UNIVERSE_FILE` | `Universe.csv` | Input CSV file (`6340 × 12`) |

---

## Contents of `264101001_LBG_Assignment4.zip`

| File | Description |
| :--- | :--- |
| `LBG Algorithm/LBG.sln` | Visual Studio 2010 solution file |
| `LBG Algorithm/LBG/main.cpp` | Complete C++ implementation |
| `LBG Algorithm/LBG/LBG.vcxproj*` | Project files |
| `LBG Algorithm/LBG/Universe.csv` | Input dataset (`6340` vectors × `12` dims) |
| `LBG Algorithm/LBG/codebook_lbg.txt` | Generated `8 × 12` codebook output |
| `LBG Algorithm/README.txt` | Original submission readme |

---

## How to Run

1. Download and **extract** `264101001_LBG_Assignment4.zip`.
2. Open `LBG Algorithm/LBG.sln` in **Visual Studio 2010** (or newer Visual Studio).
3. Ensure `Universe.csv` stays inside `LBG Algorithm/LBG/` (next to `main.cpp` and `.vcxproj`).
4. Press **`F7`** to build and **`Ctrl + F5`** to run.
5. The program displays every K-Means iteration at each stage (`1 → 2 → 4 → 8`), region counts, and the final `8 × 12` codebook (also saved to `codebook_lbg.txt`).

### Linux / macOS / MinGW (`g++`)

This code uses pure standard C++ (no Windows headers). Run inside `LBG Algorithm/LBG/`:

```bash
g++ main.cpp -o lbg
./lbg
```

---

## Verified Result (`Universe.csv`)

Because LBG uses deterministic centroid splitting rather than random initialization, every run produces the exact same distortion curve:

| Codebook Size | Average Distortion |
| :-: | :-: |
| `1` | `12.714611` |
| `2` | `8.836283` |
| `4` | `5.342473` |
| `8` | `3.655183` |
