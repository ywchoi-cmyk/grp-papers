# ActView: Policy-Controlled Evidence Exposure for Knowledge Graph Agents

- arXiv: https://arxiv.org/abs/2612.33402  (v1, submitted 2026-12-20, updated 2026-12-20)
- Authors: Yifeng Chen
- Categories: cs.AI
- Collected: 2026-12-23 (KST)

## Abstract

Knowledge-graph agents often retrieve more relations or entities than can fit in the model prompt. Most systems expose only a fixed subset of the retrieved information and discard the rest. This can hide evidence needed for the next reasoning step and can produce incorrect computations when a displayed preview is treated as the complete result. We call this mismatch between what the model sees and what the backend stores the observation-execution gap. ActView addresses this gap by separating evidence exploration from graph execution. The model progressively explores a structured view of the available relations, while the backend always applies selected operations to complete intermediate results. We also transform benchmark programs into training interactions that include the required exploration steps and verify that these interactions can be executed correctly on the knowledge graph. Across fixed 1,000-question evaluations, ActView achieves exact-match scores of 87.5 on CWQ, 92.2 on WebQSP, 91.3 on GrailQA, and 90.0 on KQA Pro. Compared with matched fixed-view baselines, ActView improves by 13.1 points on CWQ and 17.5 points on KQA Pro. Across all four benchmarks, it converts 99.8% of source programs into valid training interactions. Its advantage grows as backend results become larger, while total token usage decreases.

## Figure 1

![Figure 1](fig1.png)

Figure 1: A real CWQ case study of progressive relation-tree expansion and exact execution. Retrieving regions containing Littleton produces a backend result S1 with five candidate regions, while the trajectory encounters up to 442 backend relations. The target predicate is present in the backend graph but absent from the prompt before Expand opens the Location branch of the fixed relation catalog. The model then selects co2_emissions_commercial; exact execution, value filtering, and traceable reverse traversal identify Jefferson County. The Freebase relation catalog used in this experiment is constructed once and is independent of the question and gold query; non-semantic formatting retries are omitted.
