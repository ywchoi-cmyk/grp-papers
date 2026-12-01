# ClockRace: Temporal Graph Prediction from Addressed Time-Referenced Records

- arXiv: https://arxiv.org/abs/2611.35910  (v1, submitted 2026-11-26, updated 2026-11-26)
- Authors: Tero Keski-Valkama
- Categories: cs.LG, cs.SI
- Collected: 2026-12-01 (KST)

## Abstract

Temporal graph benchmarks reward models that keep the right evidence about who interacted with whom, and when. We present ClockRace, a family of temporal graph predictors whose state is a set of sparse records addressed by the entities, pairs and relations that later queries name. Each record holds a few numerical history values and a time reference. An interaction updates only the records it addresses, and a query brings the records of its source and its candidates to the query time. Candidate-specific causes read these records, a small learned map turns each read into a hazard, and the prediction is the race among the candidates: the probability that a candidate's clock fires first, which is a softmax over log-hazards. On link, heterogeneous and knowledge-graph tasks, training draws each race's competitors from the training data by the rule the benchmark uses to sample its negatives. On 14 datasets of TGB and TGB 2.0, covering node affinity, link prediction, and heterogeneous and knowledge-graph forecasting, the mean test score over five seeds exceeds the best posted test score on each of these leaderboards, as read on 24 November 2026, and every seed exceeds it. Margins range from +0.002 MRR on tkgl-polecat to +0.46 MRR on thgl-myket. The models use no per-node embeddings, train 2,039 to 81,178 parameters, and run on one CPU thread per seed, or one GPU for the 1.2-million-entity tkgl-wikidata.

## Figure 1

![Figure 1](fig1.png)

Figure 1: ClockRace. Interactions update only the records they address (pair, destination, source, relation-addressed families). A query reads the records of its source and of each candidate, transported to the query time, from interactions strictly earlier than the query. Learned maps turn the reads into cause hazards, and the candidates race.
