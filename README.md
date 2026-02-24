# Image Classification using Neural Networks and CNN Architectures

## Overview

This project explores different neural network architectures for image classification using the Fashion MNIST dataset.

The study compares:

- A baseline dense neural network
- An improved dense network with dropout regularisation
- A shallow convolutional neural network (CNN)
- A deeper CNN architecture
- Performance differences between SGD and Adam optimisers

The objective was to analyse how architectural depth and optimiser choice influence generalisation performance and training efficiency.

---

## Methodology

1. Implemented fully connected (dense) neural networks as a baseline.
2. Introduced dropout and increased hidden units to improve generalisation.
3. Transitioned to convolutional neural networks to capture spatial features.
4. Increased architectural depth to extract more complex feature hierarchies.
5. Compared optimisation strategies (SGD with momentum vs Adam).

All models were evaluated on held-out test data to assess generalisation performance.

---

## Key Findings

- Dense neural networks achieved solid baseline performance.
- Adding dropout improved generalisation and reduced overfitting.
- Convolutional architectures significantly improved accuracy by leveraging spatial structure in image data.
- Increasing depth improved representation learning.
- Switching from SGD to Adam accelerated convergence and improved final performance.

The deep CNN trained with Adam consistently achieved approximately 92% test accuracy, outperforming the other configurations.

---

## Technical Highlights

- Implemented dense and convolutional architectures using TensorFlow / Keras
- Applied dropout regularisation to control overfitting
- Compared optimisers under controlled architectural settings
- Analysed training and validation performance curves
- Evaluated generalisation using test data

---

## Tools and Libraries

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

---

## How to Run

Install dependencies:

pip install -r requirements.txt

Then open the notebook:

jupyter notebook cnn_architecture_optimizer_comparison.ipynb

---

## Summary

This project demonstrates how architectural design decisions and optimisation strategies impact deep learning performance. Increasing model depth improved feature extraction capability, while adaptive optimisation (Adam) improved convergence speed and final accuracy.

The experiment highlights the importance of controlled comparisons when evaluating neural network performance.