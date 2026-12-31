# Benchmarking and Improving GraphRAG Methods Under Polysemous Scenarios

- arXiv: https://arxiv.org/abs/2612.48147  (v1, submitted 2026-12-30, updated 2026-12-30)
- Authors: Chenfeng Xu, Tao Gong, Qi Chu, Nenghai Yu
- Categories: cs.CL, cs.AI
- Collected: 2027-01-01 (KST)

## Abstract

Graph Retrieval-Augmented Generation (GraphRAG) has shown advantages in complex question answering tasks such as multihop reasoning, since it can organize external knowledge into knowledge graphs constructed by large language models. However, to preserve graph connectivity, existing GraphRAG methods often merge entity nodes with the same or similar surface names, potentially mixing knowledge about distinct concepts within a single node and introducing irrelevant information. To study this underexplored problem, we construct PolysemyQA, a question answering benchmark designed for polysemous scenarios, and evaluate multiple existing GraphRAG methods on it. Our findings reveal that polysemy leads to a clear drop in the answer accuracy of existing GraphRAG methods. We propose DeNoM, a plug-in method for reducing same-name entity noise. DeNoM decouples mixed entity knowledge into independently selectable nodes and filters irrelevant knowledge based on context, achieving finer-grained noise filtering. Experimental results show that DeNoM consistently improves the performance of multiple existing GraphRAG methods in polysemous scenarios while also boosting their performance on general question answering benchmarks such as HotpotQA, 2WikiMultihopQA, and MuSiQue.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Illustration of the polysemy challenge in GraphRAG. Different mentions of “Manchester” are incorrectly merged, leading to an inaccurate answer.
