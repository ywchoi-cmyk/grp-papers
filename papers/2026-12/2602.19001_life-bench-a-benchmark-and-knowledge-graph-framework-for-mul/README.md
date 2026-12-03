# Life-Bench: A Benchmark and Knowledge Graph Framework for Multimodal Personalization Beyond Concept Recognition

- arXiv: https://arxiv.org/abs/2602.19001  (v1, submitted 2026-12-03, updated 2026-12-03)
- Authors: Xia Hu, Honglei Zhuang, Brian Potetz, Alireza Fathi, Bo Hu, Babak Samari, Howard Zhou
- Categories: cs.CV, cs.AI, cs.CL, cs.IR
- Collected: 2026-12-04 (KST)

## Abstract

arXiv:2602.19001v3 Announce Type: replace-cross Abstract: As large language models increasingly power personal assistants, users expect them to reason over multimodal life histories, from recognizing people to understanding events to aggregating patterns, yet existing benchmarks primarily target concept-level recognition. We introduce Life-Bench, a fully synthetic, human-verified multimodal benchmark of over 11,800 question-answer pairs across 10 tasks, organized by required evidence scope: concept identification, event understanding, and aggregated reasoning. Its photo-centric personal histories show comparable embedding statistics to real user accounts. The interconnected structure of personal data invites graph-based solutions; we propose LifeGraph, a personal knowledge graph framework for structured retrieval with on-demand access to source visual evidence, showing particular promise on event and aggregated tasks. Systematic evaluation of four retrieval paradigms on Life-Bench shows that accuracy degrades sharply with evidence scope, falling below 0.40 on aggregated tasks, and no single paradigm dominates across categories. Performance beyond concept recognition remains modest across evaluated methods, establishing personalization over multimodal histories as an open challenge and Life-Bench as a testbed for future progress. Benchmark and code: https://github.com/google-deepmind/life-bench

## Figure 1

![Figure 1](fig1.png)

Figure 1. Representative examples of data and tasks in Life-Bench. A Vaccount’s retrievable context includes personal concepts and times- tamped multimodal history. This data grounds a diverse set of evaluation tasks, categorized into Relational Concept Identification (orange, Û) and Historical Retrieval and Understanding (blue, z), with questions ranging in difficulty.
