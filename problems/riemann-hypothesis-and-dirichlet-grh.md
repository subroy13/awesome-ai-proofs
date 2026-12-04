# Riemann Hypothesis and Generalized Riemann Hypothesis for Dirichlet L-functions

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Number theory, Complex analysis, Formal verification · Nov 20, 2026–Nov 25, 2026**

**Model / AI:** Claude, Not specified

## Question

Do all nontrivial zeros of the Riemann zeta function and of Dirichlet L-functions have real part equal to 1/2?

## Additional information

Independent Lean kernels verified logical validity relative to Lean's standard axioms and Mathlib definitions, but traditional human-readable exposition, specialist digestion of the 300,000-to-17,000,000-line formal derivations, and journal peer review remain ongoing.

## Nov 20, 2026 · 17-million-line Lean 4 proof release with Claude

**Model / AI:** Claude

Levent Alpöge released a Lean 4 formalization spanning roughly 17 million lines across more than 175,000 files built on Mathlib, developed with an internal version of Anthropic's Claude, proving the classical Riemann Hypothesis and the Generalized Riemann Hypothesis for Dirichlet L-functions.

**Reported evidence (formal proof):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed Alpöge's release note and community repository documentation; the 17-million-line archive was not compiled locally.

- [Paper — Author release note](https://alpo.ge/remark.pdf)
- [Lean — Community Lean repository](https://github.com/leanprover-community/riemann-hypothesis)

## Nov 21, 2026 · Independent kernel verification by Lean FRO and Mathlib Initiative

**Model / AI:** Not specified

The Lean Focused Research Organization (Lean FRO) and the Mathlib Initiative issued a joint statement reporting that independent kernel replay compiled and verified the formal deduction against Lean's foundational axioms and Mathlib's definitions, while noting that human mathematical comprehension of the machine-scale derivation remains separate ongoing work.

**Reported evidence (audit):** verified, machine-checked.

**Source review:** 2026-12-04. Reviewed the joint Lean FRO and Mathlib Initiative verification statement.

- [Context — Lean FRO and Mathlib Initiative statement](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)

## Nov 25, 2026 · Condensed 300,000-line Lean 4 refactoring

**Model / AI:** Claude

Luke Sernau published a condensed and restructured Lean 4 version of the Generalized Riemann Hypothesis proof in lsernau/grh-lean, reducing the formalization from roughly 17 million lines to approximately 300,000 lines.

**Reported evidence (formal proof):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed repository metadata for lsernau/grh-lean; the Lean codebase was not compiled locally.

- [Lean — Condensed Lean formalization](https://github.com/lsernau/grh-lean)

