# 🔬 Explainable AI — Grad-CAM

## Motivation

Instance segmentation models are often treated as black boxes. For a road-infrastructure decision-support tool, it's important to visualize **where** the model is looking when it classifies a defect — both for trust/validation and for debugging misclassifications (e.g., confusing `Rutting` with `Corrugation`).

## Planned Approach

- Apply **Grad-CAM** (Gradient-weighted Class Activation Mapping) over the YOLO11x-Seg backbone/neck feature maps for each predicted class.
- Generate a heatmap overlay highlighting the image regions most influential to a given defect prediction.
- Present the Grad-CAM overlay alongside the segmentation mask in the Streamlit dashboard for interpretability.

## Candidate Tooling

- [`jacobgil/pytorch-grad-cam`](https://github.com/jacobgil/pytorch-grad-cam) — general-purpose Grad-CAM/Grad-CAM++/Eigen-CAM implementations compatible with PyTorch backbones such as YOLO11x-Seg's.

## Status

⏳ Not yet implemented — planned for after training and initial evaluation are complete (see [pipeline stage 14](../README.md#-pipeline)).

---
⬅ Back to [README.md](../README.md)
