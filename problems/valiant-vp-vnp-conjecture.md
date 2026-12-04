# Valiant's algebraic complexity conjecture (VP vs. VNP)

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Complexity theory, Algebra, Formal verification · Nov 23, 2026–Nov 24, 2026**

**Model / AI:** Claude, OpenAI (unreleased)

## Question

Does computing the permanent or Hamiltonian cycle polynomial require superpolynomial-size arithmetic circuits, separating Valiant's classes VP and VNP?

## Additional information

Both corporate repository releases are unrefereed; complexity-theory specialists had not yet completed human peer verification of either proof or audited whether the formal Lean circuit definitions correspond without restriction to standard algebraic complexity classes.

## Nov 23, 2026 · Superpolynomial circuit lower bounds in anthropics/formal-math

**Model / AI:** Claude

Anthropic published a roughly 70-page manuscript credited to an internal Claude model and an accompanying Lean 4 formalization in anthropics/formal-math/vp-vnp, claiming circuit lower bounds exceeding m^(c (log m)^(1/3)) gates (including approximating circuits) for the Hamiltonian cycle polynomial over every field and for the permanent outside characteristic 2, separating VP from VNP and from the border closure of VP.

**Reported evidence (result):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed repository README and theorem summary for anthropics/formal-math/vp-vnp. The 70-page paper and Lean build were not audited locally.

- [Lean — Paper and Lean formalization](https://github.com/anthropics/formal-math/tree/main/vp-vnp)
- [Code — Anthropic formal-math repository](https://github.com/anthropics/formal-math)

## Nov 24, 2026 · Separation of Valiant's hierarchy in OpenAI math Family 379

**Model / AI:** OpenAI (unreleased)

OpenAI released 'Paths, trees and grids separate Valiant's hierarchy' (together with 'Circuit lower bounds for Hamiltonian cycle and the permanent') in Family 379 of openai/math, subsuming an internal November 6 result claiming VP != VNP via Euclidean geometry in the asymptotic spectrum of tensors, with partial Lean formalizations.

**Reported evidence (result):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed OpenAI math repository history and Family 379 documentation. Neither the manuscript nor the Lean development was independently checked.

- [Paper — Paper](https://github.com/openai/math/blob/main/preprints/Paths-trees-and-grids-separate-Valiants-hierarchy-November-24-2026/paper.pdf)
- [Lean — Lean formalization note](https://github.com/openai/math/blob/main/lean/docs/379.md)

