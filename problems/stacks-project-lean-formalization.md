# Stacks Project algebraic geometry corpus in Lean 4

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Algebraic geometry, Algebra, Formal verification · Nov 4, 2026–Dec 2026**

**Model / AI:** AxiomProver, GPT-6 Astra

## Question

Can the Stacks Project algebraic geometry reference be formalized in Lean 4 with faithful correspondence to its prose definitions and theorems?

## Additional information

Formalizes existing reference material rather than proving open conjectures. Most of the 16-million-line corpus resides in an unreviewed autonomous tier (StacksFrontier), and an external audit reported definition, statement, and proof-method discrepancies across sampled chapters.

## Nov 4, 2026 · 16-million-line two-tier Lean 4 formalization

**Model / AI:** AxiomProver

Axiom Math released AxiomMath/Stacks, a roughly 16-million-line Lean 4 formalization of the Stacks Project split between a smaller human-reviewed tier (StacksCore) and a larger autonomous AI-generated tier (StacksFrontier) produced by directed AxiomProver agent swarms.

**Reported evidence (formal proof):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed repository structure and tier disclosures for AxiomMath/Stacks. The Lean codebase was not compiled locally.

- [Lean — Lean formalization](https://github.com/AxiomMath/Stacks)

## Dec 2026 · HumanLean code-claim mismatch audit across five chapters

**Model / AI:** GPT-6 Astra

Yuhao Mao, Chenhao Sun, Yani Zhang, and Martin Vechev (ETH Zurich) audited five chapters of AxiomMath/Stacks using the HumanLean verification pipeline and reported 94 definitions and results with substantive discrepancies relative to the prose source, consisting of 6 definition mismatches, 1 statement mismatch, and 88 proof-method replacements.

**Reported evidence (audit):** disputed.

**Source review:** 2026-12-04. Reviewed published HumanLean audit statistics on AxiomMath/Stacks.

- [Context — HumanLean audit project](https://humanlean.ai)

