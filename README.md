# Fluorescence Microscopy Cell Quantification Pipeline (BBBC039)

An automated bioimage analysis pipeline comparing a classical segmentation baseline (**Otsu + Watershed**) against a pretrained deep-learning model (**Cellpose**) on the **BBBC039** Hoechst-stained nuclei dataset (200 fields of view).

Built in Google Colab (T4 GPU) to replicate the weekly nuclei quantification workflows used in microscopy and cell biology labs.

## Overview

The notebook (`bbbc039_cell_quantification.ipynb`) is structured in two parts:
1. **Part 1 — Single-Image Walkthrough:** Visual sanity-check of both segmentation methods on one BBBC039 field of view (`image[0]`), pixel-level **Dice score**, per-cell feature extraction (`regionprops_table`), side-by-side boxplots, and an independent two-sample **t-test** comparing mean cell area.
2. **Part 2 — Full 200-Image Benchmark:** Scales both methods across all 200 BBBC039 images using **instance-level IoU matching** (Hungarian algorithm via `linear_sum_assignment`, IoU ≥ 0.5) to report **Precision, Recall, and F1**, followed by error analysis across crowdedness and image brightness.

## Key Results

### Single-Image Prototype (`image[0]`)
| Metric | Otsu + Watershed | Cellpose |
| :--- | :---: | :---: |
| **Nuclei Detected** | 100 | 108 |
| **Pixel-Level Dice Score** | 0.9400 | **0.9782** |
| **Mean Cell Area (px)** | 639.7 | 650.5 |

* **Two-sample t-test (Cell Area):** `t = 0.287`, **`p = 0.7744`** — no statistically significant difference in average cell area between the two methods on this image, though Cellpose captured 8 additional nuclei and achieved higher ground-truth overlap.

### Full 200-Image Benchmark (Instance-Level, IoU ≥ 0.5)
*(Total runtime on Colab T4 GPU: ~873.1s / ~14.5 min)*

| Metric | Otsu + Watershed | Cellpose |
| :--- | :---: | :---: |
| **Dice Score** | 0.9214 | **0.9700** |
| **Precision** | 0.7452 | **0.8060** |
| **Recall** | 0.8031 | **0.9144** |
| **F1 Score** | 0.7719 | **0.8549** |

**Takeaway:** Cellpose outperforms Otsu + Watershed on every metric across the 200-image benchmark, improving **cell-level F1 by +0.0830** (`0.8549` vs. `0.7719`) and **Recall by +0.1113** (`0.9144` vs. `0.8031`).

### Failure Analysis (Worst-Case Images)
* **Otsu + Watershed failure (`idx=68`, `GT=0`):** On an empty frame with uneven background glare, Otsu always forces a brightness threshold and shattered the background into **974 fake cells** (`F1 = 0.00`). Cellpose correctly recognized there were no nuclei (`n = 0`, `F1 = 1.00`).
* **Cellpose failure (`idx=91`, `GT=46`):** On a sparse, noisy frame, Cellpose over-detected faint debris/background specks (`n = 153`, `F1 = 0.23`), lowering precision. Otsu + Watershed ignored the dim artifacts and scored higher on this specific frame (`n = 52`, `F1 = 0.43`).

## Technical Notes & Debugging

* **Ground-Truth Mask Decoding (`label()` fix):** BBBC039 PNG masks use a small set of RGB colors to represent categories rather than a unique color per nucleus. Initial RGB color-packing merged ~100 nuclei into just 3 blobs (`GT=3`), crashing instance-level F1 to `0.00`. Switching to binary conversion (`np.any(m[:, :, :3] > 0, axis=2)`) followed by connected-component labeling (`skimage.measure.label`) assigns each separate nucleus its own unique ID. *(Note: touching nuclei with no background gap in the mask remain merged as a single component.)*
* **Why IoU / F1 over Dice:** Pixel-level Dice only evaluates foreground vs. background overlap and can stay artificially high even when touching nuclei are merged or split. One-to-one instance matching at IoU ≥ 0.5 explicitly penalizes merging, splitting, false positives, and missed dim nuclei.

## Repository Structure

```text
├── bbbc039_cell_quantification.ipynb   # Full Colab notebook with outputs & plots
├── all_cell_measurements.csv           # Per-cell measurements (single-image prototype)
├── bbbc039_200_results.csv             # Per-image metrics across all 200 BBBC039 images
└── README.md
