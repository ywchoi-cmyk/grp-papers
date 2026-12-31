# LLM Extractor Errors Are Not Random: Protagonist Bias in Knowledge Graph Extraction

- arXiv: https://arxiv.org/abs/2612.47326  (v1, submitted 2026-12-29, updated 2026-12-29)
- Authors: Yuefei Chen, Tao Jiang, Eric Chen, Bryan Tor, Xiaodong Lin, Ruixiang Tang
- Categories: cs.CL, cs.AI
- Collected: 2027-01-01 (KST)

## Abstract

Large language models have become the prevalent tool for building knowledge graphs from scientific literature. It turns unstructured text into entity-relation graphs which enhance literature-based discovery, biomedical question answering, and drug repurposing. However, the resulting graphs remain far from complete and accurate, and common remedies such as sampling and voting implicitly treat extraction errors as independent noise. Through cross-corpus error analyses, counterfactual experiments, and mechanistic analyses, we show that these errors are structured: relations between a document's supporting entities are extracted systematically worse than those involving its most-mentioned entity, its protagonist. We trace this to the entity's document role, which includes its title identity, mention frequency and context. This role, not just the sentence that states the relation, shapes whether the model opens a relation with it and inflates the model's confidence, so frequency- or confidence-based selection reinforces the bias. We therefore separate proposing relations from selecting them: an evidence-anchored extractor re-reads each document sentence by sentence to propose candidates, and a selector keeps only those supported by local evidence. On BioRED, this improves Qwen3.5-27B by 0.07 F1 over standard fine-tuning and raises supporting-entity precision from 0.54 to 0.68. Because these errors follow each entity's document role rather than chance, they can be predicted and targeted. Our findings call for treating extraction errors as a predictable product of document structure rather than as noise to be averaged away.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Overview. (1) Relations between supporting entities are missed more often than relations with the protagonist. (2) Swapping the roles of the protagonist H and a supporting entity x changes what the model reports, although the sentence that states the relation stays the same. (3) The change enters when the model chooses which entity to write first. (4) Raising the model’s attention to x changes who is reported, but not what is correct. The pipeline therefore lets every sentence propose relations and then selects candidates by their evidence. Bars in (2) and (3) are averages over models.
