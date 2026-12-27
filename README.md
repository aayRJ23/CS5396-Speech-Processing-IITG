# CS5396: Speech Processing — IIT Guwahati

Complete C/C++ assignment submissions and documentation for the **CS5396: Speech Processing** course at the **Indian Institute of Technology Guwahati (IIT Guwahati)**, taught by **[Prof. Pradip K. Das](https://www.iitg.ac.in/pkdas/)**.

Each assignment folder contains a clean, ready-to-open **Visual Studio (`.sln`) project archive (`.zip`)** (or PDF for the handwritten flowchart task) along with a standalone beginner-friendly `README.md` covering the problem statement, algorithm, parameters, and step-by-step instructions to build and run.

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

> **Note on numbering:** Assignment 7 in this repository corresponds to the course post titled **CS 5396 Assignment 6 HMM 3** (HMM Problem 3). It is placed in its own folder (`Assignment-7-HMM3-BaumWelch`) to keep each HMM problem distinct and easy to browse.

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

## References

- L. Rabiner and B. H. Juang, *Fundamentals of Speech Recognition*, Prentice Hall, 1993.
- L. Rabiner and R. W. Schafer, *Digital Processing of Speech Signals*, Prentice Hall, 1978.
- A. Gersho and R. M. Gray, *Vector Quantization and Signal Compression*, Kluwer Academic, 1991.
- Official Course & Instructor Page: [Prof. Pradip K. Das — IIT Guwahati](https://www.iitg.ac.in/pkdas/)

---

## Academic Notice

This repository is shared for **learning and reference purposes**. If you are currently enrolled in CS5396 or a similar speech processing course, please follow IIT Guwahati's academic integrity guidelines and write your own implementations.
