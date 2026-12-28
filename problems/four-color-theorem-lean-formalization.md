# Four Color Theorem, AI-assisted Lean 4 formalizations

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Graph theory, Combinatorics, Formal verification · Sep 16, 2026–Dec 5, 2026**

**Model / AI:** Claude Fable 5.1, Claude Opus 5, Claude Opus 5.5, Gemini 4 Carbon, Gemini 4 Hydrogen

## Question

Can the Combinatorial and Topological R^2 Four Color Theorems be formalized completely without sorry or native_decide in Lean 4 using only standard axioms?

## Additional information

Formalizes a known theorem (Appel and Haken 1976; Robertson, Sanders, Seymour and Thomas 1997; Gonthier 2005) rather than proving an open conjecture. While Palomar mechanically replays the Barish and Wang proofs in Lean and nanoda against their Challenge.lean specifications, independent human specialist review of the top-level specification files and repositories has not been recorded for this catalogue.

## Sep 16, 2026 · Mathlib-based Coq port with external certificate generation (corun1024/4ct)

**Model / AI:** Claude Fable 5.1, Claude Opus 5

Chris Emery released corun1024/4ct, a Lean 4 port of Gonthier and Werner's Coq proof atop Mathlib proving FourColor.fourColorTheorem from a 195-line statement file with C and Python certificate generation scripts checked by the Lean kernel without sorry or native_decide.

**Reported evidence (formal proof):** machine-checked, self-reported.

**Source review:** Pending. Source review pending. Submitted by Harry Wang (Harry-Tech-Guide).

- [Lean — Lean formalization (corun1024/4ct)](https://github.com/corun1024/4ct)

## Sep 27, 2026 · Palomar-registered Mathlib-based Coq port (PALOMAR-2026-09-27-000005)

**Model / AI:** Claude Opus 5.5

Robert D. Barish released RBarish-UTokyo/FourColorTheorem-Lean4 and registered PALOMAR-2026-09-27-000005 (commit 20fa34599f5189dd569d96dd22f306c94ab1c446), porting Gonthier's Coq proof atop Mathlib against a 220-line Challenge.lean for FourColor.RealPlane.four_color with in-Lean reducibility evaluation and zero native_decide.

**Reported evidence (formal proof):** machine-checked, self-reported.

**Source review:** Pending. Source review pending. Submitted by Harry Wang (Harry-Tech-Guide).

- [Formal proof — Palomar Registry (PALOMAR-2026-09-27-000005)](https://palomar-registry.org/entry?id=PALOMAR-2026-09-27-000005&version=1)
- [Lean — Lean formalization (FourColorTheorem-Lean4)](https://github.com/RBarish-UTokyo/FourColorTheorem-Lean4)

## Dec 5, 2026 · Zero-Mathlib (prelude-only) Combinatorial and Infinite R^2 Lean 4 formalization (PALOMAR-2026-11-20-000011 v1 & v2)

**Model / AI:** Gemini 4 Carbon, Gemini 4 Hydrogen

Harry Wang released Harry-Tech-Guide/Lean-4-Four-Color-Theorem-Formalization (163,584 lines across 326 files in Lean v4.35.0, archived at Zenodo 10.5281/zenodo.25704051 and registered on Palomar as PALOMAR-2026-11-20-000011 v1 at commit 5827daedcf71c0f9992a29fda7ecb4c588d3a6b2 and v2 at commit 327e1af57ab89eb66432603447fcb4b0fad74d18). Built de novo on Lean 4's prelude with zero external packages (0 Mathlib), zero native_decide, and only [propext, Classical.choice, Quot.sound] under human direction with Google Antigravity, it proves both Solution.four_color_theorem over finite orientable hypermaps (certifying all 633 RSST configurations in-kernel via 3^(r-2)-bit GMP Nat CPS bitsets) and Solution.four_color_real_plane over open connected maps on Dedekind-cut Spec.Real x Spec.Real (including unbounded and countably infinite maps via Konig compactness) against a 288-line zero-import Challenge.lean, verified independently by Lean's default kernel and nanoda.

**Reported evidence (formal proof):** machine-checked, self-reported.

**Source review:** Pending. Source review pending. Submitted by the formalization author, Harry Wang (Harry-Tech-Guide).

- [Formal proof — Palomar Registry v2 (PALOMAR-2026-11-20-000011)](https://palomar-registry.org/entry?id=PALOMAR-2026-11-20-000011&version=2)
- [Lean — Lean formalization (zero-Mathlib)](https://github.com/Harry-Tech-Guide/Lean-4-Four-Color-Theorem-Formalization)
- [Code — Zenodo archive (v2.0.0)](https://doi.org/10.5281/zenodo.25704051)

