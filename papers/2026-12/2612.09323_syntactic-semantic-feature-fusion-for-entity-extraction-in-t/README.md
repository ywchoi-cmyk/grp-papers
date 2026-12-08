# Syntactic-Semantic Feature Fusion for Entity Extraction in Tunnel Specification Knowledge Graph Construction

- arXiv: https://arxiv.org/abs/2612.09323  (v1, submitted 2026-12-06, updated 2026-12-06)
- Authors: Yafei Sun, Xuesong Shen, Sisi Zlatanova, Khalegh Barati, Milad Mousavi, James Linke
- Categories: cs.CL, cs.IR
- Collected: 2026-12-08 (KST)

## Abstract

Tunnel specifications contain dense technical knowledge governing infrastructure design and maintenance, yet this knowledge remains largely trapped in unstructured text. Knowledge graphs can organize such regulatory content into a structured, queryable form, but their construction hinges on accurate entity extraction from highly specialized documents. This paper proposes a feature fusion framework for named entity recognition that integrates part-of-speech embeddings with contextual representations from a pretrained language model, feeding the combined features into a neural network decoder for sequence labelling. Two fusion strategies, direct concatenation and attention-gated integration, are evaluated. Extracted entities are linked through rule-based relation extraction and stored in a graph database. Experiments on annotated clauses from real-world tunnel specifications covering ventilation, fire safety, and electrical systems show that the attention-gated model achieves a weighted F1 of 86.6%, outperforming the baseline by 2.8 percentage points. Ablation results confirm that syntactic features yield benefits for entity categories prone to ambiguous boundaries.

## Figure 1

![Figure 1](fig1.png)

Fig. 1. Process of information extraction and graph representation. 3.1 Overall Architecture
