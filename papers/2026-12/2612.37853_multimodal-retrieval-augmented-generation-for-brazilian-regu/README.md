# Multimodal Retrieval-Augmented Generation for Brazilian Regulatory Documents: A Case Study with Multi-Hop, Table and Image Questions

- arXiv: https://arxiv.org/abs/2612.37853  (v1, submitted 2026-12-22, updated 2026-12-22)
- Authors: Thiago B. Pereira, Maria Laura P. V. Lima, Frederico L. Strey, Elaine C. R. de Oliveira, Frederico G. A. Comério, Hilário T. A. de Oliveira, Thiago M. Paixão
- Categories: cs.IR, cs.CL
- Collected: 2026-12-25 (KST)

## Abstract

Retrieval-augmented generation (RAG) is a natural approach for chatbots that answer questions about public regulations. Normative collections, however, constitute a particularly challenging domain because they usually combine running text with tables and figures, and their answers often depend on relations among acts spread across several documents. This paper investigates RAG for the regulatory documents of a Brazilian federal agency. We propose a pipeline that combines typed chunks with contextual descriptions, hybrid dense and sparse retrieval suited to the identifiers of normative acts, and an optional knowledge graph in which acronyms and full names of entities are unified. To evaluate the proposed pipeline, we developed a methodology to generate questions according to different user profiles and built a benchmark of 200 questions in Brazilian Portuguese, including multi-hop and multi-intent questions and questions that depend on tables and images. The proposed pipeline and RAG-Anything significantly outperformed four additional baselines in all metrics judged by an LLM, with the largest gaps on questions that depend on tables and on hard questions. Evidence from the knowledge graph did not significantly improve either pipeline.

## Figure 1

![Figure 1](fig1.png)

Fig. 1. Overview of the proposed pipeline. Shaded components are used only in the mix retrieval mode.
