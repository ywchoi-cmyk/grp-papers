# The Ontology Bound: Measuring What Evaluations of Enterprise LLM Agents Can Detect

- arXiv: https://arxiv.org/abs/2612.40776  (v1, submitted 2026-12-22, updated 2026-12-22)
- Authors: Rinaldo Festa, Giovanni Cugliari
- Categories: cs.AI, cs.CL
- Collected: 2026-12-28 (KST)

## Abstract

Benchmarks for language-model agents on enterprise data are hand-written, saturate quickly, and do not state which errors they can detect. We argue that this capability is fixed by the ontology an evaluation is built from, and formulate the ontology bound: an evaluation detects only the agent errors its ontology can describe. Evalogy, an open instrument, derives test suites by fixed rules from a typed ontology of structure, behaviour and governance, generates a synthetic organisation with field-level lineage, and grades agents deterministically, with a cause for every failure. Because the suite of a reduced, outdated or agent-built ontology is a restriction of the reference suite, lost detections are measured on one stored run against random-removal controls, as in mutation analysis. On a hand-written predecessor suite, 8 of 17 model arms reach 100% strict pass^3 and no pair among the top nine differs significantly. On a 299-probe derived suite, seven fixed strategies fail only in the families governed by the elements they ignore, and 23 of 36 class ablations lose significantly more detections than chance, each one removing probes governed by a rule the strategy ignores. In a preregistered panel of five models, giving the ontology to the agent produced no relevant benefit; an exploratory re-scoring after a scorer defect suggests gains of 11 to 16 points for three models.

## Figure 1

![Figure 1](fig1.png)

Fig. 1. Derivation rules from ontology elements to the twelve probe families, by layer. Object types have no family of their own and are exercised through their properties and links; existence periods additionally produce dated variants of every family. A layer that is not declared contributes no family, which is the mechanism behind the ontology bound.
