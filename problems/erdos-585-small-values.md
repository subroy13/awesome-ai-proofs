# Edge-disjoint cycles on the same vertex set: exact values for n = 11..14 (Erdős #585, OEIS A402994)

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Graph theory, Combinatorics · Dec 1, 2026**

**Model / AI:** Not specified

## Question

What is the maximum number of edges a(n) of an n-vertex graph containing no two edge-disjoint cycles on the same vertex set? (Erdős Problem

## Additional information

Determines only finite values a(11) = 31, a(12) = 36, a(13) = 39, a(14) = 44 (a(1..10) were previously known; OEIS A402994 lists a(1..14), and later terms for n >= 15 were subsequently reported by other contributors outside this preprint) and explicit lower-bound constructions; does not improve asymptotic bounds or solve Erdős

## Dec 1, 2026 · Exact values a(11..14) = 31, 36, 39, 44 and explicit lower-bound families (Erdős #585)

**Model / AI:** Not specified

Partial computational result (not a solution to the open asymptotic problem). Alp Albayrak initiated, directed, and supervised an AI-assisted workflow, made release decisions, and takes responsibility for the content; LLM-based agents contributed substantially to searching for constructions and arguments, writing and running solver and verification programs, and drafting the note (specific model names are not itemized in the preprint). Establishes a(11) = 31, a(12) = 36, a(13) = 39, a(14) = 44 (recorded in OEIS A402994), 48 <= a(15) <= 49, and explicit lower-bound families including a 4.5n - 11.5 construction for n = 3 mod 10, n >= 73 (v1.1, 2026-12-02). Lower-bound witnesses can be checked via papers/e585/scripts/verify_witnesses.py (commit 696bd16addadc0d85a51041446977dca02375fe0) with nauty-labelg (from nauty), SciPy HiGHS, and OR-Tools CP-SAT; no independent human referee has audited the preprint.

**Reported evidence (result):** self-reported.

**Source review:** Pending. Source review pending. Submitted by alpalbayrak91-boop.

- [Paper — Preprint v1.1 (Zenodo)](https://doi.org/10.5281/zenodo.24736092)
- [Code — Code and witness verifier (commit 696bd16a)](https://github.com/alpalbayrak91-boop/erdos-kucuk-degerler/tree/696bd16addadc0d85a51041446977dca02375fe0/papers/e585)
- [Context — OEIS A402994](https://oeis.org/A402994)
- [Context — Erdős Problem](https://www.erdosproblems.com/585)

