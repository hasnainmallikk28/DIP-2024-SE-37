# Digital Image Processing — Lab 04: Geometric Image Transformations

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-cv2-green.svg)
![NumPy](https://img.shields.io/badge/NumPy-Array%20Processing-013243.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg)

* **Student Name:** Hasnain Malik
* **Roll Number:** `2024-SE-37`
* **Course:** Digital Image Processing (5th Semester, B.S. Software Engineering)
* **Primary Notebook:** `2024-SE-37-LAB04.ipynb`
* **Reference Source Image:** `image.png` (`4000 × 2000` px, 3-channel `uint8` RGB)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Environment, Libraries & Dependencies](#2-environment-libraries--dependencies)
3. [Repository Architecture](#3-repository-architecture)
4. [Notebook Pipeline Breakdown (Parts A–H)](#4-notebook-pipeline-breakdown-parts-ah)
5. [Mathematical & Algorithmic Foundations](#5-mathematical--algorithmic-foundations)
6. [Unified `transform()` API Reference](#6-unified-transform-api-reference)
7. [Input Validation, Safety Limits & Error Handling](#7-input-validation-safety-limits--error-handling)
8. [Interpolation Comparison & Visual Analysis](#8-interpolation-comparison--visual-analysis)
9. [Verification, Boundary Testing & Integrity Checks](#9-verification-boundary-testing--integrity-checks)
10. [Setup & Execution Guide](#10-setup--execution-guide)

---

## 1. Project Overview

This repository contains the complete implementation, experimental outputs, and verification suite for **Digital Image Processing Lab 04**. The objective of the lab is to design and validate a reusable, non-destructive geometric transformation engine in Python capable of performing **scaling**, **cropping**, **flipping**, **translation**, and **rotation** on digital images.

Key engineering principles enforced throughout the notebook:
* **Non-Destructive Execution:** The source image (`image.png`) is loaded once, converted to `RGB`, locked as read-only (`original.setflags(write=False)`), and verified via a cryptographic `SHA-256` hash (`ORIGINAL_SHA256`) at the start and end of execution. Every transformation returns a newly allocated `uint8` NumPy array without mutating or aliasing the input.
* **Strict Pre-Execution Validation:** Custom exception classes (`ImageLoadError` and `TransformError`) catch missing/corrupt files, malformed arguments, non-finite numbers (`NaN`, `inf`, `-inf`), type mismatches (such as booleans passed as numbers), out-of-bounds coordinates, and excessive memory allocations before OpenCV kernels are invoked.
* **Color Space Consistency:** OpenCV decodes images in `BGR` byte order by default while Matplotlib renders in `RGB`. The pipeline normalizes images to `RGB` immediately upon loading and converts back to `BGR` exclusively inside the PNG writer (`save_output()`), eliminating channel-swap bugs across all plots and saved files.

---

## 2. Environment, Libraries & Dependencies

All code was developed and tested in **Anaconda / Jupyter Notebook** using standard scientific Python packages:

| Library / Module | Role in Lab 04 | Specific Functions & Classes Used |
| :--- | :--- | :--- |
| **`cv2` (OpenCV)** | Image I/O, geometric transformations, interpolation, and edge energy computation | `cv2.imread`, `cv2.imwrite`, `cv2.cvtColor`, `cv2.resize`, `cv2.flip`, `cv2.warpAffine`, `cv2.Sobel`, `cv2.INTER_NEAREST`, `cv2.INTER_LINEAR`, `cv2.INTER_CUBIC`, `cv2.INTER_LANCZOS4`, `cv2.BORDER_CONSTANT` |
| **`numpy` (`np`)** | N-dimensional array storage, read-only memory locking, dtype enforcement, and pixel-diff checks | `np.ndarray`, `np.uint8`, `np.int16`, `np.float32`, `np.full_like`, `np.array_equal`, `np.hypot`, `np.max`, `np.abs` |
| **`matplotlib.pyplot` (`plt`)** | Side-by-side comparison figures, ROI bounding boxes, and multi-panel interpolation grids | `plt.subplots`, `plt.Rectangle`, `plt.tight_layout`, `plt.show` |
| **`os` & `pathlib.Path`** | Cross-platform path validation, directory creation, and file existence/size checks | `os.path.exists`, `os.path.isfile`, `os.path.getsize`, `os.fspath`, `os.getcwd`, `os.chdir`, `Path.mkdir`, `Path.glob` |
| **`math`** | Finite checks, trigonometric rotation matrices, rounding, and bounding-box sizing | `math.isfinite`, `math.fmod`, `math.radians`, `math.cos`, `math.sin`, `math.floor`, `math.ceil` |
| **`hashlib`** | Cryptographic verification that source image bytes remain untouched | `hashlib.sha256` |
| **`tempfile`** | Isolated temporary directory testing for corrupt, empty, and directory path rejections | `tempfile.TemporaryDirectory` |
| **`collections.namedtuple`** | Declarative parameter schemas (`ParamSpec`) for interactive prompt parsing | `namedtuple` |

---

## 3. Repository Architecture

```text
├── 2024-SE-37-LAB04.ipynb                # Main Jupyter Notebook (Setup + Parts A through H with saved outputs)
├── image.png                             # Original 4000 x 2000 px RGB input image
├── README.md                             # Comprehensive technical documentation
└── saved_results/                        # Directory containing all generated PNG outputs
    ├── d1_scale_proportional_up.png      # Proportional enlargement (sx=1.25, sy=1.25, bicubic -> 5000x2500)
    ├── d2_scale_nonproportional_down.png # Non-proportional reduction (sx=0.6, sy=0.35, bilinear -> 2400x700)
    ├── d3_crop_region.png                # Rectangular crop with ROI overlay (2200x1300)
    ├── d4_flip_horizontal.png            # Horizontal mirror reflection (4000x2000)
    ├── d4_flip_vertical.png              # Vertical mirror reflection (4000x2000)
    ├── d4_flip_both.png                  # Combined horizontal + vertical flip (4000x2000)
    ├── d5_translate_pos_right_down.png   # Positive translation shift (tx=+220, ty=+140, 4000x2000)
    ├── d6_translate_neg_left_up.png      # Negative translation shift (tx=-220, ty=-140, 4000x2000)
    ├── d7_rotate_pos_expand.png          # Positive CCW rotation with canvas expansion (angle=+35, 4424x3933)
    ├── d8_rotate_neg_fixed.png           # Negative CW rotation on fixed canvas (angle=-25, 4000x2000)
    ├── e_patch_zoom_nearest.png          # 6.0x enlarged high-detail patch using Nearest-Neighbour (540x540)
    ├── e_patch_zoom_bilinear.png         # 6.0x enlarged high-detail patch using Bilinear (540x540)
    ├── e_patch_zoom_bicubic.png          # 6.0x enlarged high-detail patch using Bicubic (540x540)
    └── e_patch_zoom_lanczos.png          # 6.0x enlarged high-detail patch using Lanczos-4 (540x540)
