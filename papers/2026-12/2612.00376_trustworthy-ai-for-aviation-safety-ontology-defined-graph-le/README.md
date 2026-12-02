# Trustworthy AI for Aviation Safety: Ontology-Defined Graph Learning, Cross-Dataset Reliability, and Confidence-Based Human Oversight

- arXiv: https://arxiv.org/abs/2612.00376  (v1, submitted 2026-12-02, updated 2026-12-02)
- Authors: Aziida Nanyonga, Mustafa Tahsin Yilmaz, Ugur Turhan, Graham Wild, Amir Hussain
- Categories: cs.CL
- Collected: 2026-12-02 (KST)

## Abstract

Reliable artificial intelligence (AI) for safety-critical engineering requires accurate predictions and uncertainty-aware decision mechanisms that support human oversight. This study presents a trustworthy AI framework for aviation safety analysis integrating ontology-defined semantic prediction, graph learning, probability calibration, and selective decision-making. A benchmark of 650 aviation occurrence narratives from the National Transportation Safety Board (NTSB) and Australian Transport Safety Bureau (ATSB) was constructed using a narrative-only annotation protocol covering 16 concept and relation categories. Frozen RoBERTa representations and narrative-derived linguistic graphs were used to compare five predictive architectures. Evaluation incorporated a locked subset of 100 AI-assisted, researcher-batch-approved narratives. On the NTSB test subset, GCN, R-GCN, and self-only HGT achieved Micro-F1 scores of 0.8850, 0.8844, and 0.8858, respectively. R-GCN achieved the highest external Micro-F1 of 0.8596, while structural ablation revealed no aggregate advantage from full heterogeneous message passing. Validation-derived temperature scaling reduced the external R-GCN Brier score from 0.1325 to 0.1265. A confidence-based accept-verify-abstain policy separated narratives into groups with progressively higher prediction error, with external abstention rates ranging from 42% to 48%. These findings challenge the assumption that architectural complexity necessarily improves predictive reliability and demonstrate the potential of selective prediction to prioritise human oversight under cross-dataset distribution differences. The framework provides a foundation for reliability-aware engineering decision support with explicitly bounded automated decision-making.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Overall methodological framework integrating ontology-defined semantic supervision, narrative-specific lin- guistic graphs, contextual Transformer representations, comparative predictive architectures, probability calibration, and confidence-based selective decision control. The predictive models and calibration parameters are developed using NTSB data, while ATSB narratives are reserved for external evaluation. The verify and abstain actions designate po- tential human-review and deferral pathways rather than experimentally demonstrated human interventions.
