# Cypher2Text: Schema-Guided Generation with Structural Encoding and Large Language Models

- arXiv: https://arxiv.org/abs/2612.18626  (v1, submitted 2026-12-11, updated 2026-12-11)
- Authors: Sriom Chakrabarti, Arijit Khan, Borun Shi, Makbule Gulcin Ozsoy
- Categories: cs.DB
- Collected: 2026-12-14 (KST)

## Abstract

Cypher, Neo4j's graph query language, represents directed paths, variable-length traversals, and topological constraints that differ fundamentally from SQL. Although Text2Cypher generation has received growing attention, the reverse task, Cypher2Text, translating Cypher queries into faithful natural language explanations, remains largely unexplored. We propose CSEncoder, a schema-aware retrieval-augmented framework that models Cypher's structural and directional properties. It integrates semantic embeddings, AST-based shortest-path features, Magnetic Laplacian positional encodings, and an IDF-based rarity-aware bias, combined with structure-aware contrastive fine-tuning, to retrieve structurally aligned Cypher-text exemplars. These examples are used with schema-conditioned chain-of-thought prompting under full, pruned, and no-schema settings. Using a Round-Trip evaluation protocol (Cypher $\rightarrow$ Text $\rightarrow$ Cypher), CSEncoder improves Execution Accuracy and Exact Match across benchmark datasets, demonstrating the importance of structure-aware retrieval and schema context for reliable Cypher2Text generation. Our code and data are available at https://github.com/iamsriom/KDD2027_Cypher2Text.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Three-stage Cypher2Text framework: (a) CSEncoder retrieves structurally aligned Cypher-text examples; (b) examples are combined with schema conditions and prompting instructions; and (c) an LLM generates the natural-language explanation.
