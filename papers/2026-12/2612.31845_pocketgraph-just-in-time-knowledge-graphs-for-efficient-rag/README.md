# PocketGraph: Just-in-Time Knowledge Graphs for Efficient RAG

- arXiv: https://arxiv.org/abs/2612.31845  (v1, submitted 2026-12-19, updated 2026-12-19)
- Authors: Senem Işık, Nina Mishra, Supriya Nagesh, Amin Saberi, Tal Wagner
- Categories: cs.IR
- Collected: 2026-12-22 (KST)

## Abstract

Graph retrieval-augmented generation (GraphRAG) has emerged as a powerful paradigm for equipping large language models with relational knowledge stored in graphs to support multi-hop reasoning. A central challenge is how to construct these knowledge graphs efficiently. Most methods build the graph upfront, before observing a single user query, incurring substantial costs to extract and store knowledge that subsequent queries may never use. We present PocketGraph, a lightweight GraphRAG method that requires no upfront graph construction and builds a lean graph on the fly, deciding when to build, use, and adapt it based on the query demand. To do so, a query router inspired by online caching, together with a simple rule that grows the graph around its most central entities, maintains a compact memory of highly reusable knowledge and controls the cumulative cost across graph construction, retrieval, and query answering. On query streams derived from diverse multi-hop question-answering benchmarks and real-world timestamped search logs, PocketGraph maintains competitive answer quality while storing at least 71% fewer relations than established graph construction methods and reduces total tokens for answering, retrieval, and online graph construction combined by up to 23% relative to standard RAG. Its savings grow as queries concentrate on recurring topics and adapt as user interests shift, enabling progressively more token-efficient GraphRAG over time with a small, slowly growing storage overhead.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Left: Offline GraphRAG methods build the knowledge graph for the entire corpus in advance, incurring substantial upfront costs. Right: PocketGraph builds a compact graph as queries arrive, processing relevant documents on demand. The graph grows richer over time, lowering the cost of answering future queries.
