# MNIST Digits Classification with PyTorch

This Jupyter notebook (`Notebook_3.ipynb`) demonstrates how to build and train a Convolutional Neural Network (CNN) for handwritten digit recognition using the MNIST dataset with PyTorch.

## Overview

The notebook implements a CNN model to classify handwritten digits (0-9) from the MNIST dataset. The model consists of three convolutional blocks followed by fully connected layers, achieving high accuracy on the digit recognition task.

## Features

- **Dataset**: MNIST handwritten digits dataset
- **Model Architecture**: 
  - 3 Convolutional blocks with Batch Normalization and Max Pooling
  - Fully connected layers for classification
- **Training**: Adam optimizer with Cross-Entropy loss
- **Evaluation**: Test accuracy and loss calculation
- **Visualization**: Accuracy plot over test batches

## Prerequisites

- Python 3.x
- PyTorch
- Torchvision
- Matplotlib
- tqdm (for progress bars)
- requests (for downloading helper functions)

## Installation

Install the required packages:

```bash
pip install torch torchvision matplotlib tqdm requests
```

## Usage

1. Open the notebook in Jupyter or VS Code
2. Run the cells in order:
   - Import libraries and check versions
   - Set up device (CPU/CUDA)
   - Download and load MNIST dataset
   - Create data loaders
   - Define the CNN model
   - Train the model (10 epochs)
   - Evaluate on test set
   - Visualize results

## Model Architecture

The CNN model includes:
- Conv2d layers with increasing channels (32 → 64 → 128)
- Batch Normalization after each convolution
- ReLU activation and Max Pooling
- Flatten layer followed by Linear layers (128 → 64 → 10)

## Training Details

- **Epochs**: 10
- **Batch Size**: 64
- **Optimizer**: Adam (lr=0.001)
- **Loss Function**: Cross-Entropy Loss

## Results

The model typically achieves high accuracy (>95%) on the MNIST test set after training.

## Notes

- The notebook downloads the MNIST dataset automatically
- Helper functions are downloaded from a GitHub repository
- GPU acceleration is used if available (CUDA)