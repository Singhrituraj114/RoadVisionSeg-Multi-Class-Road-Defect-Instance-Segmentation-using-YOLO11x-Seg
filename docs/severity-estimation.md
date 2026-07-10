# 🚦 Pixel-wise Severity Estimation

## Concept

Beyond detecting and classifying a road defect, **RoadVisionSeg** estimates its **severity** using the pixel area of its predicted instance segmentation mask, relative to the total image area (or a calibrated real-world scale, if camera/geometry calibration is available).

## Planned Methodology

1. Run instance segmentation inference to obtain a binary mask per detected defect instance.
2. Compute the **pixel-wise segmented area** of each mask (count of positive pixels).
3. Normalize the area against the image resolution (and optionally a ground-sample-distance calibration factor for real-world units).
4. Map the normalized area to a **severity tier** (e.g., Low / Medium / High) using defect-class-specific thresholds — since, for example, a 500 px² pothole is far more severe than a 500 px² surface crack.
5. Aggregate per-instance severities into an overall **road segment severity score** for reporting.

> ⚠️ Severity thresholds are **not yet calibrated** — this will be defined empirically after model training and validation, potentially in consultation with road-engineering severity standards (e.g., PCI — Pavement Condition Index — style rubrics). No thresholds or example outputs are published until validated.

## Output (Planned)

- Per-instance: class, mask area (px²), severity tier
- Per-image: aggregated severity summary
- Visualization: severity-coded overlay (e.g., color-coded by tier)

---
⬅ Back to [README.md](../README.md)
