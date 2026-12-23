# CoverKG: Coverage and Compactness Dual Rewards for Knowledge Graph Extraction

- arXiv: https://arxiv.org/abs/2612.36662  (v1, submitted 2026-12-22, updated 2026-12-22)
- Authors: Wenzhuo Fan, Xintong Li, Yaoze Zhang, Qinyuan Qin, Gaopeng Wang, Yao Zhu, Botian Shi, Chunlong Huang, Pinlong Cai
- Categories: cs.AI
- Collected: 2026-12-24 (KST)

## Abstract

Knowledge-graph-based retrieval-augmented generation relies on an LLM extractor to build a graph index, the quality of which directly governs retrieval effectiveness and storage efficiency. Yet existing methods supervise the extractor only through downstream QA accuracy. This sparse, end-to-end signal cannot diagnose whether failures arise from insufficient semantic coverage or from redundant extractions that introduce noise into retrieval.We introduce CoverKG, a framework that characterizes index quality through two complementary objectives, namely coverage and compactness, and converts this characterization into a construction-time training signal that can be computed for every source chunk and used to optimize the extractor with reinforcement learning.Coverage aligns the source sentences with the extracted graph elements to pinpoint missing semantics at the sentence level. Compactness evaluates each element's marginal contribution relative to the other elements in the same extraction, directly penalizing redundancy. A composite reward balancing both objectives drives policy optimization. The framework is readily applicable to the graph construction stage of various graph-based RAG systems.Experiments across multiple graph-based RAG pipelines and QA benchmarks show that, even under the same downstream evaluation protocol as prior work, extractors trained with CoverKG consistently achieve higher accuracy with more compact graph indices, demonstrating that per-chunk, dual-objective supervision at index construction time yields both more effective retrieval and more efficient storage.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Comparison of knowledge graph extraction paradigms. NaiveKG methods suffer from either omission (A) or redundancy (B), whereas CoverKG jointly attains high semantic coverage and compactness.
