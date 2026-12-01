# Conversation-as-Data RAG: Comparing Graph-Based Retrieval Architectures for Cross-Meeting Question Answering

- arXiv: https://arxiv.org/abs/2611.41208  (v1, submitted 2026-11-30, updated 2026-11-30)
- Authors: Fernando Perez Tapia, Hongyi Liu, Xue Jin
- Categories: cs.AI
- Collected: 2026-12-01 (KST)

## Abstract

Modern project-based organizations record what happened but rarely capture "why": the rationale behind decisions is often lost when the people involved leave. This "Contextual Blind Spot" motivates the need for retrieval systems that preserve decision-making rationale across multiple related conversations, a scenario existing RAG evaluations rarely test. This report presents CAD-RAG, a Contextual Knowledge Graph-based RAG pipeline for cross-meeting question answering, evaluated against two baselines, HippoRAG and GraphRAG, on a 32-question cross-meeting benchmark over the AMI Meeting Corpus, using both LLM-as-judge and human scoring. GraphRAG achieves the highest overall score, an advantage best explained not by model capability, but by when synthesis occurs: GraphRAG synthesizes at indexing time, while CAD-RAG and HippoRAG defer synthesis to generation, at a lower verbosity cost. All three systems handle negation-based questions well, and the LLM judge and human scoring agree on the top-ranked system (GraphRAG) but differ in score magnitude and in the ordering of the two lower-ranked systems.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Overview of the experimental pipeline. The pipeline has four phases. In transcription, meeting audio is converted to a labeled transcript (diarization and ASR) shared by all three systems. In indexing, each system processes the transcript with its own method. In retrieval, each system retrieves evidence for the same 32-question benchmark and generates an answer. In evaluation, the generated answers are scored on a 0–2 scale by both an LLM judge and a human rater, and the two are compared. Icons: Flaticon.com.
