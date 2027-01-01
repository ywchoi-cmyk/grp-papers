# Bridging Theory and Practice through LLM-Driven Knowledge Graph Construction

- arXiv: https://arxiv.org/abs/2612.49363  (v1, submitted 2026-12-30, updated 2026-12-30)
- Authors: Agnik Saha, Valerie L. Shalin, Lane Peterson Fronczek, Yaman Kumar Singla, Esra Akbas, Ugur Kursuncu
- Categories: cs.AI
- Collected: 2027-01-01 (KST)

## Abstract

Scholarly research and professional practice often describe related phenomena using different vocabularies, limiting knowledge transfer between the two communities. We introduce AlignKG, an ontology-guided framework for constructing and integrating scholarly and practitioner knowledge graphs (KGs). Using marketing as a testbed, AlignKG combines ontology-guided extraction, relation canonicalization, entity alignment, knowledge graph completion, and importance-weighted expert validation. Expert assessment of the evaluated ontology hierarchy yields 94.7% correctness. Ontology-guided filtering improves triple precision by 4.0-6.8 percentage points across three baselines, while AlignKG achieves 63.7% precision, outperforming the strongest ontology-filtered baseline by 3.9 percentage points. In bidirectional cross-source correspondence recovery, DistMult achieves Hits@10 of 57.2% and 48.9% for practice-to-theory and theory-to-practice retrieval, respectively, on the validation split. Expert assessment of scholarly and practitioner triples reveals discrepancies between automated and human judgments, highlighting the importance of domain-specific validation. These findings demonstrate the value of shared semantic constraints for knowledge integration while highlighting the need for independent validation of newly inferred cross-source relations.

## Figure 1

![Figure 1](fig1.png)

Fig. 1. Overview of ALIGNKG. (a) Extraction under one ontology and one relation inventory. (b) Align– Merge–Expand–Filter and EIS-weighted expert review. The triple correctness evaluation excludes newly inferred cross-source relations.
