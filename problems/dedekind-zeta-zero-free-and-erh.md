# Zero-free regions and Extended Riemann Hypothesis for Dedekind zeta functions

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Number theory, Algebraic geometry, Formal verification · Oct 12, 2026–Nov 29, 2026**

**Model / AI:** AxiomProver

## Question

What uniform zero-free half-planes hold for Dedekind zeta functions of number fields, both unconditionally and conditionally on arithmetic-geometry conjectures?

## Additional information

The Re(s) > 1/2 result for totally real and CM fields is conditional on three substantial published arithmetic-geometry theorems assumed as unformalized axioms in the Lean code (the Yuan–Zhang averaged Colmez formula and two Brumer–Stark theorems of Dasgupta, Kakde, Silliman, and Wang). Neither Lean repository has been rebuilt for this catalogue.

## Oct 12, 2026 · Unconditional zero-free half-plane Re(s) > 31/32

**Model / AI:** AxiomProver

Dean Cureton and Jesse Thorner, working with Axiom Math's AxiomProver, released a preprint and Lean 4 formalization proving that no Dedekind zeta function of any number field has zeros with real part strictly greater than 31/32.

**Reported evidence (formal proof):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed repository metadata and summary for AxiomMath/DedekindZetaZeroFree. The Lean build was not rerun locally.

- [Lean — Lean formalization](https://github.com/AxiomMath/DedekindZetaZeroFree)

## Nov 29, 2026 · Conditional ERH for totally real and CM fields in Lean 4

**Model / AI:** AxiomProver

Axiom Math released AxiomMath/erh-totally-real, a Lean 4 formalization and preprint proving that Dedekind zeta functions of totally real and CM number fields (and norm-composed Dirichlet L-functions over them) have no zeros in Re(s) > 1/2, conditional on three axiomatized theorems from the published literature on the averaged Colmez and Brumer–Stark conjectures. The repository also includes an unconditional Mordell–Weil rank-32 certificate for an Elkies–Klagsbrun–Li curve.

**Reported evidence (conditional formal proof):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed repository documentation and explicit axiom disclosures for AxiomMath/erh-totally-real. The Lean code was not compiled locally.

- [Lean — Lean formalization and preprint](https://github.com/AxiomMath/erh-totally-real)

