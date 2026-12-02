# HELIOS: Hyperbolic Generalized Category Discovery for Remote Sensing

- arXiv: https://arxiv.org/abs/2612.00689  (v1, submitted 2026-12-02, updated 2026-12-02)
- Authors: Sadia Hussain, Vaibhav Rathore, Divyam Gupta, Saurabh Prasad, Aleksandra Pizurica, Biplab Banerjee
- Categories: cs.CV, cs.AI
- Collected: 2026-12-02 (KST)

## Abstract

Generalized Category Discovery (GCD) in remote sensing (RS) aims to classify known scene categories while clustering novel ones in partially labelled aerial imagery, where new land-use patterns continually emerge. Existing GCD methods embed features in Euclidean or spherical spaces, whose polynomial volume growth cannot accommodate the deep, exponentially branching hierarchies of RS scenes, causing visually similar categories to crowd together and novel classes to go undiscovered. We introduce HELIOS, the first hyperbolic GCD framework for remote sensing, which embeds features in a Poincar\'e ball whose exponential volume growth mirrors geographic taxonomies. Unlike prior hyperbolic GCD methods that use a single global curvature and treat all pseudo-labels equally, HELIOS introduces three components: (i) depth-adaptive per-level curvatures, learned via a Volume-Matching objective that allocates manifold capacity where the taxonomy branches most densely; (ii) evidential Busemann pseudo-labelling, which gates cluster assignments by Dirichlet uncertainty to suppress confirmation bias from ambiguous aerial categories; and (iii) Busemann ideal prototype anchoring, which assigns categories to distinct ideal boundary directions, guaranteeing angular separation between leaf classes while reserving the low-volume interior for novel classes. On AID, NWPU-RESISC45, and RSSDIVCS, HELIOS achieves state-of-the-art accuracy on both known and novel categories.

## Figure 1

![Figure 1](fig1.png)

Figure 1. Euclidean Crowding vs. Hyperbolic Discovery. (a) Flat Euclidean spaces suffer polynomial volume growth, causing visually similar RS leaf categories to crowd into overlapping re- gions and concealing novel classes. (b) HELIOS resolves this via three coupled innovations: depth-adaptive per-level curvature that aligns manifold capacity with the empirical taxonomy branching rate and an evidential Busemann pseudo-labeling that gates noisy cluster assignments by Dirichlet uncertainity.
