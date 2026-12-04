# Qure-VL: Long-Tail Automated Radiology Report Generation

- arXiv: https://arxiv.org/abs/2612.04873  (v1, submitted 2026-12-03, updated 2026-12-03)
- Authors: Sahil Sahil, Janhavi Prabhu, Manoj Tadepalli
- Categories: cs.AI
- Collected: 2026-12-04 (KST)

## Abstract

Automated chest radiograph reporting requires broad finding coverage and control over missed and unsupported abnormalities. We present Qure-VL, a compact vision-language model built on Qwen3.5-2B, for reporting across more than 100 finding concepts with explicit finding-level decision control. A three-stage curriculum beginning with 10.62 million training conversations integrates full-ontology JSON, RadThought long-form reasoning, hierarchical knowledge graphs, spatial grounding, and report synthesis. A fused 132-label ML-Decoder head shares visual features with the language decoder, enabling per-finding thresholds, calibration, and optional prediction context. Positive presence-token weighting adjusts the decoder's decision objective. On a retrospective 31,000-film cohort enriched for rare findings, the final head achieved macro AUROC 0.887 over 32 findings. Between Stage 2 and an intermediate Stage 3 checkpoint, decoder sensitivity increased from 0.233 to 0.533 and Youden's J from 0.220 to 0.447 over 45 ontology keys. Classification-first reporting achieved CheXbert micro-F1 0.539 (95% CI: 0.536-0.543), exceeding five open medical VLMs and four closed-source models under the evaluated protocols, with a report returned for every film. The paired gain over the strongest closed-source model was 0.011 (95% CI: 0.007-0.014). Head-derived context provided no detectable additional gain once an explicit classification turn was present. Qure-VL combines broad reporting, structured reasoning, grounding, and adjustable finding decisions within a 2.73-billion-parameter model, offering a compact foundation for potential deployment in resource-constrained environments.

## Figure 1

![Figure 1](fig1.png)

Figure 1. From complementary supervision to context-conditioned reporting. (a) Image- aligned reports and spatial annotations are converted into complementary supervision families, including RadThought reasoning records and hierarchical knowledge graphs. (b) Three supervised ﬁne-tuning stages learn broad reporting, add the 132-label ML-Decoder (MLD) head, and train composition with predicted context and tools. Counts are conversations; Stage 3 shows its 622,202-record ﬁnal mixture. (c) The decoder and head share visual features. Thresholded head ﬁndings may be serialised as optional, revisable context; at inference, head scoring and report generation are computed in separate forward passes.
