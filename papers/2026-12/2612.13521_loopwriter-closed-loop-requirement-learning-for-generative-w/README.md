# LoopWriter: Closed-Loop Requirement Learning for Generative Writing via Keypoint Mining and Ontology Evolution

- arXiv: https://arxiv.org/abs/2612.13521  (v1, submitted 2026-12-08, updated 2026-12-08)
- Authors: Jihao Zhao, Shuaishuai Zu, Chunlai Zhou, Peng Liu, Biao Qin
- Categories: cs.CL
- Collected: 2026-12-09 (KST)

## Abstract

Generative writing requires models to infer objectives and constraints that are only partially expressed in a prompt and that vary across contexts while recurring across related tasks. Direct generation leaves these requirements implicit, while existing guidance commonly remains fixed in model parameters or confined to individual prompts. We formulate writing as requirement learning at two coupled levels and introduce LoopWriter, a closed loop framework that represents prompt specific objectives as instance keypoints and recurring requirements as meta keypoints organized in a task ontology. For each prompt, LoopWriter mines and retrieves instance keypoints, reconciles them with prior knowledge, and updates a reusable memory according to verification evidence. Validated regularities are incorporated into the ontology, which in turn supports prompt reinterpretation and missing keypoint construction when current guidance is incomplete. We further train LoopWriter-4B through reinforcement learning with reliability weighted keypoint rewards, enabling the model to reliably realize the selected requirements during generation. Experiments on WritingBench and HelloBench show that LoopWriter-4B achieves the highest overall scores among the evaluated systems. Further analyses show consistent model rankings across evaluators and performance comparable to human curated guidance across responders. These findings support the value of explicit, reusable task representations for generative writing.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Overview of LoopWriter: Prompt-specific requirements are learned through instance keypoint mining and memory updates, while validated regularities are abstracted into meta keypoints for task ontology evolution.
