# CompassRAG: Navigating Multi-Turn GraphRAG with Dynamic Evidence Memory and Retrieval

- arXiv: https://arxiv.org/abs/2612.14996  (v1, submitted 2026-12-09, updated 2026-12-09)
- Authors: Yucan Guo, Saiping Guan, Miao Su, Long Bai, Zhongni Hou, Yufei Zhang, Xiaolong Jin, Jiafeng Guo, Xueqi Cheng
- Categories: cs.CL
- Collected: 2026-12-10 (KST)

## Abstract

Graph Retrieval-Augmented Generation (GraphRAG) facilitates multi-hop reasoning by exploiting relational structures among entities and passages. Recent advances in agentic RAG highlight the benefits of iterative retrieval and reasoning, motivating the extension of GraphRAG to multi-turn settings. However, existing multi-turn GraphRAG methods face two limitations: evidence from earlier turns is often left implicit in the reasoning context, and graph retrieval adapts weakly to evolving evidence needs across turns. To address these limitations, we introduce CompassRAG, a multi-turn GraphRAG framework with dynamic evidence memory and retrieval. CompassRAG maintains a Dynamic Evidence Graph (DEG) that records answer-relevant facts as source-linked triples, providing an explicit and traceable working memory across turns. For retrieval, it constructs a query-aware relation graph over the corpus, conditioning edge weights on the current query and leveraging the DEG to guide subsequent evidence acquisition. Experiments on three multi-hop question answering benchmarks demonstrate that CompassRAG consistently outperforms existing baselines. Further analysis shows that dynamic evidence memory compresses retrieval history without compromising reasoning, while dynamic retrieval improves evidence acquisition.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Overview of CompassRAG. The left panel illustrates the multi-turn workflow of CompassRAG. Dynamic Evidence Memory maintains source-grounded evidence across turns, while Query-Aware Graph Retrieval adapts graph propagation to the current query.
