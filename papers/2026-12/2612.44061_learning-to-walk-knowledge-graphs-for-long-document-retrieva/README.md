# Learning to Walk Knowledge Graphs for Long-Document Retrieval

- arXiv: https://arxiv.org/abs/2612.44061  (v1, submitted 2026-12-28, updated 2026-12-28)
- Authors: Rahul Rampure, Anindya Das, Adil Ashique, Rishabh Jain, Sameeksha Bhatia
- Categories: cs.IR
- Collected: 2026-12-30 (KST)

## Abstract

Answering questions over long documents often requires combining evidence distributed across multiple pages, tables, and figures. Conventional dense retrieval partitions documents into chunks and ranks them independently based on their vector similarity to the question. This approach overlooks conditional relevance, where a chunk with low similarity to the question may become relevant in the context of other supporting evidence. We address this limitation by constructing a knowledge graph that organizes chunks into topical groups and captures semantic relationships between them. Our research question is whether a learned traversal policy over this graph can retrieve the evidence dense retrieval misses. We propose a recurrent cross-encoder architecture that walks the graph, conditioning each step on the question and the path so far. On a public benchmark, our approach achieves 30% higher recall than both dense retrieval and a graph-augmented retriever, indicating that learned traversal recovers conditionally relevant evidence missed by similarity-based retrieval.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Ingestion and evaluation setup.
