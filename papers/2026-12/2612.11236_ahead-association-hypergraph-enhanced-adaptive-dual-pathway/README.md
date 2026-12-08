# AHEAD: Association Hypergraph Enhanced Adaptive Dual-pathway Reasoning for Temporal Knowledge Graph Extrapolation

- arXiv: https://arxiv.org/abs/2612.11236  (v1, submitted 2026-12-07, updated 2026-12-07)
- Authors: Wenlong Liu, Boyan Liu, Shiqi Fan, Wen Hua
- Categories: cs.AI
- Collected: 2026-12-08 (KST)

## Abstract

Temporal knowledge graph extrapolation predicts future events from historical snapshots. Existing methods rely on direct historical evidence under the query pattern, overlooking associative signals from semantically or behaviorally related relations that can also reveal latent tendencies, especially when direct historical context is limited. To exploit such associative evidence, we propose AHEAD, an Association Hypergraph Enhanced Adaptive Dual-pathway model for TKG extrapolation. AHEAD encodes recent entity-level behavioral profiles via a Local-context Encoder and aggregates full history evidence via a Global-context Encoder. An Association Hypergraph enhances the Global-context Encoder with subject-aware supplementary events and hypergraph-guided attention biases to calibrate their contributions. A Distillation-driven Hypergraph Updater further keeps the association structure adaptive by feeding reliable local relation co-occurrence signals back to continuously update the hypergraph. Experiments on three ICEWS benchmarks show that AHEAD consistently outperforms competitive baselines.

## Figure 1

![Figure 1](fig1.png)

Fig. 1: An illustration of AHEAD model architecture
