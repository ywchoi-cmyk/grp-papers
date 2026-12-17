# Semantics over structure - on the importance of Grounding Concept Embeddings

- arXiv: https://arxiv.org/abs/2612.26993  (v1, submitted 2026-12-16, updated 2026-12-16)
- Authors: Davide Cavicchini, Yesun-Erdene Jargalsaikhan, Fausto Giunchiglia, Jacopo Staiano
- Categories: cs.AI
- Collected: 2026-12-18 (KST)

## Abstract

Large Language Models (LLMs) acquire world knowledge implicitly through textual patterns, resulting in latent representations that are opaque, difficult to inspect, and challenging to edit. This work investigates whether curated Knowledge Graphs (KGs) can serve as a controlled, editable semantic layer to ground these models. Using the Universal Knowledge Core (UKC), we generate Knowledge Graph Embeddings (KGEs) and test their ability to replicate the geometric structures, such as hierarchical orthogonality, found in LLM representations. To distinguish between genuine semantic alignment and mere high-dimensional artifacts, we introduce a "scrambled" version of the UKC that preserves graph statistics while destroying semantic relations. Our results demonstrate that while KGEs can successfully recreate the geometric properties of both true and scrambled worlds, the alignment between KGEs and LLM embeddings depends on the semantic integrity of the underlying graph. These findings suggest that curated knowledge bases can act as a valid semantic layer that is, by construction, inspectable and editable; a property we argue makes it a promising direction for correcting LLM representations.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Overview of the concept embedding pipeline: transforming the UKC knowledge graph into a triplet dataset, training a Knowledge Graph Embedding (KGE) model, and generating the final concept embedding space.
