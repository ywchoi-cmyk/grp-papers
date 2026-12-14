# CoreEnt: Semantic Coreset Construction for Entity Summarization in Knowledge Graphs

- arXiv: https://arxiv.org/abs/2612.18838  (v1, submitted 2026-12-11, updated 2026-12-11)
- Authors: Sohel Aman Khan, Raghava Mutharaju, Supratim Shit
- Categories: cs.CL, cs.AI
- Collected: 2026-12-14 (KST)

## Abstract

Knowledge graphs consist of many connected facts related to entities from the real world. It is hard to find the most appropriate facts about entities. Current approaches to the entity summarization task evaluate each possible fact independently, without taking into consideration semantic relationships between selected facts and generate fact-redundant summaries. We present CoreEnt, a novel entity summarization approach based on coreset construction techniques, which represents the summarization process as an optimization task of finding a subset of relevant facts. The method learns fact representations with respect to an entity that account for the saliency, informativeness, and complementarity of the facts. To unify the three different semantic views, we propose using Bhattacharyya Distance for fusing them into one unified space. CoreEnt employs a joint loss function based on contrastive learning and semantic fusion for training the model. Finally, CoreEnt uses a coreset construction approach for finding a compact fact summary according to the obtained semantic representations. Experimental results on benchmark datasets demonstrate that CoreEnt generates compact, informative, and semantically coherent entity summaries.

## Figure 1

![Figure 1](fig1.png)

Fig. 1. CoreEnt Framework
