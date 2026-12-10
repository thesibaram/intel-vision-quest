# Intel Vision Quest

![Accuracy Improvement](https://img.shields.io/badge/accuracy-81%25%20%E2%86%92%2090%25-success)

A computer vision project that classifies natural scenes using a custom CNN and MobileNetV2 transfer learning. The final MobileNetV2 model achieves **90% test accuracy**, while Grad-CAM adds visual interpretability by highlighting the image regions that influence predictions.

## Model Pipeline

```text
Intel Scene Dataset
        │
        ▼
Preprocessing + Data Augmentation
        │
        ├─── Custom CNN  ───────── 81% accuracy
        │
        └─── MobileNetV2 Transfer Learning
                     │
                     ▼
              Fine-tuned Classifier
                     │
                     ▼
        90% Test Accuracy + Grad-CAM
```

## What the Notebook Contains

The [`Intel_Vision_Quest_Clean.ipynb`](Intel_Vision_Quest_Clean.ipynb) notebook is an end-to-end image classification experiment:

- Loads and explores the Intel scene dataset.
- Visualizes representative images from six scene categories.
- Preprocesses images and applies data augmentation.
- Builds and trains a baseline CNN, achieving **81% accuracy**.
- Applies MobileNetV2 transfer learning and fine-tuning.
- Evaluates model performance with accuracy, loss, and confusion-matrix plots.
- Uses Grad-CAM to visualize learned spatial features.
- Compares baseline and transfer-learning approaches.

### Performance Summary

| Approach | Test Accuracy |
|---|---:|
| Custom CNN | ~81% |
| MobileNetV2 transfer learning | ~90% |

## Notebook

Open [`Intel_Vision_Quest_Clean.ipynb`](Intel_Vision_Quest_Clean.ipynb) directly on GitHub or in Jupyter/Google Colab.

## Setup

```bash
pip install -r requirements.txt
jupyter notebook Intel_Vision_Quest_Clean.ipynb
```

## Stack

Python · TensorFlow/Keras · MobileNetV2 · NumPy · Pandas · Matplotlib · Seaborn
