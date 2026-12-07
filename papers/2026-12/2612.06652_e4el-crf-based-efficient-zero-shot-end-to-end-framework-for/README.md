# E4EL: CRF-Based Efficient Zero-Shot End-to-End Framework for E-Commerce Entity Linking

- arXiv: https://arxiv.org/abs/2612.06652  (v1, submitted 2026-12-04, updated 2026-12-04)
- Authors: Hsiao-Ying Lu, Zeyu Wang, Zhejun Shen, Petar Ristoski
- Categories: cs.IR, cs.SI
- Collected: 2026-12-07 (KST)

## Abstract

Entity linking is a critical component of query understanding in e-commerce search. For a given user query, entity linking approaches ground mentions to catalog or Knowledge Graph entities, which are used in downstream systems for retrieval, recommendation, and relevance ranking. Prior approaches typically follow two paradigms in general. First, two-stage systems, which employ a bi-encoder to retrieve candidate entities followed by a cross-encoder for disambiguation. While these systems can perform zero-shot entity linking, their reliance on transformer backbones introduce non-trivial inference cost at e-commerce scale. Second, end-to-end generative models, which jointly detect mentions and generate corresponding entity names, but they cannot handle zero-shot entity linking for new inventory items whose names or IDs were unseen during training. To address these challenges, we present a lightweight alternative optimized for real-time e-commerce search. The framework combines a high-recall, low-latency mention and entity candidate detector with a multilayer perceptron trained using a conditional random field as the loss function for candidate disambiguation. The conditional random field refines detector predictions by modeling both mention-level and entity-level coherence, enabling context-aware resolution. Additionally, a graph neural network is trained to produce compact entity embeddings that capture the topological features of the Knowledge Graph, yielding manageable vector representations that encode coherence information. Using eBay's inventory-centric knowledge graphs, we evaluate the method against our current production baseline and show that it achieves higher F1 while maintaining low-latency inference. These results demonstrate that the proposed design enables both accurate and fast performance, making it well-suited for industrial-scale deployment in e-commerce search systems.

## Figure 1

Figure 1: 추출 실패 (PDF 참조)
