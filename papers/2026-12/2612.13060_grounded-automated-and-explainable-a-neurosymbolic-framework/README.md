# Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning

- arXiv: https://arxiv.org/abs/2612.13060  (v1, submitted 2026-12-08, updated 2026-12-08)
- Authors: Bastien Dussard, Guillaume Sarthou
- Categories: cs.AI, cs.RO
- Collected: 2026-12-09 (KST)

## Abstract

For autonomous robots to operate effectively in dynamic and social environments, they must possess an understanding of their physical capabilities and the objects they can interact with, to determine which action possibilities they afford (affordances). While ontologies provide an interpretable foundation for knowledge representation in robotics, existing approaches often struggle to combine low-level hardware descriptions with high-level multi-agent reasoning and human-understandable explainability. In this paper, we present a consolidated view of previous contributions that together form a neurosymbolic framework integrating hardware grounding, formal Description Logic reasoning, and explanation verbalization into an end-to-end affordance pipeline. First, raw robot hardware descriptions are automatically abstracted through an Large Language Model (LLM)-guided pipeline into a populated knowledge graph to capture embodiment morphology. Second, cascaded ontological rules and matching patterns infer single-agent functional affordances and multi-agent cooperative affordances. Third, to bridge formal logic with human operators, we leverage LLMs to translate raw Web Ontology Language (OWL) justification traces into fluent natural language explanations. By unifying hardware-grounded semantic models, single and multi-agent affordance reasoning, and natural language justification, our framework advances transparent, trustworthy knowledge-driven autonomy for collaborative robotics.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Comprehensive semantic abstraction of the PR2 right arm into a populated knowledge graph.
