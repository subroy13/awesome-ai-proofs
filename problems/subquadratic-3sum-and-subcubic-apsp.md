# Refutation of the 3SUM, APSP, and Exact Triangle conjectures

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Theoretical computer science, Complexity theory, Graph theory, Formal verification · Oct 6, 2026**

**Model / AI:** Claude

## Question

Do integer 3SUM and All-Pairs Shortest Paths (APSP) admit truly subquadratic and truly subcubic word-RAM algorithms on polynomial-size integers?

## Additional information

Applies to the word-RAM model on polynomial-size integers. The arXiv preprint has not yet completed journal refereeing, and the Lean 4 repository was not rebuilt locally.

## Oct 6, 2026 · Truly subquadratic 3SUM and truly subcubic APSP with Lean 4 verification

**Model / AI:** Claude

Josh Alman and Virginia Vassilevska Williams proved deterministic word-RAM upper bounds of O(n^1.9992) for 3SUM and O(n^2.99942) for (min,+)-product and APSP on polynomial-size integers (along with improved bounds for Exact Triangle and Zero-Weight k-Clique), refuting the 3SUM, APSP, and Exact Triangle conjectures. The authors credit Anthropic's Claude with discovering a thin matrix-product algorithm and formalizing all main theorems in Lean 4 in anthropics/formal-math/3sum-apsp.

**Reported evidence (result):** machine-checked, self-reported.

**Source review:** 2026-12-04. Read the arXiv abstract and AI-contribution statement for arXiv:2610.06783 and repository documentation for anthropics/formal-math/3sum-apsp. The Lean code was not compiled locally.

- [Paper — Paper](https://arxiv.org/abs/2610.06783)
- [Lean — Lean formalization](https://github.com/anthropics/formal-math/tree/main/3sum-apsp)

