# 🏋️ Training

## Configuration

| Parameter | Value |
|---|---|
| Epochs | 100 |
| Image Size | 640 |
| Optimizer | AdamW |
| Learning Rate | 0.001 |
| Weight Decay | 0.0005 |
| Scheduler | Cosine LR |
| Mixed Precision | Enabled |
| Early Stopping (patience) | 25 epochs |
| Checkpoint Saving | Every epoch |
| Random Seed | 42 |
| Deterministic Training | Enabled |

## Compute

Trained on **Kaggle** using **dual NVIDIA Tesla T4 GPUs**.

## Example Command

Using the Ultralytics CLI (`yolo11x-seg.pt` pretrained checkpoint as the starting point):

```bash
yolo segment train \
    model=yolo11x-seg.pt \
    data=data.yaml \
    epochs=100 \
    imgsz=640 \
    optimizer=AdamW \
    lr0=0.001 \
    weight_decay=0.0005 \
    cos_lr=True \
    amp=True \
    patience=25 \
    save_period=1 \
    seed=42 \
    deterministic=True \
    device=0,1
```

Or via the Python API:

```python
from ultralytics import YOLO

model = YOLO("yolo11x-seg.pt")

model.train(
    data="data.yaml",
    epochs=100,
    imgsz=640,
    optimizer="AdamW",
    lr0=0.001,
    weight_decay=0.0005,
    cos_lr=True,
    amp=True,
    patience=25,
    save_period=1,
    seed=42,
    deterministic=True,
    device=[0, 1],
)
```

> `data.yaml` should point to the Roboflow-exported YOLO segmentation dataset (train/val/test splits and the 9 class names).

## Augmentation

All augmentation is applied **online** by the YOLO11 training pipeline (no offline augmented copies are generated/stored):

Rotation · Horizontal Flip · Translation · Scaling · Shearing · HSV Augmentation · Mosaic · MixUp · Copy-Paste

---
⬅ Back to [README.md](../README.md)
