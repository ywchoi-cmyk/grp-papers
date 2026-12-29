# TurkicLex: A Lexical Knowledge Graph for the Turkic Languages

- arXiv: https://arxiv.org/abs/2612.41561  (v1, submitted 2026-12-24, updated 2026-12-24)
- Authors: Sherzod Hakimov
- Categories: cs.CL
- Collected: 2026-12-29 (KST)

## Abstract

We present TurkicLex, an open lexical knowledge graph for the Turkic languages. It combines 97 publicly available resources, such as Wiktionary, wordnets, bilingual dictionaries and cognate lists. Words are joined across sources and scripts, and a small set of rules adds concept links and translations between Turkic languages. The graph has 1.90 million entries in 32 Turkic varieties and 4.91 million translations from the sources. We test it in three experiments. On an expert list of basic words in 23 languages, it gives the correct word for 75% of the concepts, and the best of three LLMs for 65%. As a dictionary for translation with LLMs, it improves the translations where a model has a low score, but not in the other cases. In topic classification, training data that is translated with the graph helps a classifier for languages that are not in its pre-training data. The experiments show that the graph is most useful for languages that current models do not know well.

## Figure 1

![Figure 1](fig1.png)

Figure 1: The overall architecture of TurkicLex. The input resources are converted and normalised, merged into one graph, and extended by inference. A round is kept only if its links agree with a reference often enough.
