# BEACON: Behavior-Anchored Cross-Source Knowledge Graph Construction for Cyber Threat Intelligence

- arXiv: https://arxiv.org/abs/2608.28394  (v1, submitted 2026-12-03, updated 2026-12-03)
- Authors: Changze Li, Yutong Cheng, Tsania Camila Finnisa, Qian Cui, Wei Ding, Peng Gao
- Categories: cs.CR, cs.CL
- Collected: 2026-12-04 (KST)

## Abstract

arXiv:2608.28394v2 Announce Type: replace-cross Abstract: Cyber threat intelligence (CTI) is foundational to modern cyber defense, yet much of it resides in unstructured reports whose volume and heterogeneity far exceed manual analysis, motivating research on automatically constructing knowledge graphs from CTI reports. However, existing approaches mainly extract partial information within a single report, leaving the cross-source setting unexplored, where the same threat is given unrelated names. Our key insight is that attack behaviors, once mapped to MITRE ATT&CK (a standardized catalog of attack techniques), can anchor the rest of a report. Attack behaviors are the adversarial actions a report describes, while contextual entities (e.g., threat actors, campaigns, and affected products) and Indicators of Compromise (IoCs; e.g., IP addresses) are their participants and traces. Attaching them to these anchors places every per-report graph in one canonical space. We realize this insight in BEACON, an LLM-driven framework for cross-source CTI knowledge graph construction. Its first stage extracts each report into a graph under a propose-then-verify paradigm, grounding candidates in report evidence and official ATT&CK definitions, to suppress LLM misclassification and hallucination. Its second stage merges these graphs with a hierarchical alignment strategy that applies signals in decreasing order of determinism, from character-level and semantic similarity to overlapping technique neighborhoods, iterating as merges pool neighborhoods. No existing benchmark links entities to technique anchors or provides cross-source alignment ground truth. We therefore construct and release two human-annotated datasets from 34 sources: to our knowledge the largest for report-level CTI extraction (8,395 elements) and the first for cross-source consolidation (3,487). On them, BEACON outperforms all baselines by at least 23% and 9%, respectively.

## Figure 1

![Figure 1](fig1.png)

Figure 1: From heterogeneous reports to one consolidated graph. Left: three major CTI sources, SOCRadar [42], The Hacker News [47], and SecurityWeek [41], cover the same campaign and name its actor Cl0p [10], Graceful Spider [23], and Clop [20]. Middle: the space-anchoring stage extracts each report into a graph in which contextual entities (circles) and IoCs (rectangles) attach to ATT&CK technique anchors (hexagons). Right: the consolidation stage merges nodes that refer to the same entity, where shared technique neighborhoods align the unrelated name. The colored dots inside a node mark its source reports, and the merged actor node keeps every alias, source, and evidence sentence in its record.
