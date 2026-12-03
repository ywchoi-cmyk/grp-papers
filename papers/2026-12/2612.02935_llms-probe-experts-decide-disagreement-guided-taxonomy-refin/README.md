# LLMs Probe, Experts Decide: Disagreement-Guided Taxonomy Refinement

- arXiv: https://arxiv.org/abs/2612.02935  (v1, submitted 2026-12-03, updated 2026-12-03)
- Authors: Mengyang Qiu, Yang Gu, Jungyeul Park
- Categories: cs.CL
- Collected: 2026-12-04 (KST)

## Abstract

Annotator disagreement is usually treated as noise, even though its recurrence can signal defects in the annotation taxonomy itself. Finding and repairing such defects is labor-intensive, because each revision cycle traditionally requires a new round of human annotation. The present study introduces Disagreement-Guided Taxonomy Refinement (DGTR), an expert-led method that treats recurrent disagreement among large language models (LLMs) as diagnostic evidence for revising the taxonomy. Multiple LLMs independently annotate the same data, recurrent disagreements are diagnosed, and experts revise the taxonomy and record each revision's expected effect before re-annotation. The method was tested in a controlled retrospective case study, in which five LLMs labeled the same learner edits under three existing versions of a Chinese learner grammatical error taxonomy. Agreement among the five models rose from Fleiss' $\kappa$ = 0.52 to 0.72 on the development set, and the increase held on the test set. In a blind check of the final version, two experts agreed on the major label layers, and model labels largely agreed with their consensus. The findings suggest that LLM disagreement offers scalable, systematic evidence for taxonomy development, with experts deciding which distinctions are worth keeping.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Agreement among the five models on the full label, with 95% bootstrap confidence intervals.
