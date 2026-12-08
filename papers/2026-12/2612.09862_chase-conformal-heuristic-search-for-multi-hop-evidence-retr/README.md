# CHASE: Conformal Heuristic Search for Multi-hop Evidence Retrieval on Knowledge Graphs

- arXiv: https://arxiv.org/abs/2612.09862  (v1, submitted 2026-12-06, updated 2026-12-06)
- Authors: Duong Hien Chi Kien, Huynh Thanh Trung
- Categories: cs.AI, cs.IR
- Collected: 2026-12-08 (KST)

## Abstract

We study bounded-hop evidence retrieval on knowledge graphs, where a system returns answer entities with evidence walks and aims for the set to contain at least one correct answer with probability at least $1-α$. Graph search prunes branches irreversibly: local per-hop calibration can accumulate errors, while post-hoc conformal filtering after a fixed beam is capped by beam recall. We introduce CHASE, a conformal heuristic search method whose question-level nonconformity score is the smallest pruning threshold at which search reaches a gold answer. For a state-based scorer, this score is computed exactly by a bottleneck dynamic program over graph states, enabling calibrated pruning inside search with one exchangeable score per question. The guarantee is standard marginal split-conformal coverage under exchangeability, but it cannot exceed the $H$-hop reachability ceiling and abstains when the requested level is not certifiable. On WebQSP, CWQ, and BioHopR with $H=2$, exchangeable re-split coverage tracks the target within 0.5 percentage points above the Hit@1 floor. Same-scorer comparisons isolate set construction: every statistically significant comparison against UaG-style variants and wide CPR-style beams favors CHASE, while narrow beams trade smaller sets for a hard recall cap. Sets can grow near the reachability ceiling, e.g., CWQ at an 80% target. Conformal training reduces APSS by 20-59%, and pruned search exactly matches unpruned DP output while visiting 3-27x fewer DP states with zero LLM calls.

## Figure 1

![Figure 1](fig1.png)

Figure 1. Overview of CHASE. A factorized state-based scorer assigns step and stop scores; the bottleneck DP computes the smallest
