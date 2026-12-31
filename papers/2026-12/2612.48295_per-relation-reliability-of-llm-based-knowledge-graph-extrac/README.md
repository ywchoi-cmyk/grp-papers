# Per-Relation Reliability of LLM-Based Knowledge Graph Extraction: A Verification-First Study on Scientific Abstracts

- arXiv: https://arxiv.org/abs/2612.48295  (v1, submitted 2026-12-30, updated 2026-12-30)
- Authors: Shandong He, Kenji Ono
- Categories: cs.AI, cs.CL
- Collected: 2027-01-01 (KST)

## Abstract

LLMs can extract triples for knowledge graphs, but some relation types may be less reliable than others. We extracted six relation types from 200 arXiv computer-science abstracts. One annotator checked 360 triples from 155 abstracts against the source text. Precision ranged from .45 to .75 across relations (cluster-adjusted $p=.012$). IMPROVES_OVER reached .75, while ADDRESSES_TASK reached only .45. In 60% of the errors, both entities appeared in the text, but the relation between them was not supported. Two LLM judges accepted 86-90% of triples, compared with 65% for the human annotator. Using the same labeled sample, we found that checking the three least reliable relation types covered 62% of errors while checking half the triples. These results may help prioritize human review. They are limited to one corpus and one annotator.

## Figure 1

Figure 1: 추출 실패 (PDF 참조)
