# Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design

- arXiv: https://arxiv.org/abs/2612.40937  (v1, submitted 2026-12-24, updated 2026-12-24)
- Authors: Jinsu Ra, Sunwoong Yang, Namwoo Kang
- Categories: cs.AI
- Collected: 2026-12-28 (KST)

## Abstract

Aircraft conceptual design requires deriving a consistent set of design variables from partly qualitative stakeholder requirements. Existing sizing and multidisciplinary design frameworks generally assume that this derivation is complete, leaving the process insufficiently structured and difficult to trace. This study presents a large language model (LLM) multi-agent framework employing the house of quality (HoQ) to explicitly assess requirement-to-design relationships and prioritize design decisions. The framework integrates an aircraft reference library and engineering knowledge retrieved from a knowledge graph (KG) to sequentially determine quantitative design variables. An anonymized leave-one-out cross-validation protocol with aircraft-family exclusion is adopted to mitigate information leakage without requiring control over LLM pretraining. Evaluations cover in-distribution (ID) business jets, commercial and military transports, and out-of-distribution (OOD) unmanned aircraft. Under ID conditions, the framework achieves a median prediction error of 9.6%, outperforming Raymer based methods and remaining competitive with the data driven method. Under OOD conditions, the framework achieves a median prediction error of 43%, compared with 102% for the data driven method. Its relative advantages become more apparent when suitable reference aircraft are scarce or underlying design relationships differ. Ablation studies highlight the complementary roles of individual components, with the HoQ supporting prediction completeness and KG retrieval enhancing engineering design reasoning. Evaluations using commercial LLMs demonstrate applicability across different models. The framework establishes a systematic, traceable, and repeatable design procedure for translating stakeholder requirements into aircraft design specifications with reduced reliance on manual engineering effort.

## Figure 1

![Figure 1](fig1.png)

Figure 1: House of Quality (HoQ) Construction Process for Aircraft Conceptual Design. (1) Customer requirements and their target values are specified. (2) Competitor aircraft with similar requirements are retrieved, and their requirement values and corresponding design variable values are populated in the HoQ. (3) Relationships between customer requirements and target design variables are evaluated using scores of 0, 1, 3, and 9, representing no, weak, moderate, and strong relationships, respectively, with positive and negative signs indicating direct and inverse relationships. (4) The signed relationship scores are aggregated for each target design variable, and the variables are prioritized in descending order of their absolute aggregated scores to determine the design sequence.
