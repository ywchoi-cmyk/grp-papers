# MuR2: Mutually Guided Retrieval and Reasoning in GraphRAG for Knowledge Graph Question Answering

- arXiv: https://arxiv.org/abs/2612.10481  (v1, submitted 2026-12-07, updated 2026-12-07)
- Authors: Qian Guo, Yajing Wu, Yongqiang Tang, Wensheng Zhang
- Categories: cs.AI
- Collected: 2026-12-08 (KST)

## Abstract

Graph-based Retrieval-Augmented Generation (GraphRAG) supports Knowledge Graph Question Answering (KGQA) by retrieving relational evidence with a Graph Neural Network (GNN) for Large Language Model (LLM) reasoning. However, in most GraphRAG frameworks, retrievers and LLM reasoners often make key decisions at separate stages, which can leave evidence selection semantically misaligned with the reasoner's interpretation of the question. To this end, we propose MuR2 (Mutually Guided Retrieval and Reasoning), which uses language semantics to guide GNN retrieval and retrieved relations to guide LLM question decomposition. Specifically, to provide feature-level semantic supervision beyond answer-entity labels, MuR2 aligns projected final states of reachable correct-answer entities with frozen semantic features during training. Further, we combine entity scores with maximum accumulated path relevance in both the intermediate ranking loss and final candidate ranking. In turn, MuR2 constructs reference questions from retrieved path facts and selects them by question relevance and candidate rank, helping the LLM formulate subquestions that correspond to the available graph evidence. Extensive experiments on KGQA benchmarks demonstrate the effectiveness of MuR2, achieving state-of-the-art performance in both H@1 and F1 among the compared GraphRAG methods under identical settings.

## Figure 1

![Figure 1](fig1.png)

Fig. 1. Illustrative comparison of retrieval and reasoning designs for KGQA. (1) GNN retrieval followed by LLM answering: the GNN prioritizes a candidate supported by a structurally valid but question-mismatched path through “formerly used,” and the LLM subsequently returns the former currency Peruvian libra. (2) Decomposition before retrieval may introduce a region-specific issuance constraint absent from the question, leaving the second subquestion unanswered. (3) MuR2 introduces mutual guidance: language semantics guides GNN retrieval, while retrieved relations guide LLM question decomposition along the intended country-to-currency chain, yielding Peruvian nuevo sol.
