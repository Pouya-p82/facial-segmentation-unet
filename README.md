# Facial Semantic Segmentation with U-Net

**Python · PyTorch · Computer Vision · OpenCV**

A U-Net-based segmentation pipeline for predicting semantic regions of facial images. The project includes dataset preprocessing, neural-network training, evaluation utilities, and a webcam inference experiment.

## Highlights
- U-Net implementation for multi-class pixel-level segmentation.
- Dataset loading and image/label preprocessing.
- Training and validation loops with metrics tracking.
- Visualization utilities and an OpenCV webcam demonstration script.

## Code layout
| Directory | Contents |
| --- | --- |
| `models/` | U-Net architecture |
| `data/` | Dataset and loader code |
| `scripts/train.py` | Training loop |
| `scripts/main.py` | Training entry point |
| `scripts/webcam_demo.py` | Webcam inference experiment |
| `config/` | Training configuration helpers |
| `utils/` | Metrics and visualization tools |
| `logs/` | Recorded training logs |

## Getting started
The dataset loader expects `images/` and `annotations/`, each with `train/`, `val/`, and `test/` subdirectories. Prepare the matching images and segmentation masks in that layout.

From the repository root:

```bash
python -m pip install -r requirements.txt
python -m scripts.main --data-root /path/to/dataset
```

To inspect sample images and masks:

```bash
python -m utils.visualization --data-root /path/to/dataset
```

The dataset and trained model weights are not bundled. Dependency versions are not locked; these commands document the entry points, rather than a verified end-to-end training run.

The webcam experiment in `scripts/webcam_demo.py` takes a trained model checkpoint through the `--weights` argument.

**Project context:** University bio-computing and computer-vision coursework.
