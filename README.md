# MVC Project: Multilayer Perceptron
**Roll No:** 25I-2523  
**Course:** Artificial Neural Networks  
**University:** NUCES  

---

## Project Overview
Manual implementation of a Multilayer Perceptron (MLP) — from forward pass to backpropagation, gradient descent, and optimizers. Then scaled to MNIST using NumPy.

---


## Tasks Covered
| Task | Description |
|------|-------------|
| Task 1 | Forward Pass |
| Task 2 | MSE Loss Calculation |
| Task 3 | Backpropagation |
| Task 4 | Weight Update & Multiple Iterations |
| Task 5 | Mini-Batch Gradient Descent |
| Task 6 | Optimizers (Momentum & NAG) |
| Task 7 | Python Implementation on MNIST |

---

## Network Architecture

### Manual Tasks (Tasks 1–6)
```
Input (2) → Hidden Layer 1 (2, Sigmoid) → Hidden Layer 2 (2, Sigmoid) → Output (1, Sigmoid)
```

### MNIST (Task 7)
```
Input (784) → Hidden Layer 1 (128, Sigmoid) → Hidden Layer 2 (64, Sigmoid) → Output (10, Sigmoid)
```

---

## Results (Task 7)
- **Optimizer:** Mini-Batch SGD (batch=32, η=0.1)
- **Epochs:** 20
- **Loss:** Decreases consistently across epochs
- **Test Accuracy:** ~90–95% on MNIST test set
