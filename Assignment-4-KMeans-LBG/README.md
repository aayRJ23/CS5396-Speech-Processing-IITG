# Assignment 4 — Vector Quantization: K-Means & LBG

- **Course:** CS5396 — Speech Processing, IIT Guwahati
- **Instructor:** Prof. Pradip K. Das
- **Input Dataset:** `Universe.csv` (`M = 6340` vectors, each with `P = 12` cepstral values)
- **Target Codebook Size:** `K = 8`

---

## Overview

In speech recognition (and before feeding continuous feature vectors into discrete HMMs), we compress a large universe of 12-dimensional cepstral vectors into a small **codebook** of `K` representative vectors (*codewords*). This assignment implements the two classic Vector Quantization codebook-design algorithms using **Tokhura distance**:

| Subfolder | Algorithm | Archive | Initialization | Deterministic? |
| :--- | :--- | :--- | :--- | :-: |
| [`./K-Means`](./K-Means) | **K-Means (Generalized Lloyd Algorithm)** | `264101001_Kmeans_Assignment4.zip` | `K = 8` distinct random vectors (`SEED = 1`) | Depends on `SEED` |
| [`./LBG`](./LBG) | **LBG (Linde-Buzo-Gray)** | `264101001_LBG_Assignment4.zip` | Starts from universe centroid (`1 → 2 → 4 → 8` splitting with `ε = 0.03`) | Yes |

### Shared Distance Metric (Tokhura Weights)

```text
w = [1.0, 3.0, 7.0, 13.0, 19.0, 22.0, 25.0, 33.0, 42.0, 50.0, 56.0, 61.0]
d(a, b) = Σ w[i] × (a[i] - b[i])²
```

### Convergence Criterion

Both programs stop refining when:

```text
|previous avg_dist - current avg_dist| ≤ DELTA    (DELTA = 0.00001)
```

---

## Navigate to Each Implementation

- **[`K-Means/README.md`](./K-Means/README.md)** — Problem statement, method, contents, and run steps for K-Means.
- **[`LBG/README.md`](./LBG/README.md)** — Problem statement, method, contents, and run steps for LBG.

---

## Results Comparison

![Assignment 4: K-Means vs LBG Vector Quantization](../assets/kmeans_vs_lbg_distortion.png)

### Linux / macOS / MinGW (`g++`)

Both implementations are pure standard C++ (no Windows headers). After extracting, run inside the folder containing `main.cpp` and `Universe.csv`:

```bash
g++ main.cpp -o kmeans && ./kmeans
g++ main.cpp -o lbg && ./lbg
```
