# Multiplication complexity of division-free cubic and quartic univariate resultants

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Algebra, Theoretical computer science, Formal verification · Dec 17, 2026**

**Model / AI:** Gemini 4 Carbon, GPT-6.3 Astra, Claude Opus 5.5, Hermes 4, Qwen4

## Question

Can the monic cubic resultant Res(3,3) and monic quartic resultant Res(4,4) be evaluated over an arbitrary commutative ring using fewer non-scalar multiplications than classical Sylvester and direct Bezoutian determinant formulas?

## Additional information

Unrefereed arXiv preprint (arXiv:2612.29654) and accompanying repository (ProjectDXAI/math). The zero-import Lean 4.37.1 files lean_bundle/companions/Resultant.lean and lean_bundle/plucker_channels/PluckerQuarticAndDicksonChannels.lean verify the algebraic polynomial identities over arbitrary commutative rings with an empty axiom footprint, while general lower-bound optimality outside exhaustive F_2 wire-reuse search remains open and independent third-party review of the exposition is pending.

## Dec 17, 2026 · 12-multiplication Res(3,3) and 26-multiplication Res(4,4) circuits in zero-import Lean 4

**Model / AI:** Gemini 4 Carbon, GPT-6.3 Astra, Claude Opus 5.5, Hermes 4, Qwen4

T.J. Barton (DX Research Group) reported division-free straight-line programs evaluating the monic cubic resultant Res(3,3) in 12 multiplications (and 9 AND gates over F_2) and the monic quartic resultant Res(4,4) in 26 multiplications (30 for Res(5,4)) via compound Plucker contraction over any commutative ring. According to the companion systems paper on Amnesic Orchestration (arXiv:2612.29781), multi-model AI agents proposed and searched algebraic circuit factorizations under human problem formulation, and the resulting polynomial identities were formalized in zero-import Lean 4.37.1 and checked across four independent Lean type checkers.

**Reported evidence (formal proof):** machine-checked, self-reported.

**Source review:** 2026-12-23. Read arXiv:2612.29654, arXiv:2612.29781, and ProjectDXAI/math commit acf3cc8. Replayed the standalone zero-import Lean 4.37.1 modules lean_bundle/companions/Resultant.lean and lean_bundle/plucker_channels/PluckerQuarticAndDicksonChannels.lean locally with bare lean v4.37.1 and Python certificate scripts.

- [Paper — arXiv preprint (arXiv:2612.29654)](https://arxiv.org/abs/2612.29654)
- [Lean — Lean 4 resultant formalization](https://github.com/ProjectDXAI/math/blob/main/lean_bundle/companions/Resultant.lean)
- [Context — Amnesic Orchestration systems preprint (arXiv:2612.29781)](https://arxiv.org/abs/2612.29781)
- [Code — ProjectDXAI/math repository](https://github.com/ProjectDXAI/math)

