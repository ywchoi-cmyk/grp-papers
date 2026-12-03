# A General Framework for Post-Hoc Predictive Distributions on Fixed Regression Models via Local Error Distributions

- arXiv: https://arxiv.org/abs/2612.02727  (v1, submitted 2026-12-03, updated 2026-12-03)
- Authors: Breno Freitas, Youcef Msaid, Tiago A. Almeida
- Categories: cs.LG
- Collected: 2026-12-04 (KST)

## Abstract

Accurate regression uncertainty quantification requires predictive distributions, but deployed point models are often unavailable for retraining, and interval-only procedures do not return one. We introduce Non-parametric Local Error Distributions (NLED), a localizer-agnostic post-hoc framework that augments any fixed continuous predictor $M$ with a sample-based predictive distribution. Given a calibration set, NLED estimates a local empirical CDF of signed residuals around each query in a representation $Z=\phi(X)$ and shifts it by $M(x)$, using nearest-neighbor, kernel, forest, or matching localizers within a single construction; fixed-taxonomy residual calibration arises as the coarse-localizer special case. One fit yields a full predictive CDF and locally adaptive, potentially asymmetric intervals at every level, without likelihood assumptions or retraining $M$. Under stated regularity conditions we bound query-specific CDF error by representation loss, locality bias, and finite-neighbor sampling, and show that the $k$-NN specialization attains the known minimax CRPS rate in representation space. An optional conformal predictive-system layer adds finite-sample marginal validity. Across 26 datasets and five outer folds, NLED matches per-fold-tuned fixed-taxonomy calibration in CRPS without predefining a taxonomy, and returns finite intervals at every reported level where the taxonomy-based comparator does not; unconstrained retrained distributional models remain preferable when the point model may be replaced.

## Figure 1

Figure 1: 추출 실패 (PDF 참조)
