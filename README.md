# Impact of Regularization Techniques on Feed-Forward Neural Networks

## Project Overview

This project investigates the impact of different regularization techniques on Feed-Forward Neural Networks using the Fashion-MNIST dataset.

The objective is to understand how regularization techniques help reduce overfitting and improve the generalization ability of neural networks.

Six different configurations are implemented and compared based on training accuracy, validation accuracy, test accuracy, and the training-validation accuracy gap.

## Objectives

- Understand the concept of overfitting in neural networks.
- Implement different regularization techniques.
- Compare model performance across different configurations.
- Analyze training and validation accuracy.
- Identify which technique provides better generalization.

## Dataset

**Fashion-MNIST**

Fashion-MNIST is a dataset consisting of grayscale images of clothing items.

- Training dataset: 60,000 images
- Test dataset: 10,000 images
- Image dimensions: 28 × 28 pixels
- Number of classes: 10

For this experiment:
- 5,000 samples are used for training.
- 5,000 samples are used for validation.
- 10,000 official test samples are used for evaluation.

Images are normalized and flattened into 784 features before being passed to the neural network.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Fashion-MNIST

## Model Architecture

A Feed-Forward Neural Network (FNN) is implemented with the following architecture:

- Input layer: 784 features
- Hidden layers: 4 Dense layers
- Neurons per hidden layer: 256
- Activation function: ReLU
- Output layer: 10 neurons
- Output activation: Softmax
- Optimizer: Adam
- Loss function: Sparse Categorical Crossentropy
- Batch size: 64
- Maximum epochs: 40

## Regularization Techniques Compared

| Technique | Description |
|---|---|
| No Regularization | Baseline model without regularization |
| L1 Regularization | Adds an L1 penalty to model weights |
| L2 Regularization | Adds an L2 penalty to model weights |
| L1 + L2 | Combines L1 and L2 penalties |
| Dropout | Randomly disables 50% of neurons during training |
| Early Stopping | Stops training when validation loss stops improving |

## Experimental Results

The following results were obtained from the experiment:

| Technique | Training Accuracy | Validation Accuracy | Test Accuracy | Accuracy Gap |
|---|---:|---:|---:|---:|
| No Regularization | 95.54% | 83.30% | 82.49% | 12.24% |
| L1 | 86.72% | 80.46% | 80.50% | 6.26% |
| L2 | 94.82% | 82.70% | 82.37% | 12.12% |
| L1 + L2 | 85.90% | 78.08% | 78.29% | 7.82% |
| Dropout | 85.42% | 82.82% | 82.82% | 2.60% |
| Early Stopping | 88.88% | 79.42% | 81.40% | 9.46% |

### Learning Curves

![Regularization Experiment Results](regularization_results.png)

## Key Observations

1. **No Regularization:** Achieved high training accuracy but showed a large training-validation gap, indicating overfitting.
2. **L1 Regularization:** Reduced the accuracy gap but also reduced overall model
