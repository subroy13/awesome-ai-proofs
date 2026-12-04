# Refutation of the Exponential Time Hypothesis (ETH)

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Complexity theory, Theoretical computer science, Formal verification · Oct 25, 2026–Oct 26, 2026**

**Model / AI:** OpenAI (unreleased), Claude

## Question

Does 3-SAT require worst-case deterministic time 2^(Ω(n)), as posited by Impagliazzo and Paturi's 1999 Exponential Time Hypothesis?

## Additional information

Both corporate releases are unrefereed and remain under review by external complexity-theory working groups auditing whether the formal Turing-machine and canonical-input statements match standard ETH formulations. Large asymptotic constants prevent practical SAT solver speedups, and refuting ETH does not imply P = NP.

## Oct 25, 2026 · Subexponential k-CNF counting in OpenAI math Family 378

**Model / AI:** OpenAI (unreleased)

OpenAI published a 67-page manuscript ('The Exponential Time Hypothesis is False') and Lean formalization in Family 378 of openai/math, reporting that an internal model discovered and formalized on 2026-10-16 a deterministic subexponential-time algorithm for exact counting and satisfiability of k-CNFs, refuting ETH and SETH.

**Reported evidence (result):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed Family 378 documentation and preprint metadata in openai/math. Neither the 67-page manuscript nor the Lean code was independently audited.

- [Paper — Paper](https://github.com/openai/math/blob/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf)
- [Lean — Lean formalization note](https://github.com/openai/math/blob/main/lean/docs/378.md)

## Oct 26, 2026 · Subexponential 3-SAT Turing-machine bound in anthropics/formal-math

**Model / AI:** Claude

Anthropic released 'A 2^o(n) Time Algorithm for 3-SAT' and an accompanying Lean 4 formalization in anthropics/formal-math/eth, reporting that an internal Claude research model autonomously found a deterministic Turing machine counting satisfying assignments of k-CNFs in 2^(O(min{k^2 n log log n / sqrt(log n), k m / sqrt(log m)})) steps.

**Reported evidence (result):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed repository README and formal theorem description for anthropics/formal-math/eth. The Lean build was not rerun locally.

- [Lean — Paper and Lean formalization](https://github.com/anthropics/formal-math/tree/main/eth)

