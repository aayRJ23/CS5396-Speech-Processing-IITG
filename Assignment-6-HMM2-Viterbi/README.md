# Assignment 6 — HMM Problem 2: Decoding (Viterbi Algorithm)

- **Course:** CS5396 — Speech Processing, IIT Guwahati
- **Instructor:** Prof. Pradip K. Das
- **Archive:** `264101001_HMM2.zip`

---

## Problem Statement

Write a C++ program to solve **HMM Problem 2** using the **Viterbi Algorithm**: given a model `λ = (A, B, π)` and an observation sequence `O = O₁, O₂, …, O_T`, find the single most likely (optimal) hidden state sequence `Q* = q₁*, q₂*, …, q_T*` and its probability `P*`, and print the state sequence directly beneath the observation sequence.

---

## Mathematical Summary (`O(N²T)`)

1. **Initialization:**
   `δ₁(i) = π_i · b_i(O₁)`, &nbsp; `ψ₁(i) = 0`
2. **Recursion** (`t = 2..T`):
   `δ_t(j) = max_i [ δ_{t-1}(i) · a_{ij} ] · b_j(O_t)`
   `ψ_t(j) = argmax_i [ δ_{t-1}(i) · a_{ij} ]`
3. **Termination:**
   `P* = max_i δ_T(i)`, &nbsp; `q_T* = argmax_i δ_T(i)`
4. **Backtracking** (`t = T-1..1`):
   `q_t* = ψ_{t+1}(q_{t+1}*)`

> **Note:** Observation symbols (`1..32`) and states (`1..5`) are stored `0`-based internally and printed back as `1`-based to match the course notes.

---

## Model Settings (`main.cpp`)

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `N` | `5` | Number of hidden states |
| `M` | `32` | Number of observation symbols (codebook size) |
| `MAX_T` | `150` | Maximum observation sequence length |
| `T` (given input) | `85` | Length of `HMM_OBSERVATION_SEQUENCE_1.txt` |

---

## Contents of `264101001_HMM2.zip`

| File | Description |
| :--- | :--- |
| `264101001_HMM2/HMM2.sln` | Visual Studio 2010 solution file |
| `264101001_HMM2/HMM2/main.cpp` | Complete Viterbi Algorithm C++ source code |
| `264101001_HMM2/HMM2/HMM2.vcxproj*` | Project files |
| `264101001_HMM2/HMM2/Initial_Model.txt` | Given model `λ = (A, B, π)` (`5×5`, `5×32`, `1×5`) |
| `264101001_HMM2/HMM2/HMM_OBSERVATION_SEQUENCE_1.txt` | Given observation sequence (`T = 85`) |
| `264101001_HMM2/HMM2/state_sequence.txt` | Saved output (`P*`, observations, and aligned best state sequence) |
| `264101001_HMM2/README.txt` | Original submission readme |

---

## How to Run

1. Download and **extract** `264101001_HMM2.zip`.
2. Open `264101001_HMM2/HMM2.sln` in **Visual Studio 2010** (or newer Visual Studio).
3. Press **`F7`** to build and **`Ctrl + F5`** to run.
4. The console prints `P*` in scientific notation followed by `t`, `O`, and `Q*` aligned in blocks of 20 columns per row, and writes the result to `state_sequence.txt`.

---

## Verified Result

```text
P* = 1.8465957236e-131
State sequence: 1 2 3 4 5 5 5 ... 5   (stays in state 5 from t = 5 to t = 85)
```

**Sanity Check:** With uniform emission probabilities `B[j][k] = 1/32` and left-to-right transitions (`0.8` self-loop, `0.2` next state, `a₅₅ = 1.0`), the optimal path transitions `1→2→3→4→5` as early as possible: `0.2⁴ × (1/32)⁸⁵ = 1.8465957236e-131` — an exact match.

![Assignment 6 Output](../assets/hmm2_output.png)

### Linux / macOS / MinGW (`g++`)

Pure standard C++ (no Windows headers). Run inside `264101001_HMM2/HMM2/`:

```bash
g++ main.cpp -o hmm2
./hmm2
```
