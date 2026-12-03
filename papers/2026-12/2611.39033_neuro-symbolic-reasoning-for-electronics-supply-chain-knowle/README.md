# Neuro-Symbolic Reasoning for Electronics Supply Chain Knowledge Graphs

- arXiv: https://arxiv.org/abs/2611.39033  (v1, submitted 2026-12-03, updated 2026-12-03)
- Authors: Fatemeh Elhambakhsh, Arquimedes Canedo, Arun Ramamurthy, Hyunjee Jin, Aleksandar Bradic, Hyunwoong Ko
- Categories: cs.LG, cs.CE
- Collected: 2026-12-04 (KST)

## Abstract

Electronics procurement asks whether a part will be in stock, whether an offer will keep an active lifecycle status and whether searches for a part will exceed a threshold in the coming weeks. The relevant data are large tables of part searches and offer listings, observed sparsely, in which most states persist between observations. We construct a temporal property graph of component availability from 632 million search records, with billions of versioned offer states and daily search edges, and read it as thresholded temporal atoms: a stock or lifecycle state of a part or offer on a target day, or a search count over a window, as seen from a weekly anchor. We forecast the unobserved atoms with a temporal extension of a neural Markov logic network whose rules, recurrent graph encoder and change-weighted objective are defined over time. On a slice with 0.4 million entities and 178 million temporal facts, one inference pass scores the 32.7 million atoms of three held-out weeks in 16.5 seconds. We evaluate three tasks separately. In classification of all test atoms, the last observation agrees with more than 90 percent of held-out labels, so a persistence reference stays slightly ahead on discrimination, while our model has less than half its negative log-likelihood. In filtered ranking, with ties counted against the scorer, our model doubles the mean reciprocal rank of persistence. In the detection of changes that the last observation misses, such as a stockout, measured on a sample enriched for errors of that reference, our model reaches an AUC-ROC of 0.61 on these errors against 0.55 for a large language model agent querying the graph with Cypher and 0.51 for a raw value rule, while the agent is more accurate where the reference is right.

## Figure 1

![Figure 1](fig1.png)

Figure 1. The distributor–part data. (a) Distributors per part, complementary CDF. (b) Share of distributor–part pairs by number of months observed. (c) Distinct days and observations per series, complementary CDF, from a 1/256 query-sampled panel. (d) Probability that stock changes, falls to or recovers from zero, by time since the previous observation.
