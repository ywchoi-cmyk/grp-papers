# SameAs Is Not Enough: Relational Role-Guided Message Passing for Entity Alignment Foundation Models

- arXiv: https://arxiv.org/abs/2612.21571  (v1, submitted 2026-12-14, updated 2026-12-14)
- Authors: Yuanning Cui, Zequn Sun, Wei Hu, Kexuan Xin, Yanchun Xie, Ziniu Chen, Ming Li, Daoyong Fu
- Categories: cs.CL, cs.AI
- Collected: 2026-12-15 (KST)

## Abstract

Entity alignment foundation models aim to align unseen knowledge graph (KG) pairs by using known seed alignments as anchors. However, existing anchor-conditioned models initialize active anchors uniformly, leaving their heterogeneous structural roles implicit in cross-KG reasoning. To make these roles explicit, we propose R2MP, a relational role-guided message-passing framework that uses query-conditioned role embeddings for anchor initialization and role-pair channels for cross-KG propagation. R2MP clusters all entities in each KG according to their relation-incidence patterns and summarizes each resulting role using a sparse role profile. Role guidance is incorporated at both the representation and propagation levels. At the representation level, a query-conditioned role instantiation module interprets each profile under the current relation context and produces role embeddings for anchor initialization. At the propagation level, a role-pair encoder transforms observed role correspondences into channels for cross-KG message passing. Extensive experiments on 29 EA datasets support the effectiveness and transferability of R2MP across diverse EA settings.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Conceptual illustration of role-guided anchor communication. EAFM uses uniform anchor initialization, whereas R2MP conditions anchor representations and chan- nels on relational roles. The player and stadium labels illustrate relation-incidence patterns.
