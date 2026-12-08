# OntologyBench: Benchmarking How Agents Construct, Utilize, and Refine Ontologies for Enterprise Data

- arXiv: https://arxiv.org/abs/2612.10226  (v1, submitted 2026-12-07, updated 2026-12-07)
- Authors: Yisen Gao, Boyi Zhang, Hong Ting Tsang, Runyu Zhou, Qiqi Wu, Lijinfen Wan, Qidi Kong, Minho Joh, Jinyu Wu, Jiawei Zhou, Haoyu Huang, Zhongwei Xie, Yufei Li, Qiao Xiao, Jiaxin Bai, Yangqiu Song
- Categories: cs.AI
- Collected: 2026-12-08 (KST)

## Abstract

Enterprise data agents increasingly rely on an ontology (a structured semantic layer specifying physical schemas, column mappings, and domain concepts) to reason over heterogeneous enterprise data. Although recent work automates ontology construction with large language models (LLMs), no benchmark evaluates built ontologies against data-verified ground truth or measures their downstream impact. We introduce OntologyBench, a benchmark of 109 enterprise data units from four public sources (Power BI projects, SQLite databases, relational databases, and multi-domain data lakes), each paired with a human-verified, executable gold ontology in the three-layer Apache Ossie format. OntologyBench evaluates a closed loop of three tasks: constructing an ontology from raw data (T1), utilizing it to answer 311 audited analytical questions (T2), and refining it from downstream execution failures (T3). Across 1,308 construction runs, 9,641 downstream attempts, and nine repair configurations spanning four harnesses and four LLMs, we establish four main findings. First, human-verified gold ontologies consistently improve every solver by 8.2 to 13.2 points over raw data at negligible compute overhead. Second, automatically built ontologies reach an objective score of at most 0.59 (0.64 subjectively), yield no significant downstream gain, and cause negative transfer when physical quality or join precision is low, accounting for over one-third of the gap to gold. Third, general-purpose coding agents outperform dedicated builders across all configurations by flexibly writing code to parse raw files, verify data invariants, and self-check outputs. Fourth, in T3, even with unlimited repair time and leakage-free feedback, structural improvements remain localized to seen units: agents recover failed training questions yet fail to generalize significantly on held-out questions.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Overview of ONTOLOGYBENCH. Top: heterogeneous enterprise data repositories across four sources. Middle: the three-layer Apache Ossie ontology (S, M, O) with data-verified gold references. Bottom: closed-loop evaluation across T1 (Construct), T2 (Utilize), and T3 (Refine).
