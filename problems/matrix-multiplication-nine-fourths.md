# Asymptotic matrix multiplication exponent and the 9/4 bound

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Complexity theory, Algebra, Formal verification · Oct 6, 2026–Nov 24, 2026**

**Model / AI:** OpenAI (unreleased), GPT-6 Astra, Claude Fable 5.1, Meta Muse Spark

## Question

What upper and lower bounds hold for the asymptotic exponent ω of square matrix multiplication, and can ω = 9/4 be established and formalized in Lean?

## Additional information

OpenAI's October and November 2026 repository artifacts and the external LeanMMBound development have not been journal-refereed, and none of the Lean builds were independently recompiled for this catalogue.

## Oct 6, 2026 · Lean formalization in OpenAI math repository (Result 107)

**Model / AI:** OpenAI (unreleased)

OpenAI's internal frontier model proved and formalized in Lean the main result of 'An Upper Bound of 9/4 for the Matrix Multiplication Exponent'. We prove that the exponent of matrix multiplication over the complex numbers is at most 9/4.

**Reported evidence (formal proof):** machine-checked, self-reported.

**Source review:** 2026-10-08. Cataloged from OpenAI's formalization.yaml (Family 107). The Lean development was not rebuilt locally.

- [Paper — Paper](https://github.com/openai/math/blob/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026/paper.pdf)
- [Lean — Lean formalization note](https://github.com/openai/math/blob/main/lean/docs/107.md)
- [Code — OpenAI math repository](https://github.com/openai/math)

## Oct 7, 2026 · Machine-checked bound ω < 2.3710449 over every commutative ring

**Model / AI:** GPT-6 Astra, Claude Fable 5.1, Meta Muse Spark

Oliver Proudfoot and Andrew Perrault (LeanMMBound) used frontier AI models to establish and formally verify in Lean 4 an asymptotic matrix multiplication exponent bound ω < 2.3710449 valid over every commutative ring.

**Reported evidence (formal proof):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed repository and registry summaries for olliepro/LeanMMBound. The Lean 4 build was not rerun locally.

- [Lean — LeanMMBound repository](https://github.com/olliepro/LeanMMBound)

## Nov 24, 2026 · Matching lower bound claiming ω = 9/4 over every field (Result 379)

**Model / AI:** OpenAI (unreleased)

In Family 379 of openai/math ('The matrix multiplication exponent is nine fourths'), OpenAI's internal frontier model claimed an arithmetic-circuit lower bound matching its 9/4 upper bound to conclude ω = 9/4 over every field, accompanied by partial Lean formalizations in the repository.

**Reported evidence (result):** machine-checked, self-reported.

**Source review:** 2026-12-04. Reviewed OpenAI math repository history and Family 379 documentation. Neither the tensor-geometry lower bound nor the Lean files were audited locally.

- [Paper — Paper](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf)
- [Lean — Lean formalization note](https://github.com/openai/math/blob/main/lean/docs/379.md)

