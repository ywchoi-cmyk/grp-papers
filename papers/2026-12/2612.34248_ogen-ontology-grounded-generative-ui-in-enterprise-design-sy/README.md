# OGen: Ontology-Grounded Generative UI in Enterprise Design Systems via Knowledge Graphs

- arXiv: https://arxiv.org/abs/2612.34248  (v1, submitted 2026-12-21, updated 2026-12-21)
- Authors: Seonghyeon Cho, Chanjun Park
- Categories: cs.CL, cs.SE
- Collected: 2026-12-23 (KST)

## Abstract

For enterprises to adopt Generative UI, generated interfaces must consistently adhere to their design systems. Yet large language models incur high inference costs, while pre-designing UIs for all user scenarios is impractical. To address this, we propose OGen, an end-to-end framework that structures design systems as ontologies and supports UI generation within registered design systems using on-device small language models. OGen formalizes a design system as a knowledge graph based on the Atomic Design vocabulary. Given model-extracted requirements, the ontology deterministically derives the composition skeleton, while the model fills content within a closed candidate space. OGen validates generated specifications against the component registry and uses explicit fallbacks for unsupported nodes. OGen also provides OGen Studio, a visual authoring environment for ontologies, together with a rendering runtime, allowing it to be integrated as an add-on without replacing the existing application stack. In the same-model automatic evaluation, OGen placed requested components more completely than a catalog-based baseline. In a separate blinded study comparing systems with different model configurations, participants preferred OGen in 52 of 80 comparisons and the baseline in 16, with 12 ties. These results indicate that ontology-based structuring improves compliant UI generation with small models, and that the resulting system is preferred by users.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Overview of the OGen workflow. OGen Studio manages design-system ontologies, OGen Core synthesizes validated UI specifications through a closed-world pipeline, and the UI Renderer renders them as interactive interfaces within the conversational flow.
