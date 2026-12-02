# Constraint-Gated Recommendation for Patient-Oriented Health Recommender Systems: A Unified Formal Framework and a Simulation Study

- arXiv: https://arxiv.org/abs/2612.01939  (v1, submitted 2026-12-02, updated 2026-12-02)
- Authors: T. V. Afanasieva
- Categories: cs.IR
- Collected: 2026-12-02 (KST)

## Abstract

Health recommender systems (HRS) that address patients and lay users directly must produce recommendations that are not only relevant but clinically safe and explainable, often for users with little or no interaction history. The recommender-systems literature offers three formulations of the recommendation task - rating prediction, learning to rank, and semantic search in a knowledge model - but they are usually described with incompatible notation and evaluated with different criteria, which makes it hard to decide how to combine them in a patient-oriented system. This paper makes three contributions. First, we restate the three formulations in a single notation and compare their inputs, objectives, quality criteria, cold-start behaviour and safety guarantees. Second, we propose a constraint-gated hybrid (CG-Hybrid) in which hard clinical constraints from a knowledge base define the admissible candidate set, and a fuzzy knowledge utility and a pairwise learning-to-rank model are fused only inside that set. Third, we evaluate the framework in a fully synthetic simulation of 2,000 patients and 120 lifestyle-recommendation items with five contraindication rules. Across five seeds, CG-Hybrid reached NDCG@5 = 0.884 0.005 with no contraindicated items in the top five, against 0.674 0.009 and 6.5 % unsafe items for an unconstrained pairwise ranker and 0.603 0.021 for a knowledge-only recommender. Using the same knowledge utility as a soft score without the gate still left 7.0 % contraindicated items, so safety came from the gate rather than from the knowledge utility itself. The guarantee held only as far as the knowledge base was complete: removing one rule raised the share of contraindicated items to 1.5 %. The gated hybrid concentrated recommendations in fewer categories than the unconstrained ranker; a simple category quota restored diversity at a cost in NDCG.

## Figure 1

![Figure 1](fig1.png)

Figure 1. Architecture of the constraint-gated hybrid recommender (CG-Hybrid).
