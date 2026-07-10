# 🏗️ System Architecture

## Model

**YOLO11x-Seg** (Ultralytics), used via transfer learning from official pretrained weights.

| Property | Value |
|---|---:|
| Layers | 380 |
| Parameters | 62,060,651 |
| Trainable Parameters | 62,060,635 |
| GFLOPs | 297.1 |
| Transfer Learning | Yes — pretrained weights |

## Model Pipeline

```mermaid
flowchart LR
    A[Input Road Image<br/>640x640 RGB] --> B[YOLO11x-Seg Backbone]
    B --> C[Neck<br/>Feature Pyramid]
    C --> D[Detection + Segmentation Head]
    D --> E[Instance Masks<br/>+ Class Labels<br/>+ Confidence Scores]
    E --> F[Pixel-wise Area<br/>Severity Estimation]
    E --> G[Grad-CAM<br/>Explainability]
    F --> H[Severity Classification]
    H --> I[Streamlit Dashboard<br/>planned]
    G --> I
```

## End-to-End Application Flow (Planned Deployment)

```mermaid
sequenceDiagram
    participant User
    participant Streamlit as Streamlit App
    participant Model as YOLO11x-Seg
    participant Post as Post-Processing

    User->>Streamlit: Upload road image
    Streamlit->>Model: Run inference
    Model-->>Streamlit: Instance masks + classes + scores
    Streamlit->>Post: Compute pixel-wise severity
    Streamlit->>Post: Generate Grad-CAM overlay
    Post-->>Streamlit: Severity level + heatmap
    Streamlit-->>User: Annotated image + severity report
```

---
⬅ Back to [README.md](../README.md)
