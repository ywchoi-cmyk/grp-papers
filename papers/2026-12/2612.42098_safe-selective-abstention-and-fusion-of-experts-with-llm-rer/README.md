# SAFE: Selective Abstention and Fusion of Experts with LLM Reranking for Knowledge Graph Completion

- arXiv: https://arxiv.org/abs/2612.42098  (v1, submitted 2026-12-25, updated 2026-12-25)
- Authors: Rui Yang, Shishi Tang, Zhipeng He, Yuxuan Li, Mengling Feng, Jianping Man, Yi Zhou
- Categories: cs.CL
- Collected: 2026-12-29 (KST)

## Abstract

Knowledge graph completion (KGC) models provide complementary structural and semantic evidence, yet their relative performance varies across datasets, relations, and prediction directions. \rev{Large language model (LLM) reranking is a double-edged sword, promoting a buried correct answer on some queries and overwriting an already-correct top-ranked entity on others.} We propose SAFE (Selective Abstention and Fusion of Experts), a two-level information-fusion framework. At the score level, Relation-Adaptive Dynamic Fusion (RADF) combines heterogeneous experts using relation- and direction-specific statistics without training a gating network, producing a reliable base ranking. At the decision level, a selectively fine-tuned reranker either promotes one listed candidate to rank one or returns an abstention token, leaving the fused ranking unchanged. Training targets are determined by whether the gold entity is present in the candidate pool, rather than by the model's assessment of its own correctness. On WN18RR and FB15k-237, SAFE increases Hits@1 from 65.00 to 69.48 and from 35.95 to 42.17, surpassing recent candidate-constrained reranking methods on all shared metrics, with the same positive trend on YAGO3-10. These results indicate that conditioning abstention supervision on evidence availability is a practical and safe route to incorporating LLM semantic evidence into candidate ranking.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Per-query reranking outcomes relative to RADF on WN18RR and FB15k-237 using the same 9B backbone. (a) Selective supervised fine-tuning yields more rescues than victims, producing positive net gains on both datasets. (b) Zero-shot reranking yields more victims than rescues, producing negative net gains on both datasets. Bars show the share of test queries in each outcome category. Net gain equals rescues minus victims, reported as query counts and Hits@1 changes in percentage points.
