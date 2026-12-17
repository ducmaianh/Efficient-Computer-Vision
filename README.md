# Efficient Computer Vision

A collection of PyTorch implementations and experiments exploring advanced computer vision architectures, model optimization, and efficient deep learning techniques.

## Overview

This repository focuses on the theoretical foundations, practical implementations, and experimental evaluation of computer vision models.

The primary objective is to understand how deep learning architectures can be designed, trained, and optimized to achieve a balance between predictive performance and computational efficiency.

## Objectives

- Understand and implement computer vision architectures from scratch.
- Explore image segmentation and object detection techniques.
- Investigate transfer learning and domain adaptation strategies.
- Apply model compression techniques to improve computational efficiency.
- Evaluate model performance, memory consumption, and inference latency.
- Explore data augmentation techniques to improve model generalization.

## Repository Structure

Empty topic folders contain a `.gitkeep` placeholder so GitHub tracks them.

### Module 01 — Image Segmentation & Transfer Learning

| Topic | Description |
|-------|-------------|
| [U-Net](./segmentation_and_transfer_learning/unet/) | Encoder-decoder architecture for semantic segmentation |
| [Transfer Learning](./segmentation_and_transfer_learning/transfer_learning/) | Feature extraction and fine-tuning pretrained models |
| [Model Compression and Evaluation](./segmentation_and_transfer_learning/model_compression_and_evaluation/) | Model efficiency and performance evaluation |
| [Domain Conversion](./segmentation_and_transfer_learning/domain_conversion/) | Domain conversion techniques for image segmentation |
| [Knowledge Distillation](./segmentation_and_transfer_learning/knowledge_distillation/) | Fundamentals of teacher-student learning |
| [Exercises](./segmentation_and_transfer_learning/experiments/) | Practical implementations and experiments |

### Module 02 — Object Detection & Model Quantization

| Topic | Description |
|-------|-------------|
| [Introduction to Object Detection](./object_detection_and_quantization/detection_fundamentals/) | Bounding boxes, IoU, NMS, and evaluation metrics |
| [Object Detection](./object_detection_and_quantization/detection_architectures/) | Detection architectures and training pipelines |
| [Model Quantization](./object_detection_and_quantization/model_quantization/) | Reduced-precision representations for efficient inference |
| [Knowledge Distillation](./object_detection_and_quantization/advanced_knowledge_distillation/) | Advanced distillation techniques and experiments |
| [Exercises](./object_detection_and_quantization/experiments/) | Practical implementations and experiments |

### Module 03 — YOLO & Model Optimization

| Topic | Description |
|-------|-------------|
| [YOLOv1](./yolo_and_model_optimization/yolov1/) | Single-stage object detection architecture |
| [Object Detection](./yolo_and_model_optimization/advanced_object_detection/) | Advanced object detection techniques |
| [Model Pruning](./yolo_and_model_optimization/model_pruning/) | Structured and unstructured pruning |
| [Data Augmentation](./yolo_and_model_optimization/data_augmentation/) | Data transformation and regularization techniques |
| [Exercises](./yolo_and_model_optimization/experiments/) | Practical implementations and experiments |

## Technologies

- **Language:** Python
- **Deep Learning:** PyTorch, Torchvision
- **Computer Vision:** OpenCV, Pillow
- **Numerical Computing:** NumPy, Pandas
- **Visualization:** Matplotlib, Seaborn
- **Evaluation:** TorchMetrics, Scikit-learn
- **Development:** Jupyter Notebook

## Evaluation Metrics

### Computer Vision

- Accuracy
- Precision and Recall
- Intersection over Union (IoU)
- Dice Coefficient
- Mean Average Precision (mAP)

### Computational Efficiency

- Parameter Count
- Floating Point Operations (FLOPs)
- Model Size
- Memory Consumption
- Inference Latency
- Throughput

## Getting Started

### Clone the repository

    git clone https://github.com/<username>/Efficient-Computer-Vision.git
    cd Efficient-Computer-Vision

### Create a virtual environment

    conda create -n efficient-cv python=3.11 -y
    conda activate efficient-cv

### Install dependencies

    pip install -r requirements.txt

### Launch Jupyter Notebook

    jupyter notebook

## References

- [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597)
- [You Only Look Once: Unified, Real-Time Object Detection](https://arxiv.org/abs/1506.02640)
- [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531)
- [Deep Compression: Compressing Deep Neural Networks with Pruning, Trained Quantization and Huffman Coding](https://arxiv.org/abs/1510.00149)
- [Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference](https://arxiv.org/abs/1712.05877)
- [Learning both Weights and Connections for Efficient Neural Networks](https://arxiv.org/abs/1506.02626)

## Project Status

This repository is under active development. Implementations, experiments, and benchmarks are being added progressively.

## Author

**Duc Mai Anh**

Posts and Telecommunications Institute of Technology (PTIT)