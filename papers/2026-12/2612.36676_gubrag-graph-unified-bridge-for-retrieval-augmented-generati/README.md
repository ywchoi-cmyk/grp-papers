# GubRAG: Graph-Unified Bridge for Retrieval-Augmented Generation in Process Industry Settings

- arXiv: https://arxiv.org/abs/2612.36676  (v1, submitted 2026-12-22, updated 2026-12-22)
- Authors: Zahra Bayramli, Elvin Mammadov, Ilhama Novruzova, Kamila Aliyeva, Mirakram Aghalarov
- Categories: cs.AI
- Collected: 2026-12-24 (KST)

## Abstract

Domain-specific chatbot applications have gained popularity since Retrieval-Augmented Generation (RAG) has enabled effective question answering over proprietary corpora. However, standard RAG struggles with queries requiring structured knowledge retrieval, such as traversing equipment hierarchies, identifying asset connections, or aggregating specifications across process streams. We present GubRAG, a hierarchical retrieval architecture that integrates a domain-specific knowledge graph as both a structured retrieval source and a search filter. We compare static and dynamic agentic workflows across four open-weight large language models. On GuBench, a benchmark of expert-validated question-answer pairs spanning five query categories, GubRAG achieves 91.7% overall accuracy with hierarchical hybrid retrieval contributing 23.4 percentage points on top of knowledge graph-integrated RAG. We additionally contribute a lightweight document processing pipeline with customized table extraction at significantly lower computational overhead. Our findings highlight that bridging structured knowledge graphs with RAG is highly beneficial for engineer-facing question answering in process industry settings.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Overall GubRAG architecture (identifiers anonymized). Engineering questions enter the agent, which iteratively analyzes the query, selects and executes tools (Text-to-Cypher, semantic retrieval, sensor reading), evaluates results, and validates the answer via LLM-as-a-judge before returning the response to the user.
