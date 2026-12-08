# VerbaOnto: Quote-Pinned Review Decisions for LLM-Built Agent Ontologies

- arXiv: https://arxiv.org/abs/2612.09365  (v1, submitted 2026-12-06, updated 2026-12-06)
- Authors: Mai Thi Kim Ngan
- Categories: cs.AI
- Collected: 2026-12-08 (KST)

## Abstract

LLMs can draft an ontology for an AI agent from business documents, but a human approval of a drafted element is only as good as the text it was checked against, and that text changes. We present VerbaOnto, an open-source web application in which an LLM proposes entities, attributes, relations, states, internal rules and regulations from Vietnamese documents and legacy database schemas; every element must carry a verbatim quote that code finds in the source by string matching, every element needs a recorded human decision before an agent sees it, and agents read only numbered, frozen versions through a read-only MCP server. Each element pins the SHA-256 hash of the document it quotes. When a document is re-uploaded and the reviewer runs an update, VerbaOnto diffs the old and new text by line, relocates every quote, reopens exactly the approved elements whose quote was changed or deleted, keeps all other decisions, and sends only the changed regions to the LLM. On a synthetic corpus with three simultaneous edits, it reopened 3/3 affected elements with no false reopenings in three runs, while re-proposing from the whole document produced 1-7 new elements from unchanged text that a reviewer would have to check again. When a newly read document contradicts an existing element, the element is flagged with the conflicting quote and cannot be approved without a written justification; on 15 planted contradictions, relevance-based context selection plus an ontology-wide conflict pass found 0.82 of them (0.47 for the baseline) with no false alarms on distractors. All evaluation results come from a self-authored corpus and LLM or simulated reviewers; we make no claim yet about real reviewers or real documents.

## Figure 1

![Figure 1](fig1.png)

Fig. 1. The loop. LLMs appear only in the proposer and the optional judge; both inform the reviewer. Accept/reject decisions are made by code (string matching) and by people.
