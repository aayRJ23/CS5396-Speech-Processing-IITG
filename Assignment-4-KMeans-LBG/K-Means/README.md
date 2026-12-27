# Assignment 4A — K-Means Codebook Generation

- **Course:** CS5396 — Speech Processing, IIT Guwahati
- **Instructor:** Prof. Pradip K. Das
- **Archive:** `264101001_Kmeans_Assignment4.zip`

---

## Problem Statement

Design a vector quantization codebook of size **`k = 8`** from the given **`Universe.csv`** (`M = 6340` vectors, `12` values each) using the **K-Means algorithm**:

1. Set iteration `m = 0` and initialize the codebook with `k = 8` random vectors from the universe.
2. Assign every vector in the universe to its nearest codebook vector (*nearest neighbour rule*) using **Tokhura distance**.
3. Compute total distortion `dist` and average distortion `avg_dist = dist / M`.
4. Update each codebook vector to the **centroid (mean)** of all vectors assigned to its region.
5. Increment `m = m + 1`.
6. Repeat steps 2–5 while `|previous avg_dist - current avg_dist| > delta` (`delta = 0.0001` or `0.00001`; this code uses `0.00001`).

---

## Parameters (`main.cpp`)

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `K` | `8` | Final codebook size |
| `P` | `12` | Vector dimensionality |
| `DELTA` | `0.00001` | Convergence threshold on average distortion change |
| `SEED` | `1` | Fixed RNG seed for reproducible runs (change to test other random starts) |
| `UNIVERSE_FILE` | `Universe.csv` | Input CSV file (`6340 × 12`) |

> **Edge case handled:** If any region becomes empty during an iteration, its old codebook vector is preserved and a warning is printed instead of dividing by zero.

---

## Contents of `264101001_Kmeans_Assignment4.zip`

| File | Description |
| :--- | :--- |
| `K-Means Algorithm/K-Means.sln` | Visual Studio 2010 solution file |
| `K-Means Algorithm/K-Means/main.cpp` | Complete C++ implementation |
| `K-Means Algorithm/K-Means/K-Means.vcxproj*` | Project files |
| `K-Means Algorithm/K-Means/Universe.csv` | Input dataset (`6340` vectors × `12` dims) |
| `K-Means Algorithm/K-Means/codebook_kmeans.txt` | Generated `8 × 12` codebook output |
| `K-Means Algorithm/README.txt` | Original submission readme |

---

## How to Run

1. Download and **extract** `264101001_Kmeans_Assignment4.zip`.
2. Open `K-Means Algorithm/K-Means.sln` in **Visual Studio 2010** (or newer Visual Studio).
3. Ensure `Universe.csv` stays inside `K-Means Algorithm/K-Means/` (next to `main.cpp` and `.vcxproj`).
4. Press **`F7`** to build and **`Ctrl + F5`** to run.
5. The console prints iteration-wise average distortion, final distortion, cluster counts across all 8 regions, and the final `8 × 12` codebook (also written to `codebook_kmeans.txt`).

### Linux / macOS / MinGW (`g++`)

This code uses pure standard C++ (no Windows headers). Run inside `K-Means Algorithm/K-Means/`:

```bash
g++ main.cpp -o kmeans
./kmeans
```

### Verified Result (`Universe.csv`, `SEED = 1`)

- Converged in **29 iterations** to average Tokhura distortion **`4.335914`**.
- Region counts: `540, 218, 418, 185, 1012, 2079, 654, 1234`.
