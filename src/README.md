# 🧩 src/

Future home of reusable Python source code that currently lives in Kaggle notebooks — to be modularized as the project matures.

| Suggested contents | Description |
|---|---|
| `train.py` | Training entrypoint wrapping the Ultralytics API |
| `val.py` | Validation/evaluation script |
| `infer.py` | Inference script (image/video/webcam) |
| `severity.py` | Pixel-wise segmented-area severity estimation |
| `gradcam.py` | Grad-CAM explainability utilities |
| `app.py` | Streamlit deployment entrypoint (planned) |
| `utils/` | Shared helpers (I/O, visualization, config) |

> This folder is currently empty. See [docs/roadmap.md](../docs/roadmap.md) for the modularization plan.
