# OPINE-World: Programmatic World Modeling with Ontology-error-Prioritized Interactive Exploration for ARC-AGI-3

- arXiv: https://arxiv.org/abs/2607.01531  (v1, submitted 2026-12-03, updated 2026-12-03)
- Authors: David Courtis, Wenhao Li, Scott Sanner
- Categories: cs.AI, cs.LG
- Collected: 2026-12-04 (KST)

## Abstract

Learning a useful world model from minimal interaction is central to building agents that adapt to unfamiliar tasks. Programmatic world modeling approaches such as WorldCoder quickly learn transition models when given pre-supplied symbolic representations; however, such approaches are insufficient when the symbolic representation and goal are unknown and continually changing, and are intractable under large action spaces due to rigid planning heuristics. Extending the programmatic world modeling approach, OPINE-World additionally maintains an abstracted representation in which provisional objects, incomplete causal explanations, and unresolved interactions can exist in a Bayesian, exploration-centric hypothesis space. This enables learning an unknown, dynamically evolving state, transition, and goal. Exploration and program revision share this evolving abstraction, allowing new evidence to revise both the hypothesized mechanics (transition and reward behaviors) and their implementation. ARC-AGI-3 presents this open-world problem as a general-intelligence learning benchmark. Through our OPINE-World model learning paradigm, we improve the Relative Human Action Efficiency score of Claude Opus 4.8 high from 1.5% to 78.4% and GPT-5.5 high from 0.5% to 84.3% on the ARC-AGI-3 benchmark.

## Figure 1

![Figure 1](fig1.png)

Figure 1: The OPINE-World loop. The goal-directed agent acts in the live game and records each transition in a shared buffer. The world-model agent rewrites an object-centric program from the buffer, and the program is admitted only when it reproduces every recorded transition exactly. After a level has been cleared, a planner searches the admitted model, and its plan is executed one step at a time, with any mismatch returning a counterexample to the buffer. The ontology error ηt steers where the agents look next, and a periodic critic challenges the fitted model.
