# Lab Task # 07 — Frequency Domain Filtering

> **Digital Image Processing Lab (5th Semester)** • **Department of Software Engineering, University of Azad Jammu and Kashmir**  
> **Instructor:** Engr. Fahad Nisar • **Session:** 2024–28 (SE) • **Notebook:** `2024-SE-37-LAB07.ipynb`[cite: 2, 4, 5]

---

## What This Jupyter File Contains

`2024-SE-37-LAB07.ipynb` is a structured Jupyter Notebook combining code cells, visual output grids, and Markdown explanations for **Lab Task # 07: Frequency Domain Filtering**[cite: 2, 4, 5]:

- **Setup & Core Helpers:** Loads `camera` and `astronaut` as grayscale `float64` images (`R1`), defines `distance_grid()` and `apply_filter()` on the `fftshift`-centred spectrum (`R2`, `R5`), and logs transfer-function bounds (`R3`)[cite: 2, 4].
- **Manual & Code Dry-Runs:** Works through Exercise 1 (trapezoidal, exponential, and raised-cosine low-pass values at $D = 0, 30, 45, 60$) and Exercise 2 (Butterworth notch-reject vs. ideal band-reject ring at offset `(-20, 15)`) in Markdown and verifies them numerically[cite: 2, 4, 5].
- **Low-Pass, Order Sweep, High-Pass & Cutoff Experiments:** Evaluates three low-pass filters at $D_0 = 30$ with ringing/overshoot checks, sweeps exponential order $n = 1, 2, 4, 8$, builds `1 - low_pass` high-pass filters (`R4`), and measures `H > 0.5` fractions across four raised-cosine cutoffs[cite: 2, 4, 5].
- **Convolution Theorem & Lab Tasks 1–2:** Compares spatial wrap-around `5×5` box blurring against frequency-domain filtering, tests high-boost sharpening across three `k` values, removes periodic sine noise with a Butterworth notch-reject filter vs. a band-reject ring (`R6`), and recovers the noise via notch-pass (`1 - notch_reject`, `R4`)[cite: 2, 4, 5].
- **Observations, Viva Q&A & Rule Audit:** Explains each figure in Markdown, includes viva preparation answers, and runs automated assertions checking rules `R1–R6`[cite: 2, 4, 5].

---

## What This Jupyter File Does

1. **Enforces Signal & Spectrum Rules (`R1–R6`):** Converts inputs to `float64` before FFTs, builds filters on the centered spectrum, keeps `.real` after inverse FFTs (clipping only on display), and evaluates denoised outputs against the clean original[cite: 2, 4].
2. **Compares Filter Shapes, Cutoffs & Ringing:** Shows how sharp transitions or higher exponential orders $n$ affect spatial overshoot/ringing, how `low_pass + high_pass` reconstructs the original image, and how widening $D_0$ expands the `H > 0.5` passband[cite: 2, 4, 5].
3. **Proves the Convolution Theorem on a `5×5` Box Filter:** Demonstrates that spatial circular averaging (`np.roll`) matches frequency-domain multiplication within floating-point rounding and exposes negative lobes in `H`[cite: 2, 4].
4. **Sharpens Edges Without Shifting Mean Brightness (Lab Task 1):** Boosts high-frequency detail for three values of $k$ while keeping global mean intensity unchanged[cite: 2, 4, 5].
5. **Isolates & Suppresses Periodic Noise (Lab Task 2):** Adds a two-dimensional sine wave $25\cdot\sin(2\pi(u_0 x/M + v_0 y/N))$ with non-zero `(u0, v0)`, marks both conjugate peaks on the shifted `log1p` spectrum, compares PSNR of the noisy, band-reject ring, and Butterworth notch-reject results against the clean image, and extracts the noise pattern with a notch-pass filter[cite: 2, 4, 5].

---

## How to Run

1. Open **`2024-SE-37-LAB07.ipynb`** in Jupyter Notebook or JupyterLab with Python 3 (`numpy`, `matplotlib`, `scikit-image`)[cite: 2, 4, 5].
2. Click **Kernel → Restart & Run All** to execute all cells cleanly in sequence and display every figure and metric[cite: 2, 4, 5].
3. Save and commit **`2024-SE-37-LAB07.ipynb`** and **`README.md`** to the repository without virtual environments or cache folders[cite: 2, 4, 5].
