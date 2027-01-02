# Can a vertex set decide every orientation of a given graph tangle? (LPBench P066)

[← Problems](../README.md) · [Definitions and documentation](../docs/visualizations.md)

**Research · Graph theory · Dec 31, 2026**

**Model / AI:** GPT-6.3 Astra

## Question

In a finite simple graph, a tangle of order k chooses one orientation (A, B) of each separation of order below k. No three chosen small sides A, with repetitions allowed, induce subgraphs whose union covers the graph. Must there be a single vertex set X with |X ∩ B| > |X ∩ A| for every (A, B) in the tangle?

## Additional information

The local checks cover the full theorem P066_disprove in proof-kits/p066/Submission/P066_DISPROVE.lean at TheoremOS revision b98fcaa0a6443cb14f39e2231000e44550f72a5b. The reported axioms are propext, Classical.choice and Quot.sound. Independent review of correspondence with the original question is pending.

## Dec 31, 2026 · Lean counterexample to the vertex-set decider conjecture

**Model / AI:** GPT-6.3 Astra

TheoremOS reports that GPT-6.3 Astra generated a Lean proof on 18 December 2026. The construction defeats each candidate X by finding a separation where the chosen side ties or loses. A counting argument groups six tests so that auxiliary vertices cannot give a positive total advantage. The team restored the benchmark import and ran QEDRank locally with Lean 4.34.1. Both the proof check and the comparator against LPBench revision 936e0c03280192c57d6ece614363eb6987470efb passed according to the published record.

**Reported evidence (counterexample):** machine-checked, self-reported.

**Source review:** Pending. Catalogue review pending. The contributor has not independently rebuilt the proof or audited the statement for this entry.

- [Paper — Original question by Diestel, Hundertmark and Lemanczyk (Section 7)](https://arxiv.org/abs/1110.6207)
- [Context — Public report](https://github.com/HuggingMath/theorem-os-harness/discussions/178)
- [Lean — LPBench statement](https://github.com/lp-bench/lp-bench/blob/936e0c03280192c57d6ece614363eb6987470efb/ProofBench/PROBLEMS/P066/P066_DISPROVE.lean)
- [Lean — Lean proof](https://github.com/HuggingMath/TheoremOS/blob/b98fcaa0a6443cb14f39e2231000e44550f72a5b/proof-kits/p066/Submission/P066_DISPROVE.lean#L15)
- [Context — Local QEDRank record](https://github.com/HuggingMath/TheoremOS/blob/b98fcaa0a6443cb14f39e2231000e44550f72a5b/proof-kits/p066/P066-verification.json)
- [Context — Three-page guide to the construction](https://theoremos.huggingmath.com/proof-kits/p066/P066-note.pdf)

