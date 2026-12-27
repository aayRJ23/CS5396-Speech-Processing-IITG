# Assignment 5 — HMM Problem 1: Evaluation (Forward & Backward Procedures)

- **Course:** CS5396 — Speech Processing, IIT Guwahati
- **Instructor:** Prof. Pradip K. Das
- **Archive:** `264101001_HMM1.zip`

---

## Problem Statement

Given a Hidden Markov Model **`λ = (A, B, π)`** and an observation sequence **`O = O₁, O₂, …, O_T`**, compute **`P(O | λ)`** — the probability that the model generated the observed sequence.

This program solves the problem using both the **Forward (`α`)** and **Backward (`β`)** dynamic programming procedures in `O(N²T)` time and verifies that both yield the exact same probability.

---

## Mathematical Summary

### Forward Procedure (`α`)
- **Initialization:** `α₁(i) = π_i · b_i(O₁)`
- **Induction:** `α_{t+1}(j) = [ Σ_i α_t(i) · a_{ij} ] · b_j(O_{t+1})`
- **Termination:** `P(O | λ) = Σ_i α_T(i)`

### Backward Procedure (`β`)
- **Initialization:** `β_T(i) = 1`
- **Induction:** `β_t(i) = Σ_j a_{ij} · b_j(O_{t+1}) · β_{t+1}(j)`
- **Termination:** `P(O | λ) = Σ_i π_i · b_i(O₁) · β₁(i)`

> **Note:** Input observation symbols are `1..32` in the file and are automatically converted to `0..31` internally for C++ array indexing. Probabilities are printed in scientific notation because values are extremely small (`~1e-128`).

---

## Model Settings (`main.cpp`)

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `N` | `5` | Number of hidden states |
| `M` | `32` | Number of discrete observation symbols (codebook size) |
| `MAX_T` | `150` | Maximum allowed observation sequence length |
| `T` (given input) | `85` | Length of `HMM_OBSERVATION_SEQUENCE_1.txt` |

---

## Contents of `264101001_HMM1.zip`

| File | Description |
| :--- | :--- |
| `264101001_HMM1/HMM1.sln` | Visual Studio 2010 solution file |
| `264101001_HMM1/HMM1/main.cpp` | Complete Forward & Backward C++ source code |
| `264101001_HMM1/HMM1/HMM1.vcxproj*` | Project files |
| `264101001_HMM1/HMM1/Initial_Model.txt` | Given model `λ = (A, B, π)` (`5×5`, `5×32`, `1×5`) |
| `264101001_HMM1/HMM1/HMM_OBSERVATION_SEQUENCE_1.txt` | Given observation sequence (`T = 85`) |
| `264101001_HMM1/HMM1/alpha.txt`, `beta.txt` | Generated `T × N` tables for verification |
| `264101001_HMM1/README.txt` | Original submission readme |

---

## How to Run

1. Download and **extract** `264101001_HMM1.zip`.
2. Open `264101001_HMM1/HMM1.sln` in **Visual Studio 2010** (or newer Visual Studio).
3. Press **`F7`** to build and **`Ctrl + F5`** to run.
4. The program prints the model summary, `P(O | λ)` from both Forward and Backward procedures, confirms that they match, and saves `alpha.txt` and `beta.txt`.

---

## Verified Result

```text
P(O | lambda) using FORWARD  procedure = 1.1541223272e-128
P(O | lambda) using BACKWARD procedure = 1.1541223272e-128
Forward and backward results MATCH.
```

**Sanity Check:** In `Initial_Model.txt`, every emission entry in `B` is `1/32` and every row of `A` sums to `1`, so theoretically `P(O | λ) = (1/32)^85 = 1.1541223272e-128` — an exact match.

![Assignment 5 Output](../assets/hmm1_output.png)

### Linux / macOS / MinGW (`g++`)

Pure standard C++ (no Windows headers). Run inside `264101001_HMM1/HMM1/`:

```bash
g++ main.cpp -o hmm1
./hmm1
```
