# Holographic Neural Operator (HNO)

**Fields become geometry. Geometry becomes computation.**

Holographic Neural Operators (HNO) are a family of neural operator architectures inspired by emergent geometry and physical connectivity.

Unlike traditional neural operators that learn on a fixed spatial grid, HNO allows the governing field itself to generate the computational basis used for operator learning.

The central hypothesis of HNO is:

> The most efficient representation of a physical system should emerge from the physical medium itself.

---

# Motivation

Most neural operators learn mappings of the form

\[
\mathcal{G}: a(\mathbf{x}) \rightarrow u(\mathbf{x})
\]

using fixed representations such as:

- Fourier modes (FNO)
- Convolutional features (U-Net)
- Graph embeddings
- Learned latent spaces

These methods assume that geometry is fixed and physics evolves within that geometry.

HNO explores the inverse perspective:

> What if the physical field determines the geometry on which computation occurs?

For many physical systems, connectivity is more important than Euclidean distance.

Examples include:

- Groundwater flow through preferential pathways
- Diffusion in heterogeneous media
- Flow in fractured rock
- Electromagnetic propagation through variable materials
- Transport in porous media

In such systems, two nearby points may be effectively disconnected, while distant points may be strongly connected through high-conductivity pathways.

HNO seeks to learn on this induced connectivity structure.

---

# Core Idea

Traditional operator learning:

```text
Field
  ↓
Fixed Basis
  ↓
Operator
  ↓
Solution
```

HNO:

```text
Field
  ↓
Travel-Time Geometry
  ↓
Adaptive Basis
  ↓
Operator
  ↓
Solution
```

Rather than expanding solutions in fixed Fourier modes, HNO constructs modes that emerge from the medium being simulated.

---

# HNO v0.4

Version 0.4 introduces a randomized travel-time basis generation strategy.

Previous versions generated basis functions from a small set of fixed source locations.

Version 0.4 instead uses:

```text
Permeability Field
        ↓
Random Source Locations
        ↓
Travel-Time Diffusion
        ↓
Snapshot Ensemble
        ↓
SVD Compression
        ↓
Dominant Hydraulic Modes
```

This removes dependence on manually chosen anchor points and allows the basis to adapt automatically to each permeability realization.

---

# Travel-Time Basis

The permeability field \(K\) is interpreted as a propagation metric.

High permeability regions permit rapid information propagation.

Low permeability regions slow or restrict propagation.

Random source locations are injected into the domain and propagated according to the travel-time metric.

Each propagation creates a snapshot that encodes:

- preferential flow paths
- barriers
- channels
- large-scale connectivity patterns

An SVD is then applied to the collection of snapshots.

The dominant singular vectors become the basis functions used by HNO.

Conceptually:

\[
K
\rightarrow
\text{Travel-Time Geometry}
\rightarrow
\Phi
\]

where \(\Phi\) denotes the adaptive basis.

---

# Why Travel-Time Modes?

Traditional spectral methods assume information propagates uniformly through space.

Many physical systems do not.

Consider groundwater flow:

```text
A ------------------------ B

High conductivity channel
```

Although A and B are physically distant, they are hydraulically close.

Conversely:

```text
A | Clay Barrier | B
```

may be physically nearby but effectively disconnected.

Travel-time modes naturally encode these relationships.

The resulting basis aligns with the physical connectivity of the medium rather than simple Euclidean distance.

---

# Architecture

```text
Physical Field K
        │
        ▼
Travel-Time Basis Generator
        │
        ▼
Adaptive Basis Φ
        │
        ▼
HNO Layers
        │
        ▼
Solution
```

Each HNO layer combines:

```text
Input Features
        ↓
Projection to Basis Modes
        ↓
Travel-Time Basis Interaction
        ↓
Mode Weighting
        ↓
Local Spatial Operator
        ↓
Residual Update
```

allowing information propagation through both:

- local interactions
- global travel-time connectivity

---

# Comparison with FNO

## Fourier Neural Operator (FNO)

```text
Field
  ↓
Fourier Transform
  ↓
Fixed Spectral Modes
  ↓
Operator
```

### Assumptions

- Geometry is fixed
- Euclidean distance defines interactions
- Basis does not depend on the medium

---

## Holographic Neural Operator (HNO)

```text
Field
  ↓
Travel-Time Geometry
  ↓
Adaptive Basis
  ↓
Operator
```

### Assumptions

- Geometry emerges from the field
- Connectivity is physics-dependent
- Basis changes with the medium

---

# Current Prototype

Current implementation includes:

- Darcy flow surrogate learning
- Randomized travel-time propagation
- SVD-based basis extraction
- Adaptive basis generation
- Dynamic operator layers
- PyTorch GPU training
- Resolution-independent operator framework

---

# Example Workflow

```text
Permeability Field
        ↓
Generate Travel-Time Snapshots
        ↓
SVD Compression
        ↓
Generate Adaptive Basis
        ↓
Neural Operator
        ↓
Predicted Solution
```

---

# Research Questions

HNO explores whether computational spaces should emerge from physical structure rather than be imposed beforehand.

Key questions include:

- Can physical fields generate superior operator bases?
- Can adaptive geometry improve generalization?
- Can travel-time connectivity outperform Euclidean connectivity?
- Can field-generated bases replace fixed spectral representations?
- Can operator learning become more physics-aware?

---

# Inspiration

HNO draws inspiration from:

- Neural Operators
- Geometric Deep Learning
- Diffusion Geometry
- Spectral Methods
- Manifold Learning
- Emergent Geometry
- Holographic Ideas from Physics

HNO does **not** implement AdS/CFT or string-theory holography directly.

Instead, it explores a broader principle:

> Physical structure can generate the computational space on which learning occurs.

---

# Installation

```bash
git clone https://github.com/Deltares-research/Holographic-Neural-Operator.git

cd Holographic-Neural-Operator

pip install -r requirements.txt
```

---

# Training

```python
for batch in train_loader:

    K = batch["x"]

    target = batch["y"]

    prediction = model(K)

    loss = criterion(
        prediction,
        target
    )

    optimizer.zero_grad()

    loss.backward()

    optimizer.step()
```

---

# Citation

```bibtex
@software{hno2026,
  title={Holographic Neural Operator},
  author={Jonathan Nuttall},
  year={2026},
  version={0.4},
  url={https://github.com/Deltares-research/Holographic-Neural-Operator}
}
```

---

# Philosophy

> Physics should not merely be the subject being learned.
>
> Physics should define the space in which learning occurs.

**Fields become geometry. Geometry becomes computation.**