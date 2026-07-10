# ⚙️ Installation

## Prerequisites

- Python 3.9+
- CUDA-capable GPU (recommended — model was trained on dual NVIDIA Tesla T4 GPUs on Kaggle)
- Git

## Steps

```bash
# 1. Clone the repository
git clone https://github.com/Singhrituraj114/RoadVisionSeg-Multi-Class-Road-Defect-Instance-Segmentation-using-YOLO11x-Seg.git
cd RoadVisionSeg-Multi-Class-Road-Defect-Instance-Segmentation-using-YOLO11x-Seg

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate      # Linux/macOS
venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

## GPU Setup

Verify CUDA is available to PyTorch before training/inference:

```python
import torch
print(torch.cuda.is_available(), torch.cuda.get_device_name(0))
```

If `torch.cuda.is_available()` returns `False`, reinstall PyTorch with the correct CUDA build for your system from the [official PyTorch install matrix](https://pytorch.org/get-started/locally/).

---
⬅ Back to [README.md](../README.md)
