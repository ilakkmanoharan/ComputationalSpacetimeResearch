# CSBAD-03 — Distributed Clocks and Emergent Spacetime Geometry

[Master roadmap](../ROADMAP.md) · [Theory overview](../THEORY.md) · [Lemma register](LEMMA_REGISTER.md)

## Theory and question

Treat an interaction history as a causal graph. Positive local ticks induce clocks; order and volume may constrain a Lorentzian metric. The aim is intrinsic emergence, not imposing a target metric.

## Archived papers and evidence

- **CSBAD-03 — Distributed Clocks and Spacetime Geometry** · [paper](../theory/CSBAD/modules/CSBAD-03/Research_Paper.pdf) · [editable manuscript](../theory/CSBAD/modules/CSBAD-03/manuscript.md) · [Lean](../theory/CSBAD/lean/CSBAD03.lean) · [audit](../theory/CSBAD/LEAN_AUDIT.md) · 2 historically audited supporting statements.
- **CSBAD-03B — Exact Null-Lattice Causality and Quantitative Clock Approximation** · [paper](../theory/CSBAD-B/modules/CSBAD-03B/Research_Paper.pdf) · [editable manuscript](../theory/CSBAD-B/modules/CSBAD-03B/manuscript.md) · [Lean](../theory/CSBAD-B/lean/CSBAD03B.lean) · [audit](../theory/CSBAD-B/LEAN_AUDIT.md) · 9 historically audited supporting statements.
- **CSBAD-03C — Intrinsic Diamond Counts and Quantitative Flat Causal Geometry** · [paper](../theory/CSBAD-C/modules/CSBAD-03C/Research_Paper.pdf) · [editable manuscript](../theory/CSBAD-C/modules/CSBAD-03C/manuscript.md) · [Lean](../theory/CSBAD-C/lean/CSBAD03C.lean) · [audit](../theory/CSBAD-C/LEAN_AUDIT.md) · 11 historically audited supporting statements.
- **CSBAD-03D — Emergent Curved Spacetime from Interaction Graphs** · [paper](../theory/CSBAD-D/modules/CSBAD-03D/Research_Paper.pdf) · [editable manuscript](../theory/CSBAD-D/modules/CSBAD-03D/manuscript.md) · [Lean](../theory/CSBAD-D/lean/CSBAD03D.lean) · [audit](../theory/CSBAD-D/LEAN_AUDIT.md) · 10 historically audited supporting statements.
- **CSBAD-03E — Order-Volume Reconstruction and Four-Dimensional Curvature** · [paper](../theory/CSBAD-03E/Research_Paper.pdf) · [editable manuscript](../theory/CSBAD-03E/manuscript.md) · [Lean](../theory/CSBAD-03E/lean/CSBAD03E.lean) · [audit](../theory/CSBAD-03E/LEAN_AUDIT.md) · 7 historically audited supporting statements.

## Historical mathematical progress

A: positive clock increments/comparisons. B: null lattice reachability and clock approximation. C: intrinsic diamond enumerations and flat causal geometry. D: evolving graph reachability, optical metric and curvature estimates in a particular construction. E: order-volume reconstruction and scalar curvature-estimator algebra; intrinsic generic graph dynamics remain open.

Each paper's [foundational reductions](../theory/CSBAD/REDUCTIONS.md) and corresponding later-stage registers define exact proof hypotheses. Local Lean evidence is limited to the statements in the corresponding source; historical verification does not imply laboratory or continuum validation. See [named lemma register](LEMMA_REGISTER.md).

## Open hypotheses (historical IDs retained)

- Foundational: H03-A: Construct a locally determined causal event graph and a refinement sequence whose independent clock ratios, redshift and causal observables converge to those of a specified relativistic metric. Prove convergence without encoding the desired observables as inputs.

### CSBAD-03B

- H03B.1: local metric-independent graph dynamics with an abstraction map converging to a relativistic causal order and metric.
- H03B.2: uniform compact-region clock and metric approximation estimates beyond provided flat geometry.
- H03B.3: independently derived gravitational clock and redshift law, not metric supplied as input.


### CSBAD-03C

- H03C.1 — A metric-independent update law yields curved 3+1 Lorentzian geometry.  
- H03C.2 — Compactness, continuum order/volume convergence and intrinsic clock stability with geometric covariance hold.  
- H03C.3 — Derived gravitational redshift/curvature predictions agree with or distinguish independently measured data.


### CSBAD-03D

- H03D.1 Dynamics of unlabeled graphs producing dimension, geometry and clocks without prescribed global layering/address layout.
- H03D.2 Intrinsic curvature convergence for inhomogeneous interaction laws, with gauge independence and quantitative regularity.
- H03D.3 Einstein-compatible conserved dynamics and independent physical clock/curvature evidence.


### CSBAD-03E

- H2.3: unlabeled graph chart, calibrated volume density, curve reconstruction.
- H4.1: physically derived relabeling-invariant graph action and Einstein-like continuum dynamics.
- H4.2: generic inhomogeneous curvature convergence, including volume sampling rates.


## Next proposed research question and proof program

Construct relabeling-invariant graph dynamics and intrinsic volume calibration; prove identifiability up to geometric equivalence, curvature/proper-time convergence on nonflat families, and then derive Einstein-like equations if warranted.

### Acceptance criteria

Independent graph-only reconstruction on controlled nonflat 3+1-dimensional examples; explicit assumptions, convergence rates, gauge/scale treatment and tested failure modes. Coordinate or clock input must be disclosed.

Proposed research targets are not new verified results. Break the next focal lemma into explicit reductions, numbered hypotheses and proof obligations; prepare its own paper and non-draft batch PR according to [AGENTS.md](../AGENTS.md). Record exact proofs, counterexamples, evidence and open obligations. The current roadmap does not create a new research paper or submit to external venues.
