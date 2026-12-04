# lean-transfer-matrix

<!-- RESEARCH-UPDATE-2026-09-09 -->
> **Research update · 9 September 2026:** [verified source cards, limits and next experiments](research/updates/2026-09-09.md) · [machine-readable dossier](research/updates/2026-09-09.json).

Satellite Lean 4 + Mathlib repository for the THE-ERIKSSON-PROGRAMME.

This repo formalizes a small, honest transfer-matrix dictionary:

* lattice measure / finite model data -> transfer operator data;
* transfer spectral gap -> exponential two-point clustering;
* exponential clustering -> lower bound on transfer gap, when the finite transfer reconstruction hypothesis is supplied.
* finite-noise blindness: a normalized moment window can be contaminated by an
  atom at transfer eigenvalue `1` while every recorded moment moves by at most
  the atom's weight; the construction and its zero-mass consequence are
  machine-checked in `FiniteNoiseBlindness.lean`.

## Scope disclaimer

This is not a proof of the Yang-Mills mass gap. It does not prove reflection positivity, Osterwalder-Schrader reconstruction, a gauge-field transfer operator, Balaban estimates, or Kotecky-Preiss cluster expansion hypotheses. Those must enter as explicit imported hypotheses from the appropriate satellite repos.

The current `main` branch contains no `sorry`. Frontier statements with `sorry` belong on `frontier/*` branches and must be reflected in `HYPOTHESIS_FRONTIER.md`.

## Toolchain

The toolchain and Mathlib lock are copied from `github.com/lluiseriksson/THE-ERIKSSON-PROGRAMME` as of 2026-07-03:

* Lean: `leanprover/lean4:v4.29.0-rc6`
* Mathlib: `07642720480157414db592fa85b626dafb71355b`

## Milestones

* M0: zero-field one-dimensional Ising transfer matrix, explicit two-vector diagonalization, and correlation ratio formula. Closed without `sorry`.
* M1: finite-dimensional forward interface, currently hypothesis-explicit pending Perron-Frobenius/spectral-decomposition formalization.
* M2: finite-dimensional reverse interface, currently hypothesis-explicit.
* M3: discrete Gaussian chain, not started.

## Build

```bash
lake exe cache get
lake build
lake env lean audit/FiniteNoiseBlindnessAxioms.lean
```
