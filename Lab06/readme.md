# Lab Task 06 — Discrete Fourier Transform and Spectrum Analysis

> **Digital Image Processing Lab (5th Semester)** • **Department of Software Engineering, University of Azad Jammu and Kashmir**  
> **Instructor:** Engr. Fahad Nisar • **Session:** 2024–28 (SE) • **Notebook:** `2024-SE-37-LAB06.ipynb`[cite: 1, 2]

---

## Overview

This repository contains the completed, restarted-kernel Jupyter Notebook (`2024-SE-37-LAB06.ipynb`) for **Lab Task # 06: Discrete Fourier Transform and Spectrum Analysis**[cite: 1, 2]. The notebook covers 2-D Discrete Fourier Transform (DFT) computation, magnitude and phase extraction, `fftshift` centering and `log1p` spectrum visualization, synthetic spatial-frequency stripe analysis, radial energy concentration on real grayscale images, lossless inverse reconstruction via `ifftshift` + `ifft2`, and the checkerboard artifact produced when `ifftshift` is skipped[cite: 1, 2].

---

## Transform Rules Enforced (`R1–R6`)

| Rule | Requirement | Enforcement in Notebook |
| :--- | :--- | :--- |
| **R1** | Cast every image to `float64` before any FFT math; never run FFT operations on `uint8` arrays | Grayscale test images, dry-run arrays, and stripe grids are cast to `np.float64` and validated inside `run_dft2()` |
| **R2** | `F[0, 0].real` equals `img.sum()`, and `F[0, 0].real / img.size` equals `img.mean()` | Verified on both real test images (`camera` and `chelsea`) alongside `math.fsum` and exact `int64` sums |
| **R3** | Apply `np.fft.fftshift` before spectrum display/measurement, and `np.fft.ifftshift` immediately before `np.fft.ifft2` | `center_dft()` returns a `CenteredDFT` type required by display, energy, and `recon_from_centered()` helpers |
| **R4** | Display magnitude on a `np.log1p` scale; never plot raw magnitude or an unshifted spectrum | `plot_log_spectrum()` enforces `CenteredDFT`, checks the centered DC peak, and plots `np.log1p(np.abs(Fs))` |
| **R5** | Keep `.real` after inverse transform and verify the maximum imaginary part is rounding-error scale | Checked for every reconstructed image alongside `max \|recon - orig\|` |
| **R6** | Read frequency from distance to the shifted centre and direction from peak angle, not raw array indices | Evaluated on synthetic stripe images at `N = 256` across horizontal, vertical, and diagonal `(u, v)` pairs[cite: 1, 2]

---

## Notebook Structure & Contents

| Section | Focus Area | Key Deliverables |
| :--- | :--- | :--- |
| **1. Setup & Rule Helpers** | Environment & guardrails | Library versions (`NumPy`, `Matplotlib`, `scikit-image`), `run_dft2`, `CenteredDFT`, `center_dft`, `recon_from_centered`, `plot_log_spectrum` |
| **2. Test Image Loading** | Real grayscale datasets | `camera` and `chelsea` converted to grayscale, read-only originals preserved, `float64` copies created |
| **3. Forward 2-D FFT & DC Check** | `np.fft.fft2` (`R1`, `R2`) | FFT shape and `dtype`, `F[0, 0]` vs. `img.sum()`, `img.mean()`, `math.fsum`, and integer sum |
| **4. Dry-Run Exercise 1** | `4×4` stripe-down image | Hand calculation of `F[0, 0] = 160` and `F[2, 0] = -64`, axis (`v` vs. `u`) analysis, and code check |
| **5. Magnitude & Phase** | Spectral components | `np.abs(F)` and `np.angle(F)` (in radians and degrees) min/max ranges and DC location check |
| **6. `fftshift`, Dry-Run 2 & Grid** | Centering & visualization | `(7, 9)` DC shift to `(3, 4)` via `length // 2` rule and side-by-side real image + `log1p` spectrum grid |
| **7. Synthetic Stripes & Peaks** | `stripes(u, v)` at `N = 256` | Horizontal, vertical, and diagonal `(u, v)` stripe images with shifted `log1p` spectra, marked peaks, radius, and angle |
| **8. Energy Concentration** | Radial power distribution | Fraction of total `\|Fs\|^2` energy inside two radii around the shifted centre for both real images |
| **9. Inverse FFT & Checkerboard** | Reconstruction (`R3`, `R5`) | Lossless reconstruction via `ifftshift` then `ifft2` vs. 3-panel checkerboard artifact when `ifftshift` is skipped |
| **10–12. Analysis, Viva & Audit** | Documentation & checks | Figure-referenced written answers, viva preparation Q&A, and automated `R1–R6` compliance assertions[cite: 1, 2, 3]

---

## Assessment Rubric Alignment (12 Marks)

- **Forward Transform & DC-Term Verification (3 Marks):** `float64` input enforcement and `F[0, 0]` matching `img.sum()` and `img.mean()` on both real images
- **Spectrum Display — Magnitude, Phase, Log Scale, Shift (3 Marks):** Magnitude and phase ranges reported; all spectrum displays use `log1p` after `fftshift` with no raw or unshifted plots
- **Synthetic Stripe Tests & Peak Reading (2 Marks):** Three `(u, v)` test cases at `N = 256` (including a diagonal pair) with peak position, distance, and direction verified
- **Inverse FFT Reconstruction (2 Marks):** Exact reconstruction within rounding error and demonstration/explanation of the missing-`ifftshift` checkerboard artifact
- **Dry-Run Exercises (1 Mark):** Both hand calculations (`4×4` stripe-down and `(7, 9)` shifted centre) completed and matched against computed results
- **Energy Concentration & Repository Submission (1 Mark):** Two radii evaluated on both real images with interpretation, plus a clean, runnable restarted-kernel notebook in the repository[cite: 1, 2, 3]

---

## How to Run

1. Open **`2024-SE-37-LAB06.ipynb`** in Jupyter Notebook / JupyterLab using your Python 3 environment (`numpy`, `matplotlib`, `scikit-image`).
2. Select **Kernel → Restart & Run All** so every cell executes cleanly in order and all plots, tables, and markdown sections remain visible[cite: 2, 3].
3. Save the notebook and commit `2024-SE-37-LAB06.ipynb` and `README.md` to the repository (excluding virtual environments and cache directories)[cite: 2].
