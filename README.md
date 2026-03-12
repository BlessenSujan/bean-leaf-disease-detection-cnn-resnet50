# Bean Leaf Disease Detection Using Deep Learning

## Overview
This project applies deep learning techniques to detect diseases in bean plant leaves using image classification. The model classifies leaf images into three categories: angular leaf spot, bean rust, and healthy leaves.

Two models were implemented and compared:
- A custom Convolutional Neural Network (CNN)
- A transfer learning model using ResNet50

The goal of this project is to evaluate the effectiveness of deep learning methods for automated plant disease detection.

## Dataset
The dataset contains **990 images** belonging to three classes:

- Angular Leaf Spot
- Bean Rust
- Healthy

Images were loaded using TensorFlow’s `image_dataset_from_directory()` function and resized to **256 × 256 pixels**.

## Data Preprocessing
The following preprocessing steps were applied:

- Image resizing
- Pixel value normalization
- Dataset shuffling
- Dataset splitting into:
  - Training set (80%)
  - Validation set (10%)
  - Test set (10%)
- Data augmentation:
  - Random horizontal and vertical flipping
  - Random rotation

These techniques help improve model generalization and reduce overfitting.

## Models Implemented

### CNN Model
A custom convolutional neural network was built with multiple layers:

- Convolution layers
- MaxPooling layers
- Dense layers
- Softmax output layer

Training details:
- Optimizer: Adam
- Loss function: Sparse categorical crossentropy
- Epochs: 40

Model performance:
- **Accuracy: 93.75%**

### ResNet50 Model
Transfer learning was applied using a pretrained **ResNet50** model.

Key steps:
- Pretrained ImageNet weights
- Frozen base model
- Global average pooling
- Fully connected classification layer

Model performance:
- **Accuracy: 92.96%**

## Model Evaluation
Evaluation metrics included:

- Accuracy
- Precision
- Recall
- Confusion matrix

Visualizations generated:
- Training vs validation accuracy curves
- Training vs validation loss curves
- Confusion matrix
- Model comparison chart

## Results
The CNN model slightly outperformed ResNet50 on this dataset.

| Model | Accuracy |
|------|------|
| CNN | 93.75% |
| ResNet50 | 92.96% |

Both models demonstrated strong performance for automated disease detection.

## Tools and Libraries
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Repository Structure

