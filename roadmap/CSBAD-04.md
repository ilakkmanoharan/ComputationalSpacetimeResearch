# CSBAD-04 — Black Hole Information Boundaries and Quantum Recovery

[Master roadmap](../ROADMAP.md) · [Theory overview](../THEORY.md) · [Lemma register](LEMMA_REGISTER.md)

## Theory and question

Directed access restrictions motivate a boundary model; define global evolution, accessible subsystem, channel and recovery map separately. A no-escape graph alone does not imply global information destruction.

## Archived papers and evidence

- **CSBAD-04 — Black Hole Information Boundaries** · [paper](../theory/CSBAD/modules/CSBAD-04/Research_Paper.pdf) · [editable manuscript](../theory/CSBAD/modules/CSBAD-04/manuscript.md) · [Lean](../theory/CSBAD/lean/CSBAD04.lean) · [audit](../theory/CSBAD/LEAN_AUDIT.md) · 2 historically audited supporting statements.
- **CSBAD-04B — Directed Information Boundaries, Mesh-Scale Horizon Cuts, and Recovery Obstructions** · [paper](../theory/CSBAD-B/modules/CSBAD-04B/Research_Paper.pdf) · [editable manuscript](../theory/CSBAD-B/modules/CSBAD-04B/manuscript.md) · [Lean](../theory/CSBAD-B/lean/CSBAD04B.lean) · [audit](../theory/CSBAD-B/LEAN_AUDIT.md) · 8 historically audited supporting statements.
- **CSBAD-04C — Dynamic Escape Boundaries, Null-Shell Horizons and Information Recovery** · [paper](../theory/CSBAD-C/modules/CSBAD-04C/Research_Paper.pdf) · [editable manuscript](../theory/CSBAD-C/modules/CSBAD-04C/manuscript.md) · [Lean](../theory/CSBAD-C/lean/CSBAD04C.lean) · [audit](../theory/CSBAD-C/LEAN_AUDIT.md) · 18 historically audited supporting statements.
- **CSBAD-04D — Dynamical Quantum Information Recovery** · [paper](../theory/CSBAD-D/modules/CSBAD-04D/Research_Paper.pdf) · [editable manuscript](../theory/CSBAD-D/modules/CSBAD-04D/manuscript.md) · [Lean](../theory/CSBAD-D/lean/CSBAD04D.lean) · [audit](../theory/CSBAD-D/LEAN_AUDIT.md) · 9 historically audited supporting statements.
- **CSBAD-04E — Coherent Graph Propagation and Quantum Recovery** · [paper](../theory/CSBAD-04E/Research_Paper.pdf) · [editable manuscript](../theory/CSBAD-04E/manuscript.md) · [Lean](../theory/CSBAD-04E/lean/CSBAD04E.lean) · [audit](../theory/CSBAD-04E/LEAN_AUDIT.md) · 11 historically audited supporting statements.

## Historical mathematical progress

A: forward-closed regions. B: cut reachability, collisions and reversibility counterexamples. C: future-dependent escape, thin-shell model and exterior indistinguishability. D: erasure channel models and finite route statistics. E: coherent propagation, recovery algebra and correlated-channel examples.

Each paper's [foundational reductions](../theory/CSBAD/REDUCTIONS.md) and corresponding later-stage registers define exact proof hypotheses. Local Lean evidence is limited to the statements in the corresponding source; historical verification does not imply laboratory or continuum validation. See [named lemma register](LEMMA_REGISTER.md).

## Open hypotheses (historical IDs retained)

- Foundational: H04-A: Derive an appropriate forward-closed causal region from a convergent discretization of a known spacetime and show convergence of its boundary to the relevant continuum horizon; separately investigate information accessibility in quantum models.

### CSBAD-04B

- H04B.1: dynamic global event horizon convergence relative to future null infinity in an asymptotically appropriate spacetime.
- H04B.2: operational quantum recoverability/distinguishability in a specified unitary or open-system model.
- H04B.3: independently observable difference between a computational boundary model and known black-hole physics.


### CSBAD-04C

- H04C.1 — Intrinsic dynamical graph boundary converges to event horizon defined using future null infinity, not a supplied terminal cut.  
- H04C.2 — Specify a semiclassical black-hole information channel with independently testable recovery including radiation and environment.  
- H04C.3 — A new boundary mechanism is operationally distinguishable from GR plus standard quantum channels with realistic experimental uncertainties.


### CSBAD-04D

- H04D.1 Physical quantum-field-to-channel derivation for evolving curved spacetime.
- H04D.2 Recovery and complementary-channel bounds for physically justified non-erasure channels.
- H04D.3 Experimental discrimination beyond exterior-only observations with environment and radiation access.


### CSBAD-04E

- H1.3: derive covariant quantum-field Hamiltonian from graph geometry.
- H4.1: permanent operational obstruction under evolving physical horizon.
- H4.2: interacting multiexcitation and energy-constrained quantum recovery.
- H4.3: determine whether observed evidence requires global noninvertibility.


## Next proposed research question and proof program

Derive a microscopic geometry-dependent Hamiltonian and CPTP channel; establish recovery bounds for correlated/interacting systems and dynamical horizons; compare global invertibility with access-limited recoverability.

### Acceptance criteria

Explicit channel with specified environment and observer access, independent microscopic assumptions, recovery/error bounds and distinguishable observables. No physical black-hole destruction conclusion from finite graph models.

Proposed research targets are not new verified results. Break the next focal lemma into explicit reductions, numbered hypotheses and proof obligations; prepare its own paper and non-draft batch PR according to [AGENTS.md](../AGENTS.md). Record exact proofs, counterexamples, evidence and open obligations. The current roadmap does not create a new research paper or submit to external venues.
