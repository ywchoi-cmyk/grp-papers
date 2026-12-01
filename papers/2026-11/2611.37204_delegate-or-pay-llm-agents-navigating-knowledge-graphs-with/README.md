# Delegate or Pay: LLM Agents Navigating Knowledge Graphs with Decision Models

- arXiv: https://arxiv.org/abs/2611.37204  (v2, submitted 2026-11-27, updated 2026-11-30)
- Authors: Riccardo Terrenzi, Serkan Ayvaz
- Categories: cs.IR, cs.AI
- Collected: 2026-12-01 (KST)

## Abstract

In agentic knowledge graph question answering (KGQA), an LLM agent finds the answer to a question by navigating the graph step by step, reading the relations of each entity it visits and the facts they lead to. Since the LLM both directs the search and reads everything it returns, it carries the whole load on its own. Yet much of this load results in wasted tokens, because many entities have hundreds of relations, and choosing the ones that fit the question is often too trivial to deserve an expensive LLM. Existing approaches still leave these choices to the LLM and only control how much it reads, either pruning the candidates at the risk of discarding the answer, or showing them all and paying for every token. We propose a third option and delegate the choices to a decision model. Such a model is well suited to this task, as it understands the context like an LLM and chooses among given options, such as which relation fits or whether a row meets a condition, at a fraction of the cost. In our agent, an LLM navigator plans the search through four tools and sees only a compact summary of each result, while the decision model behind the tools does the reading. Evaluations on four Freebase benchmarks indicated that our agent achieves performance comparable to Search-on-Graph, the strongest training-free agent, while its LLM reads 4 to 6 times fewer tokens. The larger the neighborhoods it explores, the larger the saving.

## Figure 1

![Figure 1](fig1.png)

Figure 1: The agent on a WebQSP test question (WebQTest-306), one column per step. Each card of the navigator (top) shows what the navigator sees, the question and topic entity a1 or the result of the previous step, and the tool it then calls. The workspace (middle) turns the call into options (left box), asks the decision model (bottom) to choose among them, and builds the next object from its answer (right box); only a compact summary of this object returns to the navigator (grey arrows), as input to its next call. The decision model ranks the 199 relations of Inter Milan, judges each of the 73 manager records against the condition and keeps 3, then selects the latest; finish needs no decision-model request, since the workspace checks that the answer occurs in the cited evidence. The navigator never sees the relation list or the 73 records. Bars show the decision model’s probabilities. Relation names are shown without their domain prefix (such as soccer.).
