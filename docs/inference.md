# 🔍 Inference

## CLI

```bash
yolo segment predict \
    model=weights/best.pt \
    source=path/to/image_or_folder \
    imgsz=640 \
    conf=0.25 \
    save=True
```

## Python API

```python
from ultralytics import YOLO

model = YOLO("weights/best.pt")

results = model.predict(
    source="path/to/image.jpg",
    imgsz=640,
    conf=0.25,
    save=True,
)

for r in results:
    print(r.masks)    # segmentation masks
    print(r.boxes)    # bounding boxes + class + confidence
```

## Supported Sources

- Single image
- Folder of images
- Video file
- Webcam / RTSP stream (`source=0`)

## Downstream Post-Processing

Each prediction's instance masks feed into:

1. **[Severity Estimation](severity-estimation.md)** — pixel-wise segmented area per defect
2. **[Grad-CAM Explainability](explainability.md)** — visual explanation of model attention
3. **Streamlit Dashboard** (planned) — interactive upload → prediction → report UI

---
⬅ Back to [README.md](../README.md)
