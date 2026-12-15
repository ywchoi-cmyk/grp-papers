# CASCADE: Calibration-Aligned, Structure-Aware, Self-Consistent Refinement of Noisy Knowledge Graphs

- arXiv: https://arxiv.org/abs/2612.22468  (v1, submitted 2026-12-14, updated 2026-12-14)
- Authors: Haji Gul, Piotr Koniusz
- Categories: cs.LG, cs.AI
- Collected: 2026-12-15 (KST)

## Abstract

Knowledge graphs (KGs) are contaminated by erroneous triples that degrade downstream tasks such as Knowledge Graph Completion (KGC). Existing LLM-based cleaners rely on a single greedy judgment, accept uncalibrated answers, and refine triples using semantic similarity alone, neglecting uncertainty and graph structure. We propose CASCADE (Calibration-Aligned, Structure-Aware, Self-Consistent Adaptive Detection and rEfinement), a neuro-symbolic framework that (1) aggregates K stochastic self-consistency reasoning chains into a soft vote, using disagreement entropy as an uncertainty signal; (2) fuses the LLM vote with GNN-style structural plausibility and calibrates the result to minimise Expected Calibration Error (ECE); (3) uses an adaptive abstention gate to defer low-confidence decisions for review; and (4) refines flagged triples using semantic similarity, structural plausibility, and LLM agreement, committing a correction only when it clears an acceptance threshold. On WN18RR and FB15k-237 under 10%, 20%, and 30% injected noise, CASCADE improves noise-detection F1 over the strongest prior LLM-based detector (LLM_sim) by up to 2.7 points, reduces ECE by 70%, and lifts refinement accuracy by 4 to 6 points. It yields the best downstream KGC performance among all evaluated noise-handling baselines, most notably under high-noise conditions, where reliable uncertainty estimates matter most.

## Figure 1

![Figure 1](fig1.png)

Figure 1: The CASCADE pipeline. A noisy KG ˜︁G is scored by a self-consistency LLM detector (Stage A) and a structural-plausibility module (Stage B); the two scores are fused, calibrated to minimize ECE, and thresholded by an abstention gate into keep, abstain, or flag. Flagged triples are corrected by structure-aware refinement under the joint objective J, yielding the renewed graph G+.
