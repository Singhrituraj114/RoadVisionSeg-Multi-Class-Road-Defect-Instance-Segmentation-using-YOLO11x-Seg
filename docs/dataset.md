# 📂 Dataset

## Overview

| Property | Value |
|---|---|
| Name | Road Defects Segmentation |
| Source | [Roboflow Universe](https://universe.roboflow.com/) |
| Task | Instance Segmentation |
| Annotation Format | YOLO Segmentation (polygon) |
| Image Size | 640 × 640 |
| Image Format | JPEG |
| Color Space | RGB |

## Split Statistics

| Split | Images | Percentage |
|---|---:|---:|
| Training | 15,390 | 90.6% |
| Validation | 866 | 5.1% |
| Testing | 730 | 4.3% |
| **Total** | **16,986** | **100%** |

## Annotation Statistics

| Metric | Value |
|---|---:|
| Total Segmented Objects | 73,287 |
| Annotated Images | 13,441 |
| Empty Label Images | 3,545 |
| Average Objects / Image | 4.31 |
| Average Objects / Annotated Image | 5.45 |
| Maximum Objects in One Image | 1,532 |

## Classes (9 total)

`Cracks` · `Bleeding` · `Corrugation` · `Erosion Gully` · `Patching` · `Pothole` · `Ravelling` · `Rutting` · `Shoving`

## Class Distribution

| Rank | Class | Instance Count | Share of Total |
|---:|---|---:|---:|
| 1 | Pothole | 13,817 | 18.9% |
| 2 | Rutting | 12,937 | 17.7% |
| 3 | Bleeding | 11,061 | 15.1% |
| 4 | Corrugation | 10,217 | 13.9% |
| 5 | Patching | 9,530 | 13.0% |
| 6 | Cracks | 9,369 | 12.8% |
| 7 | Shoving | 2,950 | 4.0% |
| 8 | Erosion Gully | 2,874 | 3.9% |
| 9 | Ravelling | 532 | 0.7% |
| | **Total** | **73,287** | **100%** |

> ⚠️ The dataset is **long-tailed** — `Ravelling` (532 instances) and `Erosion Gully` / `Shoving` (~2.9k each) are significantly underrepresented relative to `Pothole` and `Rutting`. This is an important consideration for loss weighting, augmentation, and per-class evaluation.

## Exploratory Data Analysis Performed

- Dataset Collection
- Dataset Verification
- Dataset Integrity Check
- Annotation Quality Analysis
- Class Distribution Analysis
- Objects per Image Analysis
- Polygon Vertex Analysis
- Polygon Area Analysis
- Bounding Box Analysis
- Aspect Ratio Analysis
- Image Resolution Analysis
- Image Format Analysis
- Color Mode Analysis
- File Size Analysis
- Random Annotation Visualization
- Duplicate Detection

## Key Observations

- All images are RGB JPEG, uniformly resized to 640×640.
- Dataset contains 73,287 segmented instances across 9 classes.
- ~21% of images (3,545 / 16,986) contain empty labels (no defect present).
- Manual inspection showed **some empty-label images have missing annotations** — a known data-quality caveat to account for during training/evaluation, not necessarily true negatives.
- Average polygon complexity is ~24 vertices per instance, ranging from 4 to 725 vertices — indicating both simple and highly irregular defect shapes (e.g., cracks vs. fine-grained ravelling).
- The dataset contains both very small and very large defect instances, motivating multi-scale augmentation.

## Preprocessing Decision

**No manual preprocessing was applied.** The dataset was already:

- Auto-oriented
- Resized to 640×640
- Properly exported by Roboflow in YOLO segmentation format

Pixel normalization is handled internally by the Ultralytics YOLO training pipeline.

## Augmentation Strategy

Online augmentation only, applied via the native YOLO11 training pipeline (no offline/pre-generated augmented copies):

- Rotation
- Horizontal Flip
- Translation
- Scaling
- Shearing
- HSV Augmentation (hue, saturation, value jitter)
- Mosaic
- MixUp
- Copy-Paste

---
⬅ Back to [README.md](../README.md)
