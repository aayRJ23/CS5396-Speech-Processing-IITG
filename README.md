# CS5396: Speech Processing — IIT Guwahati

Complete C/C++ assignment submissions and documentation for **CS5396: Speech Processing** in the M.Tech CSE program at the **Indian Institute of Technology Guwahati**, taught by **[Prof. Pradip K. Das](https://www.iitg.ac.in/pkdas/)**.

Each assignment folder contains a clean, ready-to-run **Visual Studio (`.sln`) project archive (`.zip`)** alongside a beginner-friendly `README.md` covering the problem statement, algorithm, parameters, and step-by-step build/run instructions.

---

## Course Details

| Field | Details |
| :--- | :--- |
| **Course** | CS5396 — Speech Processing (3-0-0-6) |
| **Department** | Computer Science and Engineering, IIT Guwahati |
| **Instructor** | [Prof. Pradip K. Das](https://www.iitg.ac.in/pkdas/) (`pkdas@iitg.ac.in`) |
| **Language / IDE** | C / C++ — Visual Studio 2010 (Win32 Console Application; also builds on newer Visual Studio versions) |
| **Author** | Aayush Raj — M.Tech CSE, IIT Guwahati (Roll No: `264101001`) |

---

## About the Author

I am **Aayush Raj**, an M.Tech student in the Department of Computer Science and Engineering at **IIT Guwahati** (Roll No: `264101001`). This repository archives my actual coursework submissions for **CS5396: Speech Processing**, organized cleanly so anyone learning classical speech processing—endpoint detection, LPC/cepstral analysis, vector quantization, and Hidden Markov Models—can inspect the methodology, download the project archives, and run every program directly.

---

## Assignments Index

| # | Folder | Topic | Archive / File | Key Result / Note |
| :-: | :--- | :--- | :--- | :--- |
| 1A | [`Assignment-1A-YesNo-Flowchart`](./Assignment-1A-YesNo-Flowchart) | Flowchart & Core Code Snippets for Yes/No Detection | `AAYUSH_RAJ_264101001_SpeechProcessing_Assign-1A.pdf` | Handwritten A4 scanned flowchart & algorithms |
| 1B | [`Assignment-1B-YesNo-Recorded`](./Assignment-1B-YesNo-Recorded) | Yes/No Detection (Recorded Audio Files) | `264101001_yes_no.zip` | DC shift, normalization, Energy & ZCR endpointing |
| 2 | [`Assignment-2-YesNo-Live`](./Assignment-2-YesNo-Live) | Yes/No Detection (Live Microphone Input) | `264101001_yes_no_2.zip` | 3s Win32 `waveIn` recording + playback |
| 3 | [`Assignment-3-Vowel-Recognition`](./Assignment-3-Vowel-Recognition) | Vowel Recognition (`/a/, /e/, /i/, /o/, /u/`) | `AS3_264101001.zip` | LPC + Cepstrum + Tokhura distance — **50/50 (100%)** |
| 4 | [`Assignment-4-KMeans-LBG`](./Assignment-4-KMeans-LBG) | Vector Quantization: K-Means & LBG | `K-Means/` & `LBG/` `.zip` archives | Codebook size `k = 8` on `Universe.csv` (6,340 vectors) |
| 5 | [`Assignment-5-HMM1-Evaluation`](./Assignment-5-HMM1-Evaluation) | HMM Problem 1 — Evaluation (Forward & Backward) | `264101001_HMM1.zip` | `P(O \| λ) = 1.1541223272e-128` (exact match) |
| 6 | [`Assignment-6-HMM2-Viterbi`](./Assignment-6-HMM2-Viterbi) | HMM Problem 2 — Decoding (Viterbi Algorithm) | `264101001_HMM2.zip` | `P* = 1.8465957236e-131` |
| 7 | [`Assignment-7-HMM3-BaumWelch`](./Assignment-7-HMM3-BaumWelch) | HMM Problem 3 — Training (Baum-Welch) | `264101001_HMM3.zip` | `P(O \| λ): 1.15e-128 → 6.36e-52` (20 iters) |

---

## Why `.zip` Archives?

These assignments were built as **Visual Studio 2010 Win32 Console Applications** (using `.sln`/`.vcxproj` project structures and Windows APIs such as `winmm.lib` for live microphone recording). Keeping each project packaged as a clean `.zip`—with Visual Studio cache folders (`Debug/`, `ipch/`, `.sdf`, `.suo`) stripped out—lets you download a single archive, extract it, double-click the `.sln` file, and run it immediately with the expected working directory and input files intact.

---

## Quick Start (Running Any Assignment)

1. Open the assignment folder you want above (or download the whole repository as a ZIP).
2. Download the `.zip` file inside that folder and **extract** it completely.
3. Open the extracted `.sln` file in **Visual Studio 2010** *(or a newer Visual Studio version—if prompted, accept the project retargeting prompt)*.
4. Press **`F7`** (or **Build → Build Solution**) to compile.
5. Press **`Ctrl + F5`** (**Debug → Start Without Debugging**) to run and keep the console window open.

> **Tip:** Always run from Visual Studio (or launch the compiled `.exe` from inside the project folder containing `main.cpp`) so relative input paths (`silence.txt`, `recordings/`, `Universe.csv`, `Initial_Model.txt`, etc.) are found automatically.

### Running on Linux / macOS / MinGW (`g++`)

Although these projects include Visual Studio `.sln` files, **Assignments 3–7 compile directly with `g++`** (verified with GCC) — no Visual Studio required:

| Assignment | Direct `g++` Build? | Command (run inside the folder containing `main.cpp`) |
| :--- | :-: | :--- |
| **1B — Yes/No (Recorded)** | Needs minor edit | Uses MSVC-specific `fopen_s` / `fscanf_s`; replace with standard `fopen` / `fscanf` to compile with `g++` |
| **2 — Yes/No (Live Mic)** | Windows only | Uses Win32 `<Windows.h>` and `winmm.lib` (`waveIn` / `waveOut`) |
| **3 — Vowel Recognition** | Yes | `g++ -std=c++11 main.cpp -o vowel_recognition && ./vowel_recognition` |
| **4 — K-Means & LBG** | Yes | `g++ main.cpp -o kmeans && ./kmeans` &nbsp;/&nbsp; `g++ main.cpp -o lbg && ./lbg` |
| **5 — HMM1 (Forward/Backward)** | Yes | `g++ main.cpp -o hmm1 && ./hmm1` |
| **6 — HMM2 (Viterbi)** | Yes | `g++ main.cpp -o hmm2 && ./hmm2` |
| **7 — HMM3 (Baum-Welch)** | Yes | `g++ main.cpp -o hmm3 && ./hmm3` |

*(You can also download all archives from the [**`v1.0` Release**](https://github.com/aayRJ23/CS5396-Speech-Processing-IITG/releases/tag/v1.0) page.)*

---

## Results Preview

All charts and terminal outputs below were generated directly by running the compiled C/C++ programs on the included datasets.

![Assignment 3: Vowel Recognition Results](./assets/vowel_recognition_results.png)

![Assignment 4: K-Means vs LBG Vector Quantization](./assets/kmeans_vs_lbg_distortion.png)

![Assignment 7: HMM Baum-Welch Training and Decoding](./assets/hmm_baum_welch_convergence.png)

---

## Topics Covered (End-to-End Classical Speech Pipeline)

```text
Audio Capture (CoolEdit / Win32 waveIn)
  └─► Pre-processing (DC Shift Removal, Amplitude Normalization)
        └─► Time-Domain Features (Short-Term Energy, Zero Crossing Rate)
              └─► Spectral Features (Hamming Window, Autocorrelation Ri, LPC Ai, Cepstrum Ci)
                    └─► Vector Quantization (Tokhura Distance, K-Means, LBG Codebook)
                          └─► Sequence Modeling (HMM: Forward/Backward, Viterbi, Baum-Welch)
```

---

## Algorithms & Implementations Covered

- **Yes/No Word Detection (Offline & Live):** DC shift removal from silence calibration, amplitude normalization, frame-wise Short-Term Energy and Zero Crossing Rate (ZCR), ambient noise thresholding, endpoint detection, and real-time 3-second microphone recording + playback using Windows Multimedia API (`waveIn` / `waveOut`, `winmm.lib`).
- **Vowel Recognition (`/a/, /e/, /i/, /o/, /u/`):** Steady-frame selection, Hamming windowing, autocorrelation (`Ri`), Linear Predictive Coding (`Ai`) via Levinson-Durbin recursion, cepstral coefficients (`Ci`), reference template averaging across 20 utterances per vowel, and classification using **Tokhura's weighted distance** with confusion matrix reporting (`50/50 = 100%`).
- **Vector Quantization (`K = 8` Codebook Design):** Both **K-Means (Generalized Lloyd Algorithm)** and **LBG (Linde-Buzo-Gray) splitting** with `ε = 0.03` on `Universe.csv` (6,340 twelve-dimensional cepstral vectors) using Tokhura distance.
- **Hidden Markov Models (HMM Problems 1, 2 & 3):** Complete C++ solutions for a 5-state, 32-symbol discrete left-to-right HMM:
  - **Problem 1 (Evaluation):** Forward (`α`) and Backward (`β`) procedures computing `P(O | λ)`.
  - **Problem 2 (Decoding):** Viterbi dynamic programming algorithm finding optimal state sequence `Q*` and `P*`.
  - **Problem 3 (Training / Re-estimation):** Baum-Welch (EM) algorithm over 20 iterations with `1e-30` probability flooring while preserving stochastic rows.

---

## Frequently Asked Questions (FAQ)

### How do I run these assignments?
Download the `.zip` archive from the assignment folder, extract it completely, open the `.sln` file in Visual Studio 2010 (or a newer Visual Studio—accept the retargeting prompt if shown), press **`F7`** to build, and **`Ctrl + F5`** to run.

### Does this repository include solutions for HMM Problem 1, HMM Problem 2, and HMM Problem 3 in C++?
Yes. Check [`Assignment-5-HMM1-Evaluation`](./Assignment-5-HMM1-Evaluation) (Forward & Backward), [`Assignment-6-HMM2-Viterbi`](./Assignment-6-HMM2-Viterbi) (Viterbi), and [`Assignment-7-HMM3-BaumWelch`](./Assignment-7-HMM3-BaumWelch) (Baum-Welch). Each archive includes the sample `Initial_Model.txt` and `HMM_OBSERVATION_SEQUENCE_1.txt` files so you can verify outputs immediately.

### Are the vowel audio recordings included for Assignment 3 (Vowel Recognition)?
Yes. All 150 trimmed recordings (`recordings/`, 5 vowels × 30 utterances), the `reference/` templates, and the 320-sample instructor validation file (`test.txt`, `dump_*_test.txt`) are included inside `AS3_264101001.zip`. Only the 400 generated intermediate files inside `output/` were cleared to keep the download compact—running Option `1 = Training` regenerates them automatically.

### Are K-Means and LBG both implemented with `Universe.csv`?
Yes. [`Assignment-4-KMeans-LBG`](./Assignment-4-KMeans-LBG) contains separate Visual Studio projects for both **K-Means** and **LBG**, each bundled with `Universe.csv` (6,340 × 12) and the generated 8 × 12 codebook output.

---

## References

- L. Rabiner and B. H. Juang, *Fundamentals of Speech Recognition*, Prentice Hall, 1993.
- L. Rabiner and R. W. Schafer, *Digital Processing of Speech Signals*, Prentice Hall, 1978.
- A. Gersho and R. M. Gray, *Vector Quantization and Signal Compression*, Kluwer Academic, 1991.
- Official Course & Instructor Page: [Prof. Pradip K. Das — IIT Guwahati](https://www.iitg.ac.in/pkdas/)

---

## Academic Notice

This repository is shared for **learning and reference purposes**. If you are currently enrolled in CS5396 or a similar speech processing course, please follow IIT Guwahati's academic integrity guidelines and write your own implementations.

If this repository helped you understand speech processing concepts or saved you setup time, consider giving it a **Star** so other students can find it more easily.

## License

This project is licensed under the [MIT License](./LICENSE) — see the file for details.
