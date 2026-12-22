# FPD-KG: LLM-Scored Frontier Posterior Distillation for Efficient Knowledge Graph Question Answering

- arXiv: https://arxiv.org/abs/2612.33447  (v1, submitted 2026-12-20, updated 2026-12-20)
- Authors: Haihui Liu, Yanzeng Li, Jialun Zhong, Wenhua Wang, Tian Wang
- Categories: cs.CL
- Collected: 2026-12-23 (KST)

## Abstract

Large language models (LLMs) provide strong semantic guidance for knowledge graph question answering (KGQA), but repeatedly invoking them during multi-hop reasoning introduces substantial inference latency and cost. Distilling this capability into a lightweight model is challenging: answer-only supervision does not guide local graph decisions, while single-path imitation is brittle because multiple answer-reaching trajectories can differ substantially in semantic quality. We propose FPD-KG, an LLM-scored Frontier Posterior Distillation framework for efficient KGQA. FPD-KG mines answer-reaching trajectories, uses a frozen LLM to assign graded semantic preferences over canonicalized trajectory units, and normalizes these preferences into a soft trajectory distribution. This distribution is projected onto the frontier actions and terminal candidates available to the student at inference time, providing supervision for both local reasoning decisions and complete candidate ranking. The resulting lightweight cross-encoder student performs standard inference without online LLM calls. For uncertain questions, an optional verifier can select only from the student's existing top-K candidates. Experiments on MetaQA, WebQSP, ComplexWebQuestions, and GrailQA demonstrate competitive KGQA performance with substantially lower inference latency and no online LLM cost during standard inference.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Overview of FPD-KG. During offline supervision, answer-reaching trajectories are mined and scored by a frozen LLM. The resulting trajectory distribution is projected into soft targets over the frontier actions and terminal candidates available to the student at inference time. The trained student answers questions without online LLM calls, while optional verification is restricted to its existing top-K candidates.
