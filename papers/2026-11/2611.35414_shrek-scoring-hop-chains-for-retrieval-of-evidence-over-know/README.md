# SHREK: Scoring Hop-chains for Retrieval of Evidence over Knowledge Graphs

- arXiv: https://arxiv.org/abs/2611.35414  (v1, submitted 2026-11-26, updated 2026-11-26)
- Authors: Dylan Uno Syahfaril, Bao Gia Doan, Aditya Joshi
- Categories: cs.CL
- Collected: 2026-11-30 (KST)

## Abstract

Knowledge-graph retrieval can improve multi-hop question answering in RAG systems. However, systems such as HippoRAG 2 walk the whole graph before they rank passages, and add retrieval-time LLM filtering and a dense-retrieval fallback. We ask how far a retriever gets if it stays local and walks out from the entities the question names. We introduce Scoring Hop-chains for Retrieval of Evidence over Knowledge graphs (SHREK), a training-free retriever that traverses a locally bounded, relation-labeled OpenIE graph and uses a pretrained cross-encoder to score passage chains jointly. On the task of question answering, we compare SHREK with Dijkstra and Prize-Collecting Steiner Tree-based retrieval, as well as six past works, across seven datasets from the HippoRAG 2 benchmark suite. SHREK performs within 1.1 Token F1 points of HippoRAG 2 on average, surpasses it on PopQA by 6.6 points and HotpotQA by 1.9 points, and scores above our dense retrieval baseline on all four multi-hop datasets. SHREK achieves this without any LLM call inside the retrieval loop, without a dense fallback, and without corpus-wide graph traversal. The failure analysis of SHREK identifies two main limitations: passage-chain scoring deteriorates beyond two hops, and missing seed entities can produce empty retrievals.

## Figure 1

![Figure 1](fig1.png)

Figure 1: System overview. The pipeline runs left to right: the Query Matcher (§3) turns the question into seed entities, the SHREK Retriever (§3) expands from those seeds over the knowledge graph and returns passages through the provenance maps (§3), and the Answer Generator (§3) reads only those passages. The two panels contrast the retrieval step: SHREK runs a local BFS bounded to the seed neighborhood, while HippoRAG 2, as implemented, spreads PPR mass over the whole graph.
