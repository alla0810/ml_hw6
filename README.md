# HW6 - Neural Networks & Autograd (CS446)

This project implements a minimal neural network framework from scratch, including reverse-mode automatic differentiation.

## Files 

### hw6_q3_autograd.py
- Scalar-based computation graph
- Reverse-mode automatic differentiation
- Supported operations:
    - Addition, Multiplication, Power
    - ReLU, Sigmoid
    - BCEWithLogitsLoss (numerically stable)

### hw6_q3_nn.py
- Neural network modules
- Neuron (linear unit)
- Linear layer
- Activation functions (ReLU, Sigmoid)
- BCEWithLogitsLoss wrapper


### hw6_q3_optim.py
- SGD optimizer
- Parameter update: θ ← θ - lr · grad

### hw6_q3_utils.py
- Training loop implementation
- Batch sampling
- Forward pass, loss computation
- Backpropagation and optimization
- Accuracy computation


## Method

### Reverse-mode Autograd
- Computation graph (DAG) built from scalar operations
- Depth-first traversal
- Backpropagation in reverse order

### Neural Network
- Multi-layer perceptron (MLP)
- Linear → ReLU → Linear → ReLU → Linear
- Binary classification with BCE loss

### Optimization
- Stochastic Gradient Descent (SGD)
- Manual gradient propagation via autograd

## Usage

Run Jupyter notebook:

```bash 
jupyter lab
```
Open:
hw6.ipynb

Run all cells to compare our implementation with PyTorch.

## Result
- Training loss decreases
- Accuracy improves (~0.89)
- Results match PyTorch implementation closely


© 2026 by KyoSook Shin
