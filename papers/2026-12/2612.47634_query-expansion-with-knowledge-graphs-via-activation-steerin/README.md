# Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers

- arXiv: https://arxiv.org/abs/2612.47634  (v1, submitted 2026-12-30, updated 2026-12-30)
- Authors: Seungwon Ha, Mujeen Sung, Donghee Choi
- Categories: cs.IR, cs.AI, cs.CL
- Collected: 2027-01-01 (KST)

## Abstract

Query expansion helps retrieval by adding external knowledge to the query. Knowledge graphs (KGs) offer such knowledge as individual facts. However, expansion knowledge is often appended to the query. The appended text can dilute the original query and cause query drift, a shift away from the original intent. Gains are therefore unstable, and performance degrades on many queries. Existing KG-based query expansion methods share this problem: they condense the retrieved facts into a single passage that is appended to the query or interpolated with its embedding, and they either disturb the query or bring only small gains. We propose KG-Steer, a novel training-free method that uses activation steering to add KG knowledge to the query inside the retriever instead of in its input. For each query, KG-Steer groups retrieved triples into knowledge units and asks a large language model to score how useful each unit is for retrieval. KG-Steer then builds one steering vector per unit and adds the score-weighted sum of the vectors to the retriever's hidden representation of the query. On four benchmarks with four dense retrievers, KG-Steer achieves the best retrieval score in 12 of 16 settings and the best robustness index, which compares the numbers of improved and degraded queries, in 12. Appending the same knowledge as text is less effective in most settings, which shows that how the knowledge is added matters, not only what is added.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Two ways to expand a query with the same selected KG knowledge (MuSiQue, BGE-large). Left: on one question (text abridged), Text Concat. loses the two gold passages that the original query finds, and KG-Steer keeps both and finds the third. Right: over all 800 test questions, Text Concat. moves the query farther from the original query and gains less Recall@5.
