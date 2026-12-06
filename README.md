# Gas Leak Detection – Industrial Computer Vision with YOLO11

## Overview

This project focuses on developing a computer vision system for detecting gas leaks in industrial environments using thermal and Optical Gas Imaging (OGI) imagery.

Gas leaks represent a major safety and environmental concern in industrial facilities, particularly in the oil and gas sector. Traditional inspection methods often require manual intervention and specialized equipment. Computer vision provides an opportunity to automate part of this inspection process by identifying visual patterns associated with gas emissions.

The objective of this project is to develop an object detection model capable of identifying gas leak regions in images, with potential applications in automated industrial inspection and drone-assisted monitoring.

## Objectives

- Develop an object detection model specialized in gas leak identification.
- Fine-tune a pretrained YOLO11 model on an industrial gas leak dataset.
- Evaluate detection performance using standard object detection metrics.
- Export the trained model to ONNX for deployment-oriented inference.
- Explore its integration into real-time inspection workflows.

## Dataset and Preparation

The project uses an annotated dataset containing thermal/OGI images of gas leaks.

Dataset distribution:
- Training images: 2,396
- Validation images: 685
- Number of classes: 1 (`Gas Leak`)

The dataset was prepared in YOLO annotation format, with bounding boxes identifying gas leak regions.

## Model Architecture and Training

The project uses **YOLO11s**, a pretrained object detection architecture fine-tuned for the gas leak detection task.

Training configuration:
- Model: YOLO11s
- Image size: 800 × 800
- Batch size: 16
- Epochs: 40
- Optimizer: AdamW
- Initial learning rate: 0.002
- Training environment: Google Colab with NVIDIA Tesla T4 GPU

Transfer learning was used to adapt pretrained visual features to the target industrial detection problem.

## Evaluation

Model performance was monitored using:
- Precision
- Recall
- mAP@50
- mAP@50-95

During validation, the model reached approximately:
- mAP@50: 98.2%
- mAP@50-95: 74.3%

These values correspond to observed validation results during training. They should be interpreted in the context of the dataset and do not guarantee equivalent performance in real industrial environments.

## Deployment and Inference

The trained model was exported to **ONNX**, providing a deployment-oriented model format independent of the original training environment.

The project is designed to support future integration into:
- Automated industrial inspection pipelines.
- Thermal image analysis applications.
- Drone-assisted infrastructure monitoring.
- Real-time visual detection systems.

## Technologies

- Python
- PyTorch
- Ultralytics YOLO11
- Google Colab
- NVIDIA CUDA
- ONNX
- Docker (deployment-oriented workflow)

## Project Structure

```text
Gas_Leak_Detection/
├── dataset/
│   ├── images/
│   └── labels/
├── runs/
│   └── detect/
├── models/
│   └── best.onnx
├── notebooks/
├── requirements.txt
└── README.md
```

*The structure above illustrates the main logical components and may differ from the actual repository layout.*

Future Improvements

- Evaluate the model on independent real-world industrial footage.
- Improve robustness under different thermal conditions.
- Integrate object tracking for persistent detection across video frames.
- Develop an inference API using FastAPI.
- Deploy the model on edge computing hardware.
- Integrate detection results into an industrial monitoring dashboard.



Machine Learning & Deep Learning | Computer Vision | MLOps

[GitHub Profile](https://github.com/LYNNHO1902)
