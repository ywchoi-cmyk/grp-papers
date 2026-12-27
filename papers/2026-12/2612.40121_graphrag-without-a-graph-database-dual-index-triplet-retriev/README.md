# GraphRAG Without a Graph Database: Dual-Index Triplet Retrieval on a Standard Search Engine

- arXiv: https://arxiv.org/abs/2612.40121  (v1, submitted 2026-12-24, updated 2026-12-24)
- Authors: Yeongji Noh, Mintae Kim, Youngsub Han, Byoung-Ki Jeon, Sangyeob Lee
- Categories: cs.CL, cs.IR
- Collected: 2026-12-28 (KST)

## Abstract

Production RAG teams that already operate a text-search engine are reluctant to add a graph database just to get GraphRAG-style gains. We ask whether LLM-extracted (S,R,O) triplets can instead be stored as a second index in the same standard text-search engine and retrieved by the same hybrid pipeline (BM25 + dense + reranker) used for text, with no graph store or traversal algorithm. In an offline feasibility study on a fixed snapshot of a real 26K-document Korean customer-support corpus (not deployed to live traffic), the deciding variable is the delivery form: inlining the identical verbalized triplets into document bodies lowers retrieval below the text-only baseline, while indexing them separately raises recall@10 by +9.1pp on a 762-query gold set. Under the token-matched control the second index gains on four of five corpora and loses on ESCI (-0.69pp); we do not yet know what determines the size of the gain. On the industrial corpus, answer accuracy rises +4.6pp on average over four GPT-5.1 runs (+2.4 to +7.1pp, every run positive), at +0.3-0.9% retrieval latency; six open-weights runs average +3.9pp (sign test p=0.13), so the direction is consistent but the size is uncertain. On MultiHop-RAG, against HippoRAG2 with the same answer LLM and the same reranker, the dual index leads end-to-end by +1.82pp and +4.83pp with two answer LLMs; on HotpotQA there is no end-to-end gain, as retrieval is already near-saturated.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Dual-index retrieval: both indexes co-locate in one text-search-engine cluster and are queried by the same hybrid retriever; no separate graph database.
