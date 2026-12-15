# QuERA: LLM-Augmented Selective Noise Detection for Cost-Aware Knowledge Graph Quality Assurance

- arXiv: https://arxiv.org/abs/2612.22469  (v1, submitted 2026-12-14, updated 2026-12-14)
- Authors: Haji Gul, Piotr Koniusz
- Categories: cs.LG, cs.AI
- Collected: 2026-12-15 (KST)

## Abstract

Knowledge graphs (KGs) support many applications, such as question answering, recommendation systems, and retrieval-augmented generation. However, they often contain semantic noise, which refers to incorrect but seemingly reasonable facts (triples). Detecting these errors at scale is difficult because manual verification requires significant time. Although tri-embedding ensembles such as TREND (Tri-embedding Noise Detection) improve automated detection, they have various limitations: (i) they rely only on structural embedding signals and overlook the world knowledge captured by large language models (LLMs); (ii) they produce uncalibrated scores and cannot express uncertainty; and (iii) they require manual review of all flagged triples, keeping review costs proportional to the number of flagged triples. This study introduces QuERA, a neuro-symbolic detector that combines LLMs with KG reasoning. QuERA (a) combines KG embeddings with a retrieval-augmented LLM-based evidence verifier, (b) estimates the probability of noise and the level of uncertainty using a deep ensemble, and (c) uses a selective-routing strategy to forward only uncertain triples for further review. QuERA is evaluated on FB13 and WN11 using 10%, 20%, and 40% injected semantic noise. It achieves an average detection accuracy of 90.7%, outperforming TREND (87.1%) and KG-BERT (86.4%), with greater improvements at higher noise levels. It also reduces the Expected Reliability Error from 8.7% to 2.3%, nearly halves the Area Under the Risk-Coverage Curve (AURC) from 0.062 to 0.030 compared with a confidence-based approach, and reduces the number of triples requiring review by 60-68% while maintaining high KG accuracy after review. QuERA thus advances cost-aware, trustworthy KG quality assurance and operationalizes the LLM-based validation direction that prior work identified as future research.

## Figure 1

![Figure 1](fig1.png)

Figure 1: QuERA architecture: KGE encoders and an LLM verifier extract triple features,
