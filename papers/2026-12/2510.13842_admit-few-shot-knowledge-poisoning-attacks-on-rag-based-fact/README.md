# ADMIT: Few-Shot Knowledge Poisoning Attacks on RAG-Based Fact-Checking

- arXiv: https://arxiv.org/abs/2510.13842  (v1, submitted 2026-12-01, updated 2026-12-01)
- Authors: Yutao Wu, Xiao Liu, Yinghui Li, Yifeng Gao, Yifan Ding, Jiale Ding, Xiang Zheng, Xingjun Ma
- Categories: cs.CL, cs.AI, cs.CR
- Collected: 2026-12-01 (KST)

## Abstract

Knowledge poisoning injects misleading content into the knowledge base of a Retrieval-Augmented Generation (RAG) system to manipulate its outputs. Prior work often assumes that poisoned passages fill the entire retrieved context. In real-world fact-checking, however, credible evidence is also retrieved, and knowledge sources dominated by misinformation would be considered unreliable. Therefore, we propose ADMIT (ADversarial Multi-Injection Technique), a black-box attack on RAG-based fact-checking that injects only a few passages into the knowledge base, a setting we call few-shot knowledge poisoning. We find that ADMIT-generated misinformation can mislead fact-checkers into producing and justifying incorrect verdicts, even in the presence of credible evidence. Such misinformation is also stylistically similar to the evidence observed by the attacker. Extensive experiments on four fact-checking benchmarks show that ADMIT is effective across domains, transfers across LLMs and retrievers, and remains effective against existing defenses. Our code is available at https://github.com/wuyoscar/ADMIT.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Comparison of attack strategies against RAG. Attacker injects malicious text (i.e., passage) into the knowledge database, then RAG answers the user query based on retrieved content from the poisoned knowledge database. Prompt Injection Attacks insert malicious instructions directly into the prompt to manipulate a predefined verdict, but often fail to induce coherent or plausible explanations from the model. General Knowledge Poisoning injects multiple malicious passages into the corpus; however, this method is easily mitigated if clean passages (i.e., gold evidence) are retrieved during inference. Few-Shot Knowledge Poisoning (Ours) introduces a single, minimal passage that not only overrides evidence but also misleads the LLM into producing the attacker’s target verdict along with a deceptive and contextually plausible justification.
