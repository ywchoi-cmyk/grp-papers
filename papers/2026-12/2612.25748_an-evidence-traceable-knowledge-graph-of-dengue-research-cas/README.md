# An evidence-traceable knowledge graph of dengue research cases

- arXiv: https://arxiv.org/abs/2612.25748  (v1, submitted 2026-12-16, updated 2026-12-16)
- Authors: Xueying Zhang, Yunyi Su, Shuyan Cai, Na Wei, Bing Han, Hanyou Liu, Chunyang Chen, Peng Ye, Jiayi Chen
- Categories: cs.AI
- Collected: 2026-12-18 (KST)

## Abstract

Transmission assessments of infectious diseases often rely on fragmented epidemiological, laboratory, and vector surveillance evidence with varying certainty. Existing knowledge graphs rarely represent case-level evidence, transmission assessments, and their uncertainties together. We present DRC-KG, a bilingual, evidence-traceable dataset built from 261 dengue research-case articles (138 Chinese from CNKI, 123 English from Web of Science). Using research cases as the organizing unit, we annotated knowledge units from narrative text and 348 tables, mapping them to a domain ontology aligned with BFO, GeoSPARQL, and IDO/IDODEN. We explicitly model transmission relations as identifiable instances retaining reported source-target associations, supporting evidence, and certainty qualifiers from the original studies where available, distinguishing inferred associations from confirmed pathways. DRC-KG contains 213,851 annotation records and 5,082,372 RDF triples, covering 45 countries and regions (1963-2025). Validation yielded 93.91% fact recall, 90.16% fact-level precision, Cohen's $κ$ of 0.823, and 96.17% cross-language mapping accuracy. Competency-question tests yielded a 92.5% pass rate using the evidence-aware representation versus 40.0% using simplified SPO. DRC-KG enables evidence-aware retrieval and cross-case comparison.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Construction workflow of the Dengue Research Case Knowledge Graph (DRC-KG). The workflow
