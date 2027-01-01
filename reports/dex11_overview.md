# How far can heuristic learning go in dexterous manipulation?

## 1 January 2027 · First nine frozen policies

Nine of 11 tasks have audited nominal and native randomized evaluations. Each frozen controller scored 100/100 per condition, with a 95% Wilson interval of 96.3% to 100%. Two tasks await their first blind scores. The controlled study asks whether isolated coding agents can discover contact-rich manipulation through their own simulator experiments. Agents used privileged state, no demonstrations and no runtime model calls. We expected exact geometry to aid alignment. The strongest uncertainty concerns manipulation under imperfect sensing and how reliably another agent can discover a solution.

| Task | Nominal | Native dynamics | Physical review |
|---|---:|---:|---|
| pick_bucket | 100/100 | 100/100 | loaded and lifted |
| fold_glasses | 100/100 | 100/100 | folded and released |
| bimanual_assembly | 100/100 | 100/100 | one hand insertion |
| hammer_nail | 100/100 | 100/100 | impacts verified with fingertip overlap |
| bimanual_microwave_cook | 100/100 | 100/100 | two hand sequence |
| bimanual_unlock_ipad | 100/100 | 100/100 | stand supported entry |
| bimanual_hanoi | 100/100 | 100/100 | joint carry |
| bimanual_photograph | 100/100 | 100/100 | coordinated capture |
| water_plant | 100/100 | 100/100 | trigger and forward aim |

The nominal score averages 100% across nine evaluated tasks. Nine of 11 have a native completion, and the same nine exceed each point-estimate threshold of 10%, 50%, 80%, 90% and 95%. Mouse and tongs remain unscored in this release. Both missing conditions and negative findings are retained. These are results of one solver per task. There are no independent rediscovery estimates yet.

## Why the ceiling needs scrutiny

Microwave cooking, photography and Hanoi show coordinated two-hand behavior. Assembly and tablet entry reached the native goal with one active hand. Hammer impacts were real in the simulator, with substantial fingertip overlap. The matched difference in official success was zero for every nominal versus dynamics pair. The paired bootstrap is degenerate under this ceiling. It cannot demonstrate equivalence. We verified 100 distinct nonrobot initial states per task, matched across physics conditions. A development audit found that shared random seeds can make table height a perfect predictor of a physical parameter in all 11 tasks. No evidence yet establishes whether a controller uses this association. 

All main programs were frozen before drawing 100 fresh scenes per task. Solver isolation used separate contexts and directories on a shared filesystem. Development stopping times could indirectly reveal success. The preflight inactive-hand check never scored across two scenes and a repeat per task. It is too small for a comparative baseline. We do not compare these privileged observations with RGB-only policies.

The 28 verified evaluation batches shown in this release used 1,622,323 controls and 15,609.7 measured CPU seconds, including policy execution. No GPU or separately paid API service. Model inference usage and prices are unknown.

Test whether the same controllers succeed with independent dynamics streams, degraded measurements and missing feedback. Evaluate the original discovery checkpoints on new starts. Investigate lower-contact-depth hammering separately.

For review, should fixture-supported completion count toward coordinated dexterity? How should contact depth and scripted interactions qualify the official score? What is a fair physical robustness comparison under coupled randomization?

[Full matrix](../tables/dex11_main_results.csv) · [Protocol](dex11_protocol.md) · [Task registry](dex11_task_registry.md) · [Preflight](../tables/dex11_preflight.csv) · [Initial release](dex11_capability_frontier.md) · [Physical review](dex11_failure_analysis.md) · [Randomization finding](dex11_generalization.md) · [Costs](dex11_costs.md)
