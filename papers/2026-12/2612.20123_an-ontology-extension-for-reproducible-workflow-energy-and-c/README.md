# An Ontology Extension for Reproducible Workflow Energy and Carbon Accounting

- arXiv: https://arxiv.org/abs/2612.20123  (v1, submitted 2026-12-12, updated 2026-12-12)
- Authors: Yagmur Kati, Ulf Leser
- Categories: cs.DC, cs.DB, cs.DL
- Collected: 2026-12-15 (KST)

## Abstract

Workflow evidence is often scattered across repositories, traces, and monitoring systems, making computations harder to reproduce and resource use harder to compare. We extend the ontology of VIVO, an open-source research information system, with classes that separate reusable workflows and steps from their runs and step executions, and connect them with researchers and publications in a public, searchable graph. Run and step records store their resource values together with how they were obtained: method, data source, coverage, carbon-intensity source and time window. The records are also linked to code and engine versions, inputs, execution environments, and, where archived, traces. Kubernetes and Slurm collectors import cluster records into the same model. Users can follow a publication to its computational evidence and compare selected runs using means and sample standard deviations for energy, carbon, CPU time, and duration. The records follow the FAIR principles, and openly sharing them supports controlled comparisons of code or configuration changes aimed at reducing energy use and emissions. We evaluate the extension with five competency questions, answered by SPARQL queries over 100 runs on a Kubernetes and a Slurm cluster. All runs use measured node energy and grid carbon intensities matched to their run time. Step values reconcile with run values wherever both share the same accounting scope and coverage. The extension is deployed in the VIVO portal of the collaborative research center SFB 1404 FONDA. Other institutions can adopt the model through local collectors.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Definitions and execution records, with forward OWL properties shown and inverses omitted. The dashed box summarizes the values and execution context attached to run and step-execution records.
