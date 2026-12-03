# Locally Correct, Globally Wrong: The Defects Humans Had to Catch in an Agent-Built System

- arXiv: https://arxiv.org/abs/2612.04234  (v1, submitted 2026-12-03, updated 2026-12-03)
- Authors: Ding Lin Lee, Jiaxin Dai, Ivonne Wijaya, Fang Li
- Categories: cs.SE, cs.AI
- Collected: 2026-12-04 (KST)

## Abstract

AI coding agents can produce code that passes tests but still contains defects found during human testing. We examine these defects in a deployed software system by tracing agent written code to subsequent human directed corrections through a blame linkage procedure. We identify 95 defects across 57 agent commits and compare them with Tambon et al.'s taxonomy of function level error. Interestingly, many defects fell outside the taxonomy, particularly those involving inconsistent sources of truth and incomplete change propagation. Only a minority of defects were caught by automated tests. These findings highlight gaps in existing approaches to assessing agent written code. This paper provides an initial dataset for benchmarking defect detection using human directed corrections as reference.

## Figure 1

Figure 1: 추출 실패 (PDF 참조)
