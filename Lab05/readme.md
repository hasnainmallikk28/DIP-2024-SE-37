# Digital Image Processing — Lab 05: Spatial Filtering & Noise Removal

- **Student ID:** `2024-SE-37`
- **Notebook:** `2024-SE-37-LAB05.ipynb`
- **Course:** Digital Image Processing (5th Semester, B.S. Software Engineering)
- **Rules & Rubric Covered:** `R1–R6` & Assessment Rubric (`12 / 12` Marks)

---

## 1. Overview & Engineering Rules (`R1–R6`)

This lab implements 2-D spatial convolution, smoothing kernels, rank-order filtering, synthetic noise generation (`seed=5`), and quantitative quality evaluation (`PSNR` in dB and `SSIM`) on grayscale test images (`camera`, `coins`, and `chelsea`) while keeping original reference arrays immutable.

| Rule | Requirement Summary | Implementation |
| :--- | :--- | :--- |
| **R1** | Preserve spatial dimensions (`H × W`) and use reflect boundary padding | `np.pad(..., mode="reflect")` in `conv2d_loop` and `cv2.BORDER_REFLECT_101` / `copyMakeBorder` in filters |
| **R2** | Perform math in `float64` and round/clip to `[0, 255]` (`uint8`) at the output stage | `to_uint8()` using `np.clip(np.rint(...), 0, 255).astype(np.uint8)` |
| **R3** | Smoothing kernels (`mean_kernel`, `gaussian_kernel`) normalize weights to sum to `1` | Verified `np.isclose(weight_sum, 1.0, atol=1e-12)` across `3×3`, `5×5`, and `7×7` |
| **R4** | Reject even or unsupported kernel sizes cleanly | `_check_odd_size()` and `conv2d_loop` raise `ValueError` on even/non-`{3,5,7}` sizes |
| **R5** | Reproducible noise generation via explicit RNG seed (`seed=5`) | `np.random.default_rng(seed)` in `add_gaussian_noise()` and `add_salt_pepper()` |
| **R6** | Judge noisy and filtered images strictly against the clean original images | `score_clean(name, candidate)` compares candidates directly against `IMAGES[name]` |

---

## 2. Notebook Structure & Rubric Mapping (`12 Marks`)

| Section / Cells | Criterion | Key Deliverables & Verification | Marks |
| :--- | :--- | :--- | :---: |
| **Cells 2–4** | Convolution implementation & verification | `conv2d_loop` with kernel flip (`[::-1, ::-1]`) and reflect padding; verified against `cv2.filter2D`, `cv2.blur`, and `cv2.GaussianBlur` on `camera` | **3** |
| **Cells 5–7, 15–18** | Mean, Gaussian & median filters (`3×3`, `5×5`, `7×7`) | `mean_kernel`, `gaussian_kernel`, `mean_filter`, `gaussian_filter`, `median_filter`; even-size `ValueError` checks; `3×3`, `5×5`, `7×7`, and noisiest-image filter × size grids | **3** |
| **Cell 12** | Noise generation & reproducibility | `add_gaussian_noise(sigma=20.0, seed=5)` and `add_salt_pepper(amount=0.05, seed=5)` with repeat-run `np.array_equal` and MD5 checks | **2** |
| **Cells 8–11** | Dry-run exercises | Hand calculations and code checks for `3×3` spike (`255` on `40` background) and reflect padding around corner `(0, 0)` | **2** |
| **Cells 13–14, 18–19** | Observations & comparisons | Noisy/filtered `PSNR` & `SSIM` tables vs. clean originals plus answers to all 5 observation questions and viva prep | **1** |
| **Cell 20 & Repo** | Repository submission | Restarted-kernel notebook (`2024-SE-37-LAB05.ipynb`) with all outputs visible and `R1–R6` / read-only original integrity check | **1** |

---

## 3. Summary of Dry-Run Calculations

### Dry-Run 1 — `3×3` Spike (`255` Centre, `40` Surround)
- **3×3 Mean (`1/9`):** $\frac{8 \times 40 + 255}{9} = \frac{575}{9} = 63.889 \rightarrow \mathbf{64}$ (`uint8`)
- **3×3 Gaussian ($\frac{1}{16}\begin{bmatrix}1&2&1\\2&4&2\\1&2&1\end{bmatrix}$):** $\frac{160 + 1180 + 160}{16} = \frac{1500}{16} = 93.75 \rightarrow \mathbf{94}$ (`uint8`)
- **3×3 Median:** Sorted `[40, 40, 40, 40, 40, 40, 40, 40, 255]` $\rightarrow \mathbf{40}$ (zero impulse error)

### Dry-Run 2 — Reflect Padding at Corner `(0, 0)` on `3×3` Input
- Padded `3×3` neighbourhood around `(0, 0)` = $\begin{bmatrix} 50 & 40 & 50 \\ 20 & 10 & 20 \\ 50 & 40 & 50 \end{bmatrix}$
- **3×3 Mean at `(0, 0)`:** $\frac{330}{9} = 36.667 \rightarrow \mathbf{37}$ (`uint8`)

---

## 4. Key Observations (vs. Clean Originals)

- **Gaussian Noise:** **Gaussian** filtering preserves local structure and fine detail better than uniform **Mean** filtering for the same window size.
- **Salt-and-Pepper Noise:** **Median** filtering removes `0` and `255` impulses cleanly by rank selection, whereas linear **Mean** and **Gaussian** filters smear impulses into surrounding pixels.
- **Sharp Edges & Kernel Size:** Larger kernels (`5×5` and especially `7×7`) smooth noise more strongly at the cost of sharper edge transitions and fine texture detail. Odd kernel dimensions ensure an exact integer centre `(k // 2)` and unambiguous median index.

---

## 5. How to Run

```bash
jupyter notebook 2024-SE-37-LAB05.ipynb
