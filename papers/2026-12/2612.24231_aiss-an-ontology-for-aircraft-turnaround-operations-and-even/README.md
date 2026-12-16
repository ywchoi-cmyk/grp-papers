# AISS: An Ontology for Aircraft Turnaround Operations and Event Confirmation

- arXiv: https://arxiv.org/abs/2612.24231  (v1, submitted 2026-12-15, updated 2026-12-15)
- Authors: Aiman Al Masoud, Marco Arazzi, Davide Gabrielli, Antonino Nocera, Matteo Zucchetti
- Categories: cs.AI, cs.IR
- Collected: 2026-12-16 (KST)

## Abstract

During aircraft turnaround, airport partners need to know which operations can proceed, which resources they require, and what evidence confirms that their prerequisites have been met. We present the Airport Information Semantic Scheme (AISS), an OWL ontology that represents ground operations, their dependencies and resource requirements, and the sources that report events. Five competency queries returned the expected answers for a synthetic turnaround scenario. A separate comparison across ten synthetic cases showed how source qualification and sensor independence affected readiness decisions. Accepting a report from a qualified operator or corroboration from two independent sensors yielded one false readiness decision, compared with five when any positive report was accepted. A resource allocation simulation illustrates how two planners can use the same event and resource descriptions. The evaluation establishes these capabilities for the modelled scenarios. Future work will investigate whether AISS can improve information retrieval and support access control in a shared airport information system.

## Figure 1

![Figure 1](fig1.png)

Fig. 1: Core AISS classes and relationships. An event links to its location, its participants, and the agents that detect it. It can also depend on other events. Unlabelled arrows denote subclass relationships.
