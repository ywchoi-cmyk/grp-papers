# Rethinking Tabular Foundation Models for Decision Making with Enterprise Data: Ontology Renormalization for Transferable Representations

- arXiv: https://arxiv.org/abs/2612.11450  (v1, submitted 2026-12-07, updated 2026-12-07)
- Authors: Joongyeub Yeo, Christopher T. Symons
- Categories: cs.LG, cs.AI
- Collected: 2026-12-08 (KST)

## Abstract

The next frontier for enterprise AI will include the development of flexible, pervasive systems that can take enterprise-level objectives and automate decision-making in a manner that optimizes for them. Building such systems at scale requires foundation models specifically designed for enterprise data, yet private enterprise tables are generally not accessible as training data for general-purpose foundation models. Moreover, enterprise tables are fragmented across clients, campaigns, and operational units, with heterogeneous and often non-overlapping schemas. We address this challenge through ontology renormalization; rather than forcing heterogeneous schemas into a shared feature vocabulary, we map each row into a fixed set of G persistent, objective-aligned groups. We pretrain a tabular backbone with self-supervised grouped tabular JEPA (GT-JEPA). We study this framework in healthcare engagement, where new programs frequently face severe cold-start and sparse feedback. On proprietary program tables, leave-one-program-out evaluation with a frozen backbone and label-only holdout shows that GT-JEPA improves engagement-propensity ranking relative to the same grouped encoder without SSL. This suggests that the learned representation can transfer across programs, even when their data schemas differ and they come from several clients, and that downstream decision-making can be effectively supported from the shared backbone.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Ontology-aligned GT-JEPA pipeline. Heterogeneous columns (colors = ontology mem- bership) are pooled into shared group embeddings, W. GT-JEPA pretrains by predicting EMA target group latents from a corrupted context. The encoder is then frozen; h = vec(W) feeds downstream decision heads.
