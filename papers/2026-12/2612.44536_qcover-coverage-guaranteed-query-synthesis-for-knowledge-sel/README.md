# QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement

- arXiv: https://arxiv.org/abs/2612.44536  (v1, submitted 2026-12-28, updated 2026-12-28)
- Authors: Yang Wei, Haoyu Huang, Yisen Gao, Jiaxin Bai, Yangqiu Song
- Categories: cs.CL, cs.AI
- Collected: 2026-12-30 (KST)

## Abstract

Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented generation and agent memory. Yet LLM-constructed KBs contain defects such as missing and incorrect facts, which persist and degrade downstream performance. Source-checking refiners do little for downstream use, while those that target downstream use depend on external queries, which are scarce, cover only part of the KB, and are seldom written to expose its defects. We study knowledge self-improvement, where a deployed KB improves using only itself and its corpus, and present QCover, which refines a KB with synthesized queries. QCover has three components: (1) a coverage-guaranteed partition that exploits the near-tree structure of LLM-extracted KBs to divide a KB into regions that fit one LLM call, with a two-sided bound on their coverage, (2) defect-oriented query synthesis that targets possibly missing or incorrect facts in each region, and (3) region-batched refinement that processes all queries of a region in one call, so refinement takes one batch per region. Experiments on four benchmarks with four retrievers show that QCover consistently improves downstream performance and outperforms strong baselines on questions unseen during refinement, while using no benchmark questions for refinement.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Existing refiners vs. QCover. (a) Existing refiners rely on external queries, which reach only part of the KB. (b) QCover synthesizes queries from the KB and its corpus, each targeting a possibly missing or incorrect fact, and its partition covers over 97% of the facts of the KB.
