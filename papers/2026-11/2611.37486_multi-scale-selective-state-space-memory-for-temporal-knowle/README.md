# Multi-Scale Selective State-Space Memory for Temporal Knowledge Graph Extrapolation

- arXiv: https://arxiv.org/abs/2611.37486  (v1, submitted 2026-11-27, updated 2026-11-27)
- Authors: Xitong Xu, Pingyang Huang, Yuqian Gao, Siyuan Li
- Categories: cs.CL
- Collected: 2026-12-01 (KST)

## Abstract

Temporal knowledge graph (TKG) extrapolation forecasts future facts from strictly causal histories, where predictive cues span conflicting timescales: acute recent triggers, durable long-range regimes, and repeated subject-relation habits. Existing methods typically flatten history into a single temporal resolution and aggregate or copy past events passively, diluting immediate shifts with stale noise, truncating long-range regularities, or degrading sharply on novel entities. We propose MS3M (Multi-Scale Selective State-Space Memory), which reframes TKG extrapolation as multi-resolution selective memory consolidation paired with recurrence-calibrated open-space forecasting. MS3M first constructs a causal multi-scale pyramid via parameter-free, mask-aware coarsening to separate event-level triggers from coarse behavioral trajectories. Within each scale, an input-dependent diagonal selective state-space recurrence governs memory retention, writing, and readout exposure in strictly linear $O(dL)$ time, avoiding nonlinear RNN hidden-state coupling. Finally, query-conditioned attention retrieves multi-scale memory for full-entity generation, softly calibrated by a frequency- and recency-aware recurrence branch via a supervised adaptive gate. Across six benchmarks, MS3M leads Hits@1 on all six datasets and MRR on five (up to +6.53 Hits@1 on WIKI, +5.67 MRR on YAGO), with up to +32.1% relative MRR gains on novel entities.

## Figure 1

![Figure 1](fig1.png)

Fig. 1. Conceptual contrast between single-scale aggregation and MS3M. Flattening causal history into one resolution dilutes acute triggers and entangles long-range regularities with noise. MS3M organizes the same causal stream into multi-scale selective state-space memories and retrieves query-relevant evidence for both recurrent and novel-entity forecasting.
