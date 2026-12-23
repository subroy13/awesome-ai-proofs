# Sub-meet-in-the-middle modular subset-sum across all densities

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Theoretical computer science, Combinatorics, Number theory, Formal verification · Dec 17, 2026**

**Model / AI:** Gemini 4 Carbon, GPT-6.3 Astra, Claude Opus 5.5, Hermes 4, Qwen4

## Question

Can random modular subset-sum instances be solved uniformly in O(2^(c*n)) time with c < 0.50 across all positive densities rho in (0, infinity), closing the unit-density crossover around rho = 1?

## Additional information

Unrefereed arXiv preprint (arXiv:2612.29654). The standalone zero-import Lean 4.37.1 module lean_bundle/companions/Round71.lean checks the discrete cyclic-arc geometry and deterministic exponent inequalities with zero axioms, whereas average-case heuristic runtime across random modular subset-sum instances depends on the distributional assumptions stated in Section 3 of the preprint and awaits peer review.

## Dec 17, 2026 · Depth-3 cyclic-arc Voronoi schedule below 2^(0.3400 n) across all densities

**Model / AI:** Gemini 4 Carbon, GPT-6.3 Astra, Claude Opus 5.5, Hermes 4, Qwen4

T.J. Barton (DX Research Group) introduced a depth-3 eight-arm cyclic-arc Voronoi representation schedule for modular subset-sum achieving heuristic time below 2^(0.3400 n) and space below 2^(0.2500 n) uniformly across all densities rho in (0, infinity). Multi-model agent runs orchestrated via Amnesic Orchestration explored representation schedules and formal proof obligations under human mathematical direction, producing zero-import Lean 4.37.1 proofs of the finite cyclic-arc covering bounds in lean_bundle/companions/Round71.lean.

**Reported evidence (result):** machine-checked, self-reported.

**Source review:** 2026-12-23. Read Section 3 of arXiv:2612.29654 and replayed lean_bundle/companions/Round71.lean and verifiers/verify_flagship_certificates.py locally from ProjectDXAI/math commit acf3cc8.

- [Paper — arXiv preprint (arXiv:2612.29654)](https://arxiv.org/abs/2612.29654)
- [Lean — Lean 4 cyclic-arc formalization](https://github.com/ProjectDXAI/math/blob/main/lean_bundle/companions/Round71.lean)
- [Code — ProjectDXAI/math repository](https://github.com/ProjectDXAI/math)

