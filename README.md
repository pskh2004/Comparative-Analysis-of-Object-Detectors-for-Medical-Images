# Brain Tumor Detection in MRI Images using YOLOv8 and Faster R-CNN

## Overview

This project presents a comparative study of two state-of-the-art object detection models—**YOLOv8** and **Faster R-CNN**—for detecting and localizing brain tumors in MRI images.

The project was developed as a deep learning research project and includes the complete machine learning workflow:

- Dataset preparation and validation
- Exploratory Data Analysis (EDA)
- YOLOv8 training
- Faster R-CNN training
- Model evaluation using official metrics
- Quantitative and qualitative comparison
- Robustness analysis under image degradations
- Automatic generation of comparison tables and visualizations

---

## Objectives

The primary objectives of this project are to:

- Detect and localize brain tumors in MRI scans.
- Compare one-stage and two-stage object detection architectures.
- Evaluate detection accuracy and localization quality.
- Analyze computational efficiency.
- Study model robustness under different image corruptions.

---

## Models

### YOLOv8

- One-stage object detector
- Ultralytics implementation
- Fast inference
- Optimized for real-time applications

### Faster R-CNN

- Two-stage object detector
- ResNet-50 FPN backbone
- Higher localization accuracy
- Suitable for high-precision medical applications

---

## Dataset

This project uses the **MRI Brain Tumor with Bounding Boxes** dataset.

Dataset structure:

```
Train/
    Glioma/
        images/
        labels/

    Meningioma/
        images/
        labels/

    No Tumor/
        images/
        labels/

    Pituitary/
        images/
        labels/

Val/
    ...
```

Each image contains a YOLO-format annotation file with tumor bounding box coordinates.

Dataset source:

https://www.kaggle.com/datasets/ahmedsorour1/mri-for-brain-tumor-with-bounding-boxes

---

## Technologies

- Python
- PyTorch
- Ultralytics YOLOv8
- TorchVision
- TorchMetrics
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## Project Structure

```
Brain-Tumor-Detection/
│
├── BrainTumorDetection.ipynb
├── README.md
├── requirements.txt
│
├── results/
│   ├── model_comparison.csv
│   ├── results.json
│   └── prediction_examples/
│
├── checkpoints/
│   ├── best_frcnn.pt
│   └── yolov8_best.pt
│
└── figures/
```

---

## Evaluation Metrics

The project evaluates both models using:

- Precision
- Recall
- F1-score
- mAP@0.50
- mAP@0.50:0.95
- IoU
- Dice Coefficient
- Inference Time
- FPS
- Number of Parameters
- Model Size

---

## Additional Experiments

The notebook also includes:

- Confusion Matrix
- Per-class performance analysis
- Best prediction visualization
- Failure case analysis
- Robustness testing using:
  - Gaussian Noise
  - Gaussian Blur
  - Brightness Adjustment
  - JPEG Compression

---

## Running the Project

### Recommended Platform

The notebook is designed to run on **Kaggle Notebooks** with GPU acceleration.

### Steps

1. Create a new Kaggle Notebook.
2. Enable GPU acceleration.
3. Attach the MRI Brain Tumor dataset.
4. Upload the notebook.
5. Run all cells from top to bottom.

No code modifications are required if the dataset structure remains unchanged.

---

## Results

The project automatically generates:

- Comparison tables
- Performance metrics
- Detection visualizations
- Robustness analysis
- Prediction examples
- JSON and CSV result files

---

## Future Work

Potential improvements include:

- YOLOv11 comparison
- RetinaNet implementation
- EfficientDet evaluation
- Ensemble learning
- Medical image augmentation
- Explainable AI (Grad-CAM)
- Cross-validation
- Hyperparameter optimization

---

## Acknowledgments

Dataset:

Ahmed Sorour's MRI Brain Tumor with Bounding Boxes Dataset

Ultralytics YOLOv8

PyTorch

TorchVision

TorchMetrics

---

## License

This project is intended for educational and research purposes.
