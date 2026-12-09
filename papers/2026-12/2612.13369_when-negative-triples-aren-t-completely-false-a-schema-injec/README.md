# When Negative Triples Aren't Completely False: A Schema Injection Approach for Link Prediction

- arXiv: https://arxiv.org/abs/2612.13369  (v1, submitted 2026-12-08, updated 2026-12-08)
- Authors: Nicolas Robert, Pierre Monnin, Catherine Faron
- Categories: cs.AI
- Collected: 2026-12-09 (KST)

## Abstract

Due to their semi-automatic construction process, Knowledge Graphs (KGs) inherently suffer from incompleteness. To tackle this issue, several approaches of link prediction have been proposed, the most promising of which are based on knowledge graph embedding models. However, the latter often disregard KG schemas, albeit containing relevant knowledge such as domain and range of relations. Recent approaches inject schema axioms into loss functions during training, but these are loss-specific. In this work, we introduce a new generic approach of schema injection in loss functions based on a share of truth granted to negative triples that are coherent with the schema. Compared with related work on realistic scenarios with incomplete schema (e.g., no domain or range for some relations), our proposal showcases significant improvements on both rank-based and semantic-based metrics.

## Figure 1

Figure 1: 추출 실패 (PDF 참조)
