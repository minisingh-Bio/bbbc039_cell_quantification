# Fluorescence Microscopy Cell Quantification Pipeline (BBBC039)

An automated bioimage analysis pipeline comparing a classical segmentation baseline (**Otsu + Watershed**) against a pretrained deep-learning model (**Cellpose**) on the **BBBC039** Hoechst-stained nuclei dataset (200 fields of view).

Built in Google Colab (T4 GPU) to replicate the weekly nuclei quantification workflows used in microscopy and cell biology labs.

## Overview

The notebook (`bbbc039_cell_quantification.ipynb`) is structured in two parts:
1. **Part 1 — Single-Image Walkthrough:** Visual sanity-check of both segmentation methods on one BBBC039 field of view, pixel-level **Dice score**, per-cell feature extraction (`regionprops_table`), side-by-side boxplots, and an independent two-sample **t-test** comparing mean cell area.
2. **Part 2 — Full 200-Image Benchmark:** Scales both methods across all 200 BBBC039 images using **instance-level IoU matching** (Hungarian algorithm via `linear_sum_assignment`, IoU ≥ 0.5) to report **Precision, Recall, and F1**, followed by error analysis across crowdedness and image brightness.

## Key Results

### Single-Image Prototype (`image[0]`)
| Metric | Otsu + Watershed | Cellpose |
| :--- | :---: | :---: |
| **Nuclei Detected** | 100 | 108 |
| **Pixel-Level Dice Score** | 0.9400 | **0.9782** |
| **Mean Cell Area (px)** | 639.7 | 650.5 |

* **Two-sample t-test (Cell Area):** `t = 0.287`, **`p = 0.7744`** — no statistically significant difference in average cell area between methods on this image, though Cellpose captured 8 additional nuclei and achieved higher ground-truth overlap.

### Full 200-Image Benchmark (Instance-Level, IoU ≥ 0.5)
| Metric | Otsu + Watershed | Cellpose |
| :--- | :---: | :---: |
| **Dice Score** | `[TBD]` | `[TBD]` |
| **Precision** | `[TBD]` | `[TBD]` |
| **Recall** | `[TBD]` | `[TBD]` |
| **F1 Score** | `[TBD]` | `[TBD]` |

## Technical Notes & Debugging

* **Ground-Truth Mask Decoding (`label()` fix):** BBBC039 PNG masks use a small set of RGB colors to represent categories rather than a unique color per nucleus. Initial RGB color-packing merged ~100 nuclei into just 3 blobs (`GT=3`), crashing instance-level F1 to `0.00`. Switching to binary conversion (`np.any(m[:, :, :3] > 0, axis=2)`) followed by connected-component labeling (`skimage.measure.label`) assigns each separate nucleus its own unique ID. *(Note: touching nuclei with no background gap in the mask remain merged as a single component.)*
* **Why IoU / F1 over Dice:** Pixel-level Dice only evaluates foreground vs. background overlap and can stay artificially high even when touching
