# Encode to Decode: Scalable Knowledge Graph Foundation Models from Embedding Models

- arXiv: https://arxiv.org/abs/2612.22051  (v1, submitted 2026-12-14, updated 2026-12-14)
- Authors: Jaejun Lee, Joyce Jiyoung Whang
- Categories: cs.LG, cs.AI
- Collected: 2026-12-15 (KST)

## Abstract

Hyper-relational knowledge graphs (HKGs) effectively represent complex facts. While inferring new knowledge in HKGs is a critical problem, current methods cast it as a simple link prediction, assuming that nearly all entities and relations within a fact are known, leaving only a single blank to be filled. However, this restricted assumption may not hold in real-world scenarios in which multiple, or even all, constituent components of a fact may be missing simultaneously. To bridge this gap, we introduce a task called fact generation: generating a valid hyper-relational fact from an arbitrarily masked query, i.e., completing a partially observed fact or generating a fact from scratch. We propose MUZE, the first generative representation learning method for HKGs that learns to model the probability distributions of missing components conditioned on the local fact components and global structure of HKGs via a masked discrete diffusion. MUZE models both the intra-fact dependencies by contextual message passing and inter-fact correlations by aggregating stochastically sampled contexts. MUZE seamlessly unifies link prediction and fact generation within a single training framework, achieving state-of-the-art performance on standard HKG link prediction benchmarks and outperforming LLM-based baselines in generating novel and correct facts.

## Figure 1

![Figure 1](fig1.png)

Figure 1: MRR and inference time of MUZE vs. baselines for zero-shot entity prediction on 54 KGs.
