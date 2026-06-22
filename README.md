# STAQ Ingestion Protocol 

DIP is a **probabilistic constraint-field compiler** that converts archival spatial and structural documents into a **multi-layer spatiotemporal state representation** with explicit uncertainty and causal separation.

It does not assume determinism. It explicitly models:

- what is known
- what is inferred
- what is uncertain
- what evolves causally

---

# 1. Structural Decomposition (KEY FIX)

Instead of a single unified field, DIP outputs four coupled layers:

- Geometry Layer → what exists spatially  
- Constraint Layer → what must hold structurally  
- Causal Dynamics Layer → how states evolve over time  
- Uncertainty Layer → what is unknown or underdetermined  

---

# 2. Core State Representation

DIP defines a structured state:

S(x, y, t) = { G, C, D, U }

Where:

- G(x,y,t): geometric structure (spatial configuration)
- C(x,y,t): constraint manifold (valid structural relationships)
- D(x,y,t): causal dynamics field (state transitions over time)
- U(x,y,t): uncertainty field (ambiguity, missingness, conflict)

---

# 3. Uncertainty as First-Class State

Uncertainty is explicitly modeled:

U(x,y,t) = P(missing structure, ambiguity, conflicting observations)

Key properties:

- incomplete documents are not forced into full reconstruction
- ambiguity is preserved, not hidden
- uncertainty propagates downstream intentionally

---

# 4. Separation of Geometry and Causality

### Geometry (G)
- static spatial structure
- topology and layout
- physical arrangement

### Causality (D)
- state transitions
- temporal dependencies
- propagation rules

### Constraint (C)
- validity rules over structure and dynamics

Causality is not inferred from geometry alone — it is a separate field constrained by structure.

---

# 5. Pipeline Structure (Decomposed Compiler)

DIP operates as a staged compiler:

Document Input
    ↓
(1) Geometric Reconstruction → G
    ↓
(2) Constraint Extraction → C
    ↓
(3) Causal Inference → D
    ↓
(4) Uncertainty Modeling → U
    ↓
Structured State Output S(x,y,t)

Each stage is independently testable and correctable.

---

# 6. Layered Loss Functions

Instead of a single loss, DIP uses four:

## Geometry Loss
LG = spatial inconsistency

## Constraint Loss
LC = violation of structural rules

## Causal Loss
LD = inconsistent temporal transitions

## Uncertainty Loss
LU = miscalibrated confidence / entropy error

Total system loss:

L = αLG + βLC + γLD + δLU

---

# 7. PNG vs JPEG Operators (Fidelity Modes)

## 🟢 PNG Operator (Lossless Mode)

Preserves:
- full geometry (G)
- full constraints (C)
- full causal structure (D)
- explicit uncertainty (U)

Used for:
- simulation
- audit
- ground truth reconstruction

---

## 🔴 JPEG Operator (Projected Mode)

Projects state onto a reduced manifold:

S → Π𝓜(G, C, D)

While:
- compressing uncertainty into bounded envelopes

Used for:
- real-time coordination
- prediction markets
- edge inference systems

---

# 8. Causal Structure Definition

Causality is defined as:

D(x,y,t): directed transitions over constrained state space

Key rule:

- geometry constrains possible transitions
- constraints restrict allowable dynamics
- uncertainty modulates confidence in transitions

---

# 9. Relationship to STAQ Stack

DIP produces structured state S(x,y,t) which feeds:

- Geodesic Coordinate Engine (GCE) → spatial normalization
- Lattice Constraint Layer (SLCM) → constraint validation
- SET → system stress testing
- STAQ inference layer → observability optimization

---

# 10. System Output

DIP outputs a multi-layer representation:

## Geometric Layer
- spatial primitives
- structural embeddings

## Constraint Layer
- graph G = (V, E)
- physical relationships

## Causal Layer
- temporal evolution field D(x,y,t)

## Uncertainty Layer
- entropy field U(x,y,t)

---

# 11. Scope Definition

DIP is NOT:

- a machine learning model
- a vision system
- a probabilistic generative model
- a language model

DIP IS:

> a structured spatiotemporal constraint-field compiler with explicit uncertainty and causal decomposition for physical inference systems
