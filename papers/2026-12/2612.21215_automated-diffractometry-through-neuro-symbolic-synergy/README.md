# Automated Diffractometry Through Neuro-Symbolic Synergy

- arXiv: https://arxiv.org/abs/2612.21215  (v1, submitted 2026-12-13, updated 2026-12-13)
- Authors: Redad Mehdi, Matthew A. Willard, Roger H. French, Frank Ernst, Ozan Dernek
- Categories: cond-mat.mtrl-sci, cs.LG
- Collected: 2026-12-15 (KST)

## Abstract

Can a machine be trained effectively on simulated diffractograms to evaluate real ones, without a single labeled experimental frame? We hypothesize that a neural network combined with a physical model can perform comparably to conventional Rietveld refinement, achieving more than either part alone. A neural network is fast, but does not check the diffractograms that its predicted parameters imply. A physical model can calculate diffractograms and refine parameters, but needs starting values. To combine these strengths, we build a neuro-symbolic model. Its neural network (the encoder), trained on simulated diffractograms, predicts the physical parameters of a diffractogram. Its physical model (the symbolic decoder) calculates the diffractogram from them, using a differentiable transcription of the equations in the Rietveld software GSAS-II. Each simulated diffractogram is captured in an ontology-grounded causal knowledge graph alongside its forward-model parameters. We apply this approach to 2D synchrotron diffractograms of Ti-6Al-4V. From the mismatch between real and calculated diffractograms, we quantify the relative error contributions of encoder and decoder. The mismatch is also a label-free training signal that lets the encoder adapt to real diffractograms until it fits them as well as a reference Rietveld refinement. Training through the decoder also makes the encoder more accurate than training on labels alone, because the decoder penalizes unphysical parameter combinations whose Bragg peak positions, widths, or intensities fail to match the pattern. When conventional refinement is still preferred, starting it from the encoder's predictions makes it converge fast. Our results support this hypothesis. This neuro-symbolic synergy enables automated analysis of large (e.g. in-situ synchrotron) data sets without refining a single diffractogram by hand.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Diffraction of a primary X-ray beam under the conditions of a synchrotron experiment..
