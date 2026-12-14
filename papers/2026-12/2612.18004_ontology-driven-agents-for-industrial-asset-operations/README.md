# Ontology-Driven Agents for Industrial Asset Operations

- arXiv: https://arxiv.org/abs/2612.18004  (v1, submitted 2026-12-11, updated 2026-12-11)
- Authors: Z. Zhang, Y. Liu, H. Chen
- Categories: cs.AI
- Collected: 2026-12-14 (KST)

## Abstract

Large language model (LLM) agents for industrial asset operations must reason jointly over equipment hierarchies, high-frequency sensor telemetry, failure-mode mappings, and maintenance histories. When operational records remain fragmented behind flat tool interfaces and intermediate results pass across steps as unstructured text, agents can retrieve measurements from an identically named sensor on the wrong asset or lose track of the requested time interval. Without explicit asset and temporal bindings, multi-agent coordination alone does not prevent cross-step context loss and can amplify handoff errors on multi-domain tasks. We present an ontology-driven agent architecture that preserves explicit asset and temporal references across tool calls and specialist handoffs. It pairs the In-Situ Spatiotemporal Ontology (ISTO)---which links typed assets, failure and maintenance relations, and entity-owned telemetry streams within isolated workspaces (enclosures)---with SEELE, a task-aware orchestration runtime that queries this representation through asset- and time-scoped domain skills across direct specialist execution, dynamic collaboration, and predefined workflows. Evaluated on read-only scenarios from IBM AssetOpsBench, introducing ISTO enables even a single agent to outperform multi-agent baselines over flat tool interfaces, while the full architecture achieves a 98.72% data retrieval pass rate and 93.59% overall answer correctness, substantially improving reliability across multi-step industrial diagnostics.

## Figure 1

![Figure 1](fig1.png)

Figure 1: SEELE specialists query ISTO through domain skills and pass records and evidence references between steps. The runtime supports direct specialist execution, collaboration, and predefined workflows. Language models and time-series services run outside the two components.
