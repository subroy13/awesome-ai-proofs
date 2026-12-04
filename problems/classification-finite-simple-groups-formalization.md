# Classification of Finite Simple Groups (CFSG), Lean 4 formalization

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Group theory, Algebra, Formal verification · Oct 26, 2026**

**Model / AI:** AxiomProver

## Question

Can the Classification of Finite Simple Groups be formalized completely without sorry in Lean 4 using only standard axioms?

## Additional information

Formalizes an established classification theorem rather than discovering a new theorem. Independent human audit of top-level definition fidelity across the 43.1-million-line codebase had not yet concluded at release.

## Oct 26, 2026 · 43-million-line Lean 4 formalization with AxiomProver

**Model / AI:** AxiomProver

Axiom Math released AxiomMath/CFSG, a roughly 43.1-million-line sorry-free Lean 4 formalization of the Classification of Finite Simple Groups relying only on Lean's three standard axioms, produced over 24 days by human-directed AxiomProver agent swarms. During formalization, the workflow identified 34 local gaps and typographical errors in the classical literature, including a closure-assertion counterexample repaired in John Walter's 1986 Unbalanced Group Theorem argument.

**Reported evidence (formal proof):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed repository announcement, axiom footprint statement, and deviation notes for AxiomMath/CFSG. The 43.1-million-line repository was not compiled locally.

- [Lean — Lean formalization](https://github.com/AxiomMath/CFSG)

