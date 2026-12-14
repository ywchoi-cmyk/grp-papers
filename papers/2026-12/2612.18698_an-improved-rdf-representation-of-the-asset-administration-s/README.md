# An Improved RDF Representation of the Asset Administration Shell

- arXiv: https://arxiv.org/abs/2612.18698  (v1, submitted 2026-12-11, updated 2026-12-11)
- Authors: Stephan Grimm, Hossein Rimaz, Ken Wenzel, Maik Schoesau, Wan Li, Paulo Zanini, Andreas Neumann, Sasha Genevieve Coelho
- Categories: cs.ET, cs.DB
- Collected: 2026-12-14 (KST)

## Abstract

The Asset Administration Shell (AAS) is a framework for managing industrial Digital Twin (DT) information. Next to serializations in XML and JSON, it also supports a representation based on the Resource Description Framework (RDF). However, the initial specification of how AAS data is expressed and serialized in RDF bears various problems for pragmatic usage and clashes in parts with some fundamental principles of information representation established by the Linked Data and Knowledge Graph communities. In this paper, we identify specific representational issues that hinder the use of AAS content in RDF-based knowledge graphs and propose updates to the AAS-RDF representation to resolve them. We systematically analyze these issues, propose mitigation policies, and demonstrate their impact through experimental results and a real-world case study. By removing these impediments, we aim to increase RDF adoption within the AAS community and enable the use of standard RDF tools for querying and validating AAS-based DTs.

## Figure 1

![Figure 1](fig1.png)

Figure 1: A simple AAS with two submodels and different properties like asset name and rated power.
