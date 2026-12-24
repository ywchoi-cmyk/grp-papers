# maPO-Exec: An Execution Ontology for Efficient Multi-Agent Plan Execution and Fault Diagnosis

- arXiv: https://arxiv.org/abs/2612.38064  (v1, submitted 2026-12-22, updated 2026-12-22)
- Authors: Bharath Muppasani, Biplav Srivastava, Vignesh Narayanan
- Categories: cs.RO, cs.AI, cs.MA
- Collected: 2026-12-25 (KST)

## Abstract

Plans for multi-robot systems are computed using idealized models of both the robot and the environment, but they are executed by physical robots that turn and drive at different speeds in dynamic environments, and sometimes fail. The team must find out what went wrong when a robot fails and repair its plan online when new, unaccounted obstacles appear. Both tasks depend on a record of how execution departed from the plan, and on whether each departure was observed, derived by a rule, or inferred under a model, which we call its epistemic status. Execution logs typically do not make this distinction, and existing ontologies describe plans or single robots, not how a team executes a joint plan. We introduce maPO-Exec, an execution ontology for multi-robot systems whose agents advance in common time steps. For each run, source readers map the logs to maPO-Exec terms, and inference rules derive new facts from them. Together, these facts form the run's execution graph, a knowledge graph that instantiates maPO-Exec. Every fact in the graph, from the timing of a step execution to the cause of a robot's stop, is annotated with its epistemic status. We evaluate maPO-Exec on multi-robot path finding, on 59 hardware runs and in the Gazebo simulator, through two uses of the same execution graph. (i) In online repair, the graph supplies the controller's synchronization policy and the cost of turning, and across 40 cases in which a box blocks a planned path, the repair removes 68% of the delay that a blocking obstacle adds under a local repair policy. (ii) In fault diagnosis, rules over the graph identify the faulty robot and the type of 56 of 60 injected faults without an alarm on any fault-free run. These results show that a structured record of execution not only documents a run for review but also closes the feedback loop, allowing a team to repair its plans and diagnose its faults.

## Figure 1

![Figure 1](fig1.png)

Figure 1: Source readers map the logs of a run to maPO-Exec terms, rules derive new facts, and each fact is stored in the layer of its epistemic status. Repair reads knowledge from the graphs of earlier runs and writes its decisions back; diagnosis records its evidence and the causes it rejected.
