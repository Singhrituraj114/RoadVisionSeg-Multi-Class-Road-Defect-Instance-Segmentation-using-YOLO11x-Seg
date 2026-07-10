# 📈 Evaluation

## Status

🚧 **Training is currently in progress.** No performance metrics (mAP, Precision, Recall, IoU, F1) are published yet. This page will be updated with real numbers once training completes — no results are fabricated in the interim.

## Planned Methodology

Evaluation will be performed on the held-out **validation split (866 images)** and **test split (730 images)**, using the standard Ultralytics segmentation validation pipeline:

```bash
yolo segment val model=weights/best.pt data=data.yaml imgsz=640 split=test
```

## Metrics to Report

| Metric | Scope | Status |
|---|---|---|
| Box mAP@50 | Overall / per-class | ⏳ TBD |
| Box mAP@50-95 | Overall / per-class | ⏳ TBD |
| Mask mAP@50 | Overall / per-class | ⏳ TBD |
| Mask mAP@50-95 | Overall / per-class | ⏳ TBD |
| Precision | Overall / per-class | ⏳ TBD |
| Recall | Overall / per-class | ⏳ TBD |
| F1-Score | Overall / per-class | ⏳ TBD |
| Confusion Matrix | 9-class | ⏳ TBD |

## Additional Analyses Planned

- Per-class performance breakdown, with particular attention to the underrepresented classes (`Ravelling`, `Erosion Gully`, `Shoving`) identified in the [dataset class distribution](dataset.md#class-distribution).
- Qualitative error analysis on empty-label images with suspected missing annotations (see [dataset observations](dataset.md#key-observations)).
- Inference speed / latency benchmarks (FPS, ms/image) on the target deployment hardware.

Results will be published in [results/](../results/) and linked from the root [README.md](../README.md#-results--evaluation).

---
⬅ Back to [README.md](../README.md)
