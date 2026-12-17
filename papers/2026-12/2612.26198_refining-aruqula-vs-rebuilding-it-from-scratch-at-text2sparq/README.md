# Refining ARUQULA vs. Rebuilding It from Scratch at Text2SPARQL 2026: When Less Is Not (Yet) More

- arXiv: https://arxiv.org/abs/2612.26198  (v1, submitted 2026-12-16, updated 2026-12-16)
- Authors: Felix Brei, Lars-Peter Meyer, Johannes Frey
- Categories: cs.CL, cs.AI
- Collected: 2026-12-18 (KST)

## Abstract

RDF Knowledge Graphs get more and more important, but querying them with SPARQL can get quite difficult. Thus the second Text2Sparql challenge evaluates systems to translate natural language questions into valid SPARQL queries for a given RDF Knowledge Graph. We submitted and discuss here two LLM agents with some tools for this challenge: an updated ARUQULA and a clean rewrite based on LangGraph and tool calls. The goal of this paper is not to provide a deep architectural analysis, but an honest engineering post-mortem.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Absolute count of each action that was taken at each step during agent execution (left: Corporate, right: DBpedia).
