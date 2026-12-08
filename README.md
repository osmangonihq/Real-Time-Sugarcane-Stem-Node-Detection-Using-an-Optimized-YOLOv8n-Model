# Real-Time Sugarcane Stem Node Detection (YOLOv8n)

A lightweight computer-vision model for automated sugarcane seed-cutting, developed as a course-based research project at NUIST.

**Stack:** Python · PyTorch · Ultralytics YOLOv8 · OpenCV · K-means anchor tuning · EMA · Grad-CAM

## Problem

Automated seed-cutting needs to locate stem nodes quickly and accurately in field imagery, where motion blur and varying stalk geometry make manual inspection slow and inconsistent.

## Approach

- Built a field-collected dataset of **450 images** covering two commercially important sugarcane varieties, with approximately **1,800 annotated nodes**
- Optimised a compact **YOLOv8n** model with hyperparameter tuning, data augmentation and K-means anchor-box selection
- Used EMA during training and Grad-CAM saliency maps to inspect what the model attends to under motion blur

## Results

| Metric | Value |
| --- | --- |
| Model size | **6.3 MB** |
| mAP | **0.974** |
| Inference time | **19.8 ms / frame** |
| Baseline | Outperformed EdgeYOLO variants |

## Repository contents

| Path | Description |
| --- | --- |
| `Final report, supervised by Professor Zhou Xianchun.pdf` | Full method, experiments and visual results |

Supervised by **Professor Zhou Xianchun**, School of Artificial Intelligence, NUIST.

## Author

**Osman Goni** — B.Eng. Computer Science and Technology, NUIST · [LinkedIn](https://www.linkedin.com/in/osman91/) · [GitHub](https://github.com/osmangonihq)
