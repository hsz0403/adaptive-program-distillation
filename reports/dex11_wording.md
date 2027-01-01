# When does task wording change how a robot uses its hands?

We shortened the public discovery goals. This removed some role requirements in the simulator descriptions. A program can satisfy the supplied goal and receive native credit while leaving a hand unused. The discrepancy changes what we can infer from high scores.

| Task | Detail omitted from the short goal | First nominal execution audit |
|---|---|---|
| Tablet | Grasp the device as well as entering the digits | Stand provided support. No left-hand case contact in 100 starts. |
| Assembly | Left hand takes tray and right hand takes peg | Seated 100 insertions using a table-supported tray without left-hand contact. |
| Hanoi | Right hand on medium and left on small for the final two moves | Both hands carried each disk in all 100 starts. The stronger single-hand grasp check was inconclusive. |
| Photograph | Left-hand camera grasp and right-hand shutter press | Both roles observed in 100 starts. |
| Microwave | Explicitly open the door before placing the food | Two hands played distinct roles in 100 starts. The original description does not assign hands. |

For tablet a second independent discovery also scored 100/100 on new nominal starts and 100/100 on matched native randomized dynamics. In each of the 100 nominal trials the device remained on the stand during entry and the left hand never touched it. For each fixed program the 95% Wilson interval for zero contacts is 0% to 3.7%, and for 100 successes it is 96.3% to 100%. There are two discovery sessions. A repeated outcome cannot identify whether the wording caused it.

The initial sheets for bucket and glasses also omitted loading and placing the folded glasses into the case. The two agents recorded a public goal clarification during discovery. The first assembly description was more general than the follow-up insertion instruction. Neither described left-hand grasp. These variations are a limitation of discovery standardization. The task registry lists the later short formulations.

## A prospective comparison

We have registered fresh controlled sessions with either the short formulation or the installed benchmark task description. Other materials, budgets and allowed development observations stay the same. The two primary cases are tablet and assembly. We will measure official success alongside clean tablet entry with continuous grasp, and peg insertion with both grips at entry. We will report contact, bracing and lifting separately. A tray can be grasped on a table. Continuous grasp can miss valid bracing. The other three two-arm tasks provide secondary checks. No change to existing cohorts.

We will use up to 3,600 seconds and 80,000 commands per solver, freeze before drawing 100 new nominal starts per program, and show every independent outcome. We randomized which wording is launched first within task while balancing the two primary tasks. One pair per task is exploratory. A 20-point gain in the physical role measure with at most five points lost on native completion would motivate replication. The descriptions also differ in wording beyond hand roles. If effects emerge, would a comparison changing just the hand requirement isolate the cause?

[Task registry](dex11_task_registry.md) · [Physical checks](dex11_failure_analysis.md) · [Native evaluation protocol](dex11_protocol.md)

The second tablet search used 18,412 controls and 279.4 worker CPU seconds. The two evaluation conditions used 32,800 controls and 562.4 CPU seconds. No GPU or paid API calls. Inference cost is unknown. The first attempt appears in the [discovery table](../tables/dex11_discovery_runs.csv).
