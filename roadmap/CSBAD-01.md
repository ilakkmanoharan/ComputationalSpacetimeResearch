# CSBAD-01 — Biological Agent Liveness

[Master roadmap](../ROADMAP.md) · [Theory overview](../THEORY.md) · [Lemma register](LEMMA_REGISTER.md)

## Theory and question

A biological organism is modeled as a dynamical state with observations and a defined viability label. A heartbeat/health-check analogy is explanatory only; no external simulation registration or clinical claim follows.

## Archived papers and evidence

- **CSBAD-01 — Biological Agent Liveness** · [paper](../theory/CSBAD/modules/CSBAD-01/Research_Paper.pdf) · [editable manuscript](../theory/CSBAD/modules/CSBAD-01/manuscript.md) · [Lean](../theory/CSBAD/lean/CSBAD01.lean) · [audit](../theory/CSBAD/LEAN_AUDIT.md) · 2 historically audited supporting statements.

## Historical mathematical progress

R01.1–R01.2 establish collision obstruction and recovery-based classification in a binary-label abstraction.

Each paper's [foundational reductions](../theory/CSBAD/REDUCTIONS.md) and corresponding later-stage registers define exact proof hypotheses. Local Lean evidence is limited to the statements in the corresponding source; historical verification does not imply laboratory or continuum validation. See [named lemma register](LEMMA_REGISTER.md).

## Open hypotheses (historical IDs retained)

- Foundational: H01-A: For an experimentally specified physiological state space, a multimodal observation map with explicit time windows could provide rigorously bounded classification error. State distribution, noise and clinical definitions must be specified. A separate empirical validation is required.

## Next proposed research question and proof program

Define a physiological state space, observable windows and measurement noise; derive identifiability or calibrated classification-error bounds, then validate on appropriately authorized independent data.

### Acceptance criteria

A fully specified classifier, uncertainty/error bound on held-out data, and a documented limitation where observations collide. No clinical diagnosis from the abstract model.

Proposed research targets are not new verified results. Break the next focal lemma into explicit reductions, numbered hypotheses and proof obligations; prepare its own paper and non-draft batch PR according to [AGENTS.md](../AGENTS.md). Record exact proofs, counterexamples, evidence and open obligations. The current roadmap does not create a new research paper or submit to external venues.
