# Executable Ontology: Assessing Applicability Limits on a Complex Temporal Task

- arXiv: https://arxiv.org/abs/2612.10909  (v1, submitted 2026-12-07, updated 2026-12-07)
- Authors: Alexander Boldachev
- Categories: cs.AI, cs.CL, cs.SC
- Collected: 2026-12-08 (KST)

## Abstract

The aim of this work is to demonstrate that executable ontologies (using the boldsea system as an example) are applicable to a complex temporal task typically addressed with specialized software. boldsea is an event-based engine designed to interpret executable models of business logic written in the declarative language BSL (boldsea Semantic Language). The task was selected from clinical practice for its high complexity and formal verifiability: from a stream of records that arrive late, the system must recognize two diseases and the link between them, revising conclusions it has already made. All the stated requirements are implemented in BSL models without domain-specific operators and without an external solver. The results were verified on the open MIMIC-IV Demo dataset and on synthetic patient histories. The BSL solution is compared with alternative implementations of the same task and with competing classes of technology. The advantages, limitations and computational cost of the approach are stated. The models, scripts and checks were written by LLM agents. This is an engineering study: it assesses the expressiveness of BSL and whether the requirements can be met on real data streams, not the clinical validity of the diagnoses.

## Figure 1

![Figure 1](fig1.png)

Figure 1. A fragment of the event graph from the experiment in § 5. On the left is the time at which each version of the derived value was recorded. The arrows lead to the two dates in its Cause field.
