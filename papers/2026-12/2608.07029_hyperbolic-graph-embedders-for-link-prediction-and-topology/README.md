# Hyperbolic Graph Embedders for Link Prediction and Topology Reconstruction

- arXiv: https://arxiv.org/abs/2608.07029  (v1, submitted 2026-12-01, updated 2026-12-01)
- Authors: Robert Jankowski, Maksim Kitsak, Dorota Celi\'nska-Kopczy\'nska
- Categories: cs.LG, cs.SI, physics.soc-ph
- Collected: 2026-12-01 (KST)

## Abstract

Hyperbolic embeddings provide compact geometric representations of complex networks in hyperbolic spaces, but systematic comparisons of methods developed in machine learning, network science, and algorithmics remain rare. We benchmark 13 unsupervised hyperbolic graph embedders under a unified protocol for link prediction and topology reconstruction on synthetic and empirical networks. The protocol captures both missing-link recovery and the preservation of local and global network structure. Maximum-likelihood and representation-learning-based approaches, including hybrid variants, achieve the strongest overall performance, although no method dominates across all tasks and structural regimes. Performance is more strongly associated with embedding paradigm than with disciplinary origin. We show that the relative performance of embedding approaches varies across network regimes, highlighting that method selection depends on both the downstream task and the structure of the input network.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Schematic view of the benchmarking pipeline. (a) We start from an input network G = (V, E). (b) For the link prediction task, we randomly remove a fraction of edges, obtaining a training network Gtrain and a held-out test set Etest. (c) We then embed Gtrain in hyperbolic space using different embedders. (d) Using the inferred node coordinates, candidate missing links are ranked by hyperbolic distance and evaluated against Etest using link-prediction metrics. (e) For topology reconstruction, we embed the input network directly and (f) use the inferred coordinates and parameters R and T to generate synthetic networks. (g) Finally, we compare their local and global structural properties with those of the input network.
