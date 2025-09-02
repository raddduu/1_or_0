# Deep Prototype-Based Networks (DPBN) – Experiments

This repository contains the implementation of the **Deep Prototype-Based Network (DPBN)** introduced in the master thesis:

The DPBN architecture integrates **autoencoders** and **prototype layers** to provide **multi-level interpretability** while achieving high classification accuracy on the **MNIST dataset**.

---

## Experiments

### **Experiment 1: Baseline DPBN**
- **Notebook:** `experiment_1.ipynb`
- Implements a **4-layer DPBN** with alternating autoencoders and prototype layers.
- Deeper prototypes become less interpretable.

---

### **Experiment 2: Model Distillation**
- **Notebook:** `experiment_2.ipynb`
- Transfers the deepest prototypes from Experiment 1 into a **shallow single-layer DPBN**.

---

### **Experiment 3: Random Prototypes**
- **Notebooks:** `experiment_3_1.ipynb`, `experiment_3_2.ipynb`
- Uses **randomly initialized frozen prototypes**.
- interpretability and credibility drop significantly.
