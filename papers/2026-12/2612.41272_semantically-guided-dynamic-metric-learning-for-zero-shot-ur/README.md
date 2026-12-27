# Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference: Leveraging LLM-Augmented Knowledge Graphs

- arXiv: https://arxiv.org/abs/2612.41272  (v1, submitted 2026-12-24, updated 2026-12-24)
- Authors: Guilong Li, Qionghua Liao, Junlin He, Hanyu Sun, Zihan Wan, Wei Ma
- Categories: cs.LG
- Collected: 2026-12-28 (KST)

## Abstract

Comprehensive traffic state awareness is essential for modern transportation management, yet full sensor coverage across urban transportation systems remains impractical due to cost constraints. To bridge this gap, this study targets zero-shot urban traffic state inference for unseen nodes lacking detector deployment by proposing a Semantically-guided Dynamic Metric Learning (SDML) framework. Unlike existing methods tied to spatial proximity, SDML constructs a Large Language Model (LLM)-augmented Knowledge Graph (KG) to model traffic nodes as semantic entities within the heterogeneous contexts shaping urban traffic dynamics. It synergizes structured KG representation with the powerful semantic reasoning of LLMs, yielding semantic embeddings as node priors through KG embedding techniques. Building upon these priors, SDML develops a dynamic metric learning model that characterizes traffic state similarities between nodes within a latent metric space. To capture time-varying traffic state correlations among nodes, this model extends conventional metric learning by conditioning learned metrics on temporal contexts, enabling dynamic similarity quantification. The similarity-based formulation inherits the strong generalization capability of metric learning, while achieving remarkable superiority in computational complexity, inference efficiency and model interpretability. Validation on real-world traffic flow and parking datasets demonstrates that SDML outperforms state-of-the-art baselines, including LLM-based approaches. Furthermore, its lightweight design enables millisecond-level inference at low computational cost, especially compared with methods that require LLMs at inference time.

## Figure 1

![Figure 1](fig1.png)

Fig. 1. Empirical observations of urban traffic patterns in Torino. (a) Mismatch between spatial proximity and traffic state similarity. (b) Time-varying traffic state neighbors.
