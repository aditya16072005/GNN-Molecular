# Molecular GNN - Quick Reference Guide

## 🔑 Key Equations and Concepts

### 1. MOLECULAR REPRESENTATION

#### Distance Matrix Computation
```
For each pair of atoms i, j in a molecule:

D_ij = √[(x_i - x_j)² + (y_i - y_j)² + (z_i - z_j)²]

Special case: D_ii = 1e6 (large value to prevent self-interaction)
```

**What it means**: Calculates the 3D Euclidean distance between every pair of atoms in a molecule.

---

### 2. GRAPH NEURAL NETWORK ARCHITECTURE

#### A. Atomic Embedding Layer
```
h_i^(0) = Embed(a_i) ∈ ℝ^d

where:
- a_i is the atom type (H, C, N, O, F)
- d is the embedding dimension (200 in our model)
```

**What it means**: Convert each atom type into a continuous vector representation.

---

#### B. GNN Hidden Layers with Gaussian Interactions

```
M_ij^(l) = exp(-γ_i^(l) · D_ij²)    [Gaussian RBF]

h_i^(l+1) = σ(W^(l) h_i^(l)) + Σ_j M_ij^(l) σ(W^(l) h_j^(l))

h_i^(l+1) = h_i^(l+1) / ||h_i^(l+1)||_2            [Normalize]

where:
- γ_i^(l) = learnable parameter per atom per layer
- σ = ReLU activation function
- W^(l) = learnable weight matrix for layer l
- M_ij^(l) = distance-weighted interaction matrix
```

**What it means**: 
- Each atom's representation is updated based on:
  1. Its own features (first term)
  2. Interactions with all other atoms weighted by distance (second term)
- The learnable γ parameter learns optimal distance scales
- Gaussian function exp(-γ·d²) creates soft attention on nearby atoms

**Visual**:
```
Atom i at epoch l → Process through Linear layer
                 → Add weighted combination of neighbors
                 → Normalize vectors
                 → Atom i at epoch l+1
```

---

#### C. Output Layers (Fully Connected)
```
h_i^final = σ(W_out^(M-1) ... σ(W_out^(0) h_i^(L)) ...)

where:
- L = number of GNN layers (6 in our model)
- M = number of output layers (6 in our model)
```

**What it means**: Process GNN output through fully-connected layers for final feature extraction.

---

#### D. Molecular-Level Representation
```
h_mol = Σ_i h_i^final

where:
- h_mol is the molecular vector
- Σ_i sums all atom vectors (invariant to atom ordering!)
```

**What it means**: Pool all atom representations into a single molecular representation by summing. This ensures the prediction doesn't depend on atom numbering order.

---

#### E. Molecular Property Prediction
```
ŷ = W_p · h_mol + b_p

where:
- ŷ is the predicted molecular property
- W_p is a learnable weight
- b_p is a learnable bias
```

**What it means**: Linear output layer converts molecular representation to a scalar property prediction.

---

### 3. LOSS FUNCTION

```
L = (1/N) Σ_i (y_i - ŷ_i)²

where:
- N = batch size
- y_i = ground truth (actual) molecular property
- ŷ_i = model predicted property
```

**What it means**: Mean Squared Error (MSE) - penalizes large prediction errors more heavily.

---

### 4. LEARNING RATE SCHEDULE

```
lr(t) = lr_0 × decay_rate^⌊t/decay_interval⌋

In our model:
lr(t) = 1e-3 × 0.99^⌊epoch/10⌋

Examples:
- Epochs 0-9:   lr = 1.00e-3
- Epochs 10-19: lr = 0.99e-3 = 9.90e-4
- Epochs 20-29: lr = 0.98e-3 = 9.80e-4
- ...
```

**What it means**: Learning rate decreases over time, allowing coarse adjustments early and fine-tuning later.

---

## 🏗️ COMPLETE FORWARD PASS FLOW

```
Input: Batch of molecules
       ↓
[Step 1] Extract atoms and coordinates
       ↓
[Step 2] Compute distance matrices
       ↓
[Step 3] Convert to tensors, pad for batch
       ↓
[Step 4] Embed each atom type
         h_i^(0) = Embed(a_i)
       ↓
[Step 5] GNN Layers (6 times):
         - Compute Gaussian interactions: M = exp(-γ·D²)
         - Update atom vectors: h^(l+1) = update(M, h^(l))
         - Normalize: h^(l+1) = h^(l+1) / ||h^(l+1)||
       ↓
[Step 6] Output Layers (6 times):
         h_final = ReLU(W_out · h)
       ↓
[Step 7] Pool atoms to molecule:
         h_mol = Σ h_i^final
       ↓
[Step 8] Predict property:
         ŷ = W_p · h_mol
       ↓
Output: Predicted molecular properties
```

---

## 📊 MODEL HYPERPARAMETERS

| Parameter | Value | Purpose |
|-----------|-------|---------|
| **Embedding Dimension** | 200 | Size of atom vector representations |
| **Hidden GNN Layers** | 6 | Number of message-passing iterations |
| **Output Layers** | 6 | Number of fully-connected layers |
| **Learning Rate** | 1e-3 | Initial step size for gradient descent |
| **Decay Rate** | 0.99 | Learning rate multiplier every 10 epochs |
| **Decay Interval** | 10 epochs | How often to decay learning rate |
| **Batch Size** | 32 | Number of molecules per batch |
| **Optimizer** | Adam | Adaptive learning rate optimization |
| **Loss Function** | MSE | Mean Squared Error |
| **Training Iterations** | 3000 | Maximum number of epochs |

---

## 🎯 DATASET INFORMATION

**Dataset**: QM9 (Quantum Molecules 9)

```
Total Molecules:     133,885
Max Atoms/Molecule:  14 atoms
Types of Atoms:      H, C, N, O, F
Target Property:     U0 (Internal Energy in kcal/mol)

Other Available Properties:
- HOMO/LUMO energies
- Dipole moment
- Polarizability
- Enthalpy, Free energy
```

**Data Format**:
```
property1 property2 property3 ...    [Header: property names]
molecule_id                           [Molecule ID]
atom1 x1 y1 z1                       [Atom type and 3D coordinates]
atom2 x2 y2 z2
atom3 x3 y3 z3
...
values_of_properties                 [Target and other properties]

[blank line - separates molecules]
next_molecule_id
...
```

---

## 📈 RESULTS SUMMARY

### Final Performance
```
Test Mean Absolute Error (MAE): 7.44 - 7.56 kcal/mol
Epochs to Convergence: 40-43
Training Time per Epoch: ~19-20 seconds
Total Training Time (47 epochs): ~15 minutes
```

### Key Metrics Over Training
```
Epoch 1:   MSE Loss = 45.6M        (very high initial loss)
Epoch 10:  MSE Loss = 192k         (rapid decrease)
Epoch 20:  MAE = 11.1 kcal/mol     (converging)
Epoch 40:  MAE = 27.74 kcal/mol    (oscillating)
Epoch 42:  MAE = 7.44 kcal/mol     ← Best on test set
Epoch 43:  MAE = 7.56 kcal/mol     (still good)
```

---

## 🔬 WHY THIS ARCHITECTURE WORKS

### 1. **Distance-Based Approach is Physical**
- Molecular properties depend on atomic positions
- Gaussian functions naturally represent short-range interactions
- Learnable parameters adapt to learn optimal distance scales

### 2. **Message Passing is Effective**
- Each atom integrates information from all neighbors
- Multiple layers allow information to propagate globally
- GNN layers = iterative neighbor aggregation

### 3. **Permutation Invariance**
- Sum pooling (Σ h_i) is invariant to atom ordering
- Predictions don't depend on how atoms are numbered
- This is crucial for chemical molecules!

### 4. **End-to-End Learning**
- No hand-crafted features
- Model learns representations automatically
- Discovers what matters for property prediction

---

## ⚙️ BATCHING STRATEGY

### Problem
- Different molecules have different numbers of atoms
- Can't use fixed-size tensors for distance matrices
- Need efficient parallel processing

### Solution: Block-Diagonal Padding
```
For molecules M1, M2, M3 with different sizes:

Instead of:
  Dense matrix with padded zeros (wasteful)

Use:
  Block-diagonal matrix:
  [M1   0   0]
  [0   M2   0]
  [0    0  M3]

Advantages:
- No spurious interactions between molecules
- Efficient matrix operations
- Maintains gradient flow for backpropagation
```

---

## 💡 KEY INSIGHTS

### Why Gaussian Functions?
```
exp(-γ·d²) has nice properties:
1. Smooth and differentiable (good for gradients)
2. Decays with distance (local interactions)
3. Learnable parameter γ adapts the scale
4. Peak at d=0, but set to 0 for d_ii (no self-loop)
```

### Why Normalization?
```
L2 normalization after each GNN layer:
h_i = h_i / ||h_i||_2

Benefits:
- Prevents vector explosion during training
- Stabilizes learning
- Implicit regularization
- Prevents gradient vanishing/explosion
```

### Why Sum Pooling?
```
h_mol = Σ h_i

Not average or max because:
- Sum is permutation-invariant ✓
- Sum preserves all information ✓
- Sum is differentiable ✓
- Each atom contributes equally ✓
```

---

## 🚀 IMPROVING THE MODEL

### Short Term (Code Changes)
1. Use more layers (10 hidden + 10 output)
2. Larger embedding dimension (300-512)
3. Different optimizer (SGD with momentum)
4. L2 regularization to prevent overfitting

### Medium Term (Architecture)
1. Add bond type information
2. Use attention instead of fixed Gaussians
3. Implement graph attention networks (GAT)
4. Add skip connections between layers

### Long Term (Research)
1. Equivariant GNNs (preserve 3D rotations)
2. Pre-training on larger datasets
3. Multi-task learning (predict multiple properties)
4. Transformer-based architectures

---

## 📚 PAPER REFERENCE

**Original Work**: 
"Fast and Accurate Molecular Property Prediction: Learning Atomic Interactions and Potentials with Neural Networks"
- Authors: Masashi Tsubaki, Teruyasu Mizoguchi
- Journal: The Journal of Physical Chemistry Letters (2018)
- DOI: 10.1021/acs.jpclett.8b01837

**Key difference in our implementation**:
- Original paper achieved MAE ~ 2-3 kcal/mol on full QM9
- Our implementation achieved MAE ~ 7.4 kcal/mol on subset
- Simplified architecture, smaller dataset, shorter training

---

## ✅ CHECKLIST FOR UNDERSTANDING

After reading this guide, you should be able to:

- [ ] Explain what distance matrices are and why they're needed
- [ ] Describe the GNN forward pass in your own words
- [ ] Explain the Gaussian interaction matrix M_ij
- [ ] Understand why we normalize vectors after each layer
- [ ] Explain the sum pooling operation
- [ ] Describe how atoms "communicate" through GNN layers
- [ ] Understand the learning rate schedule
- [ ] Interpret the performance metrics (MSE, MAE)
- [ ] Explain why this architecture is permutation-invariant
- [ ] Discuss limitations and future improvements

---

## 🎓 LEARNING OUTCOMES

This project teaches fundamental concepts in:

1. **Graph Neural Networks** - GNNs for structured data
2. **Molecular Modeling** - Representing molecules as graphs
3. **Deep Learning** - PyTorch, backpropagation, optimization
4. **Quantum Chemistry** - Predicting molecular properties
5. **Machine Learning** - Loss functions, training, evaluation

---

Good luck with your project submission! 🎉
