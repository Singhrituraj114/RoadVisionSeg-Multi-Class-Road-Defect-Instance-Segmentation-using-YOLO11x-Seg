# 🗺️ Roadmap

## Streamlit Deployment (Planned)

A lightweight **Streamlit** web application is planned as the user-facing interface:

- Upload a road image (or a batch of images / video frame)
- Run YOLO11x-Seg inference
- Display instance segmentation overlays with per-class labels and confidence
- Show pixel-wise severity estimation per defect (see [severity-estimation.md](severity-estimation.md))
- Show Grad-CAM explainability overlay (see [explainability.md](explainability.md))
- Export an inspection report (image + defect table + severity summary)

## Future Work

- [ ] Complete YOLO11x-Seg training (100 epochs, early stopping enabled) and publish evaluation metrics
- [ ] Calibrate severity-tier thresholds per defect class
- [ ] Implement Grad-CAM explainability module
- [ ] Modularize Kaggle notebook code into `src/` as reusable scripts
- [ ] Build and deploy the Streamlit application
- [ ] Address class imbalance (`Ravelling`, `Erosion Gully`, `Shoving`) via targeted augmentation or class-weighted loss
- [ ] Investigate empty-label images flagged with missing annotations during manual inspection
- [ ] Add ONNX / TensorRT export for real-time edge/production inference
- [ ] Add automated CI (linting, notebook execution smoke tests)
- [ ] Publish model weights (GitHub Releases / Hugging Face Hub)

---
⬅ Back to [README.md](../README.md)
