<div align="center">

# 🛣️ RoadVisionSeg

### Multi-Class Road Defect Instance Segmentation using YOLO11x-Seg

*Detect. Segment. Classify. Estimate Severity. Explain.*

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Ultralytics](https://img.shields.io/badge/Ultralytics-YOLO11x--Seg-00FFFF?logo=ultralytics&logoColor=black)](https://github.com/ultralytics/ultralytics)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Streamlit](https://img.shields.io/badge/Deployment-Streamlit%20(planned)-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Platform](https://img.shields.io/badge/Trained%20on-Kaggle%20(2×T4)-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Training%20In%20Progress-orange)]()

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Pipeline](#-pipeline)
- [Dataset](#-dataset)
- [Repository Structure](#-repository-structure)
- [Installation](#-installation)
- [Usage](#-usage)
  - [Training](#training)
  - [Validation](#validation)
  - [Inference](#inference)
- [Training Configuration](#-training-configuration)
- [Results & Evaluation](#-results--evaluation)
- [Severity Estimation](#-severity-estimation)
- [Explainable AI (Grad-CAM)](#-explainable-ai-grad-cam)
- [Streamlit Deployment](#-streamlit-deployment-planned)
- [Future Work](#-future-work)
- [Contributing](#-contributing)
- [Citation](#-citation)
- [License](#-license)
- [Acknowledgements](#-acknowledgements)

---

## 🎯 Overview

**RoadVisionSeg** is a deep-learning system for automated road infrastructure inspection. Given a road image, it:

1. 🔎 **Detects** road defects
2. ✂️ **Segments** each defect at the pixel level (instance segmentation)
3. 🏷️ **Classifies** each defect into one of **9 classes**
4. 📏 **Estimates severity** from the pixel-wise segmented area
5. 🔬 **Explains predictions** using Grad-CAM visualizations
6. 🌐 Will support **real-time inspection via a Streamlit web app** (planned)

The model is built on **Ultralytics YOLO11x-Seg**, fine-tuned via transfer learning on a 9-class road defect instance segmentation dataset sourced from **Roboflow Universe**, trained on **Kaggle** using dual **NVIDIA Tesla T4** GPUs.

> 🚧 **Project Status:** Dataset EDA is complete; model training is currently in progress. Performance metrics (mAP, Precision, Recall, etc.) are intentionally **not published yet** and will be added once training/evaluation is finalized. See [Results & Evaluation](#-results--evaluation).

## ✨ Key Features

- 🧠 **YOLO11x-Seg** backbone with transfer learning from pretrained weights
- 🎯 **9-class** multi-class instance segmentation for road defects
- 📊 Extensive **exploratory data analysis** (16 distinct analyses — see [docs/dataset.md](docs/dataset.md))
- 🌈 **Online augmentation** pipeline (Mosaic, MixUp, Copy-Paste, HSV, geometric transforms)
- 📐 **Pixel-wise severity estimation** from segmented defect area
- 🔬 **Grad-CAM explainability** for model interpretability
- 🖥️ **Streamlit deployment** for real-time interactive inspection *(planned)*
- 🧪 Deterministic, reproducible training (fixed seed, cosine LR, AMP)

## 🏗️ Architecture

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

### Model Summary

| Property | Value |
|---|---:|
| Model | YOLO11x-Seg |
| Layers | 380 |
| Parameters | 62,060,651 |
| Trainable Parameters | 62,060,635 |
| GFLOPs | 297.1 |
| Transfer Learning | ✅ Pretrained weights |

📄 Full architecture notes and sequence diagrams: [docs/architecture.md](docs/architecture.md)

## 🔄 Pipeline

```mermaid
flowchart TD
    A[1. Dataset Collection] --> B[2. Dataset Verification]
    B --> C[3. Exploratory Data Analysis]
    C --> D[4. Data Preprocessing]
    D --> E[5. Data Augmentation]
    E --> F[6. Model Selection]
    F --> G[7. Transfer Learning]
    G --> H[8. Model Training]
    H --> I[9. Validation]
    I --> J[10. Model Evaluation]
    J --> K[11. Instance Segmentation]
    K --> L[12. Pixel-wise Severity Estimation]
    L --> M[13. Severity Classification]
    M --> N[14. Explainable AI - Grad-CAM]
    N --> O[15. Streamlit Deployment]
```

## 📂 Dataset

<details>
<summary><strong>Click to expand full dataset details</strong></summary>

**Source:** [Roboflow Universe](https://universe.roboflow.com/) · **Task:** Instance Segmentation · **Format:** YOLO Segmentation · **Image Size:** 640×640 · **Format:** JPEG (RGB)

### Split Statistics

| Split | Images |
|---|---:|
| Training | 15,390 |
| Validation | 866 |
| Testing | 730 |
| **Total** | **16,986** |

### Annotation Statistics

| Metric | Value |
|---|---:|
| Total Segmented Objects | 73,287 |
| Annotated Images | 13,441 |
| Empty Label Images | 3,545 |
| Average Objects / Image | 4.31 |
| Average Objects / Annotated Image | 5.45 |
| Maximum Objects in One Image | 1,532 |

### Class Distribution (9 Classes)

| Class | Instance Count |
|---|---:|
| Pothole | 13,817 |
| Rutting | 12,937 |
| Bleeding | 11,061 |
| Corrugation | 10,217 |
| Patching | 9,530 |
| Cracks | 9,369 |
| Shoving | 2,950 |
| Erosion Gully | 2,874 |
| Ravelling | 532 |

> ⚠️ The dataset is long-tailed — `Ravelling`, `Erosion Gully`, and `Shoving` are notably underrepresented compared to `Pothole` and `Rutting`.

### EDA Performed

Dataset Collection · Verification · Integrity Check · Annotation Quality Analysis · Class Distribution Analysis · Objects-per-Image Analysis · Polygon Vertex Analysis · Polygon Area Analysis · Bounding Box Analysis · Aspect Ratio Analysis · Image Resolution Analysis · Image Format Analysis · Color Mode Analysis · File Size Analysis · Random Annotation Visualization · Duplicate Detection

### Key Observations

- All images are RGB JPEG, uniformly resized to 640×640.
- ~21% of images have empty labels; manual inspection found **some empty-label images have missing annotations** (a known data-quality caveat).
- Average polygon complexity is ~24 vertices, ranging from 4 to 725 vertices.
- Dataset contains both very small and very large defect instances.

### Preprocessing & Augmentation

**No manual preprocessing applied** — the dataset was already auto-oriented, resized to 640×640, and properly exported by Roboflow. Normalization is handled internally by YOLO.

**Augmentation (online, YOLO11-native only):** Rotation · Horizontal Flip · Translation · Scaling · Shearing · HSV Augmentation · Mosaic · MixUp · Copy-Paste

📄 Full write-up: [docs/dataset.md](docs/dataset.md)

</details>

## 📁 Repository Structure

```text
RoadVisionSeg/
├── README.md                 # You are here
├── LICENSE                   # MIT License
├── .gitignore
├── requirements.txt          # Python dependencies
├── CONTRIBUTING.md           # Contribution guidelines
│
├── docs/                     # Deep-dive documentation
│   ├── architecture.md
│   ├── dataset.md
│   ├── installation.md
│   ├── training.md
│   ├── evaluation.md
│   ├── inference.md
│   ├── severity-estimation.md
│   ├── explainability.md
│   └── roadmap.md
│
├── images/                   # Diagrams, banners, sample visualizations
├── assets/                   # Logos, icons, Streamlit UI assets
├── results/                  # Metrics, plots, confusion matrices (post-training)
├── weights/                  # Trained model checkpoints (.pt) — gitignored
├── notebooks/                # Kaggle EDA / training / evaluation notebooks
└── src/                      # Reusable Python source (train/val/infer/severity/gradcam/app)
```

## ⚙️ Installation

```bash
git clone https://github.com/Singhrituraj114/RoadVisionSeg-Multi-Class-Road-Defect-Instance-Segmentation-using-YOLO11x-Seg.git
cd RoadVisionSeg-Multi-Class-Road-Defect-Instance-Segmentation-using-YOLO11x-Seg

python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

pip install --upgrade pip
pip install -r requirements.txt
```

📄 Full guide (incl. GPU/CUDA verification): [docs/installation.md](docs/installation.md)

## 🚀 Usage

<details>
<summary><strong>🏋️ Training</strong></summary>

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
    deterministic=True
```

Full config and Python API example: [docs/training.md](docs/training.md)

</details>

<details>
<summary><strong>✅ Validation</strong></summary>

```bash
yolo segment val model=weights/best.pt data=data.yaml imgsz=640 split=val
```

Methodology and planned metric set: [docs/evaluation.md](docs/evaluation.md)

</details>

<details>
<summary><strong>🔍 Inference</strong></summary>

```bash
yolo segment predict model=weights/best.pt source=path/to/image.jpg imgsz=640 conf=0.25 save=True
```

Python API, supported sources, and downstream post-processing: [docs/inference.md](docs/inference.md)

</details>

## 🏋️ Training Configuration

| Parameter | Value |
|---|---|
| Epochs | 100 |
| Image Size | 640 |
| Optimizer | AdamW |
| Learning Rate | 0.001 |
| Weight Decay | 0.0005 |
| Scheduler | Cosine LR |
| Mixed Precision | ✅ Enabled |
| Early Stopping | 25 epochs |
| Checkpoint Saving | Every epoch |
| Random Seed | 42 |
| Deterministic Training | ✅ Enabled |
| Hardware | Kaggle · Dual NVIDIA Tesla T4 |

## 📊 Results & Evaluation

> 🚧 **Training in progress.** No mAP / Precision / Recall / IoU / F1 numbers are published yet — this section will be updated once training and evaluation complete. See methodology in [docs/evaluation.md](docs/evaluation.md).

| Metric | Overall | Status |
|---|---:|---|
| Box mAP@50 | — | ⏳ TBD |
| Box mAP@50-95 | — | ⏳ TBD |
| Mask mAP@50 | — | ⏳ TBD |
| Mask mAP@50-95 | — | ⏳ TBD |
| Precision | — | ⏳ TBD |
| Recall | — | ⏳ TBD |
| F1-Score | — | ⏳ TBD |

Results (metrics, curves, confusion matrix, qualitative predictions) will be published under [results/](results/) as they become available.

## 📏 Severity Estimation

Each segmented defect's **pixel-wise mask area** is used to estimate its severity, normalized against image resolution and mapped to defect-class-specific severity tiers (e.g., Low / Medium / High). Thresholds are not yet calibrated — see full methodology in [docs/severity-estimation.md](docs/severity-estimation.md).

## 🔬 Explainable AI (Grad-CAM)

**Grad-CAM** will be used to visualize which image regions most influence each defect prediction, aiding trust, validation, and debugging of class confusions (e.g., `Rutting` vs. `Corrugation`). See [docs/explainability.md](docs/explainability.md).

## 🌐 Streamlit Deployment (Planned)

A Streamlit app is planned to let users upload road images and receive instant instance segmentation, severity, and Grad-CAM reports. See [docs/roadmap.md](docs/roadmap.md).

## 🔮 Future Work

- [ ] Publish training/evaluation metrics upon completion
- [ ] Calibrate per-class severity thresholds
- [ ] Implement Grad-CAM explainability module
- [ ] Modularize notebook code into `src/`
- [ ] Build and deploy the Streamlit application
- [ ] Address class imbalance (`Ravelling`, `Erosion Gully`, `Shoving`)
- [ ] ONNX / TensorRT export for real-time inference
- [ ] Publish trained weights (GitHub Releases / Hugging Face Hub)

Full roadmap: [docs/roadmap.md](docs/roadmap.md)

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to propose changes, report issues, and areas currently looking for help.

## 📖 Citation

If you use this project or its dataset pipeline in your research, please cite:

```bibtex
@misc{roadvisionseg2026,
  author       = {Singhrituraj114},
  title        = {RoadVisionSeg: Multi-Class Road Defect Instance Segmentation using YOLO11x-Seg},
  year         = {2026},
  howpublished = {\url{https://github.com/Singhrituraj114/RoadVisionSeg-Multi-Class-Road-Defect-Instance-Segmentation-using-YOLO11x-Seg}}
}
```

Please also cite the underlying framework and dataset:

- **Ultralytics YOLO11** — [github.com/ultralytics/ultralytics](https://github.com/ultralytics/ultralytics)
- **Road Defects Segmentation Dataset** — [Roboflow Universe](https://universe.roboflow.com/)

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 🙏 Acknowledgements

- [Ultralytics](https://github.com/ultralytics/ultralytics) for the YOLO11 model family
- [Roboflow Universe](https://universe.roboflow.com/) for the Road Defects Segmentation dataset
- [Kaggle](https://www.kaggle.com/) for providing dual NVIDIA Tesla T4 GPU compute

---

<div align="center">

Made with 🛣️ by [Singhrituraj114](https://github.com/Singhrituraj114)

</div>
