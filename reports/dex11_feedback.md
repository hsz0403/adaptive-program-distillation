# Which parts of a successful motion are necessary?

## Two arms, two different questions

Do both arms contribute to success? Does the controller require updated object readings? We originally expected both command streams to matter in microwave, Hanoi and photography, where both hands made contact in distinct roles. We also expected right-hand-only replay to work in tablet and assembly. These are exploratory predictions made after the first nominal contact audit and before the interventions.

We replayed the same commands on the first 20 matched starts for each frozen two-arm program. We replaced one arm’s command stream by its initial configuration while the other continued its recorded motion. The normal replay reproduced all 100 outcomes and every measured pose to within numerical tolerance. The remaining arm could not replan.

| Task | Unchanged replay | Hold left still | Hold right still |
|---|---:|---:|---:|
| Assembly | 20 | 20 | 0 |
| Tablet | 20 | 20 | 0 |
| Microwave | 20 | 0 | 0 |
| Hanoi | 20 | 0 | 0 |
| Photography | 20 | 0 | 0 |

Each entry is out of 20. A 20/20 result has a 95% Wilson interval of 83.9% to 100%. A zero has an interval of 0% to 16.1%. For three tasks, suppressing either arm caused all 20 starts to fail, above our descriptive threshold of ten losses. This shows that those recorded motions need actions from both arms. A different policy might accomplish the task using one. Immobilizing an arm can also cause physical interference. One microwave ablation produced a 12.4 mm peak contact depth.

## Object updates have a different effect

The initial object state can be essential even when later readings add little. The table reports the first completed set of five previously frozen policies on their first 20 matched starts. The continuing feedback arms use live robot state throughout. The initial-scene ablation holds all other readings, including articulation, at their initial values. The delayed observation is 100 ms old. The wrong scene supplies contemporaneous object readings from another episode. The transferred commands came from that same donor.

| Task | Full | Initial scene only | 100 ms delay | Wrong scene | Transferred commands |
|---|---:|---:|---:|---:|---:|
| Bucket | 20 | 20 | 20 | 10 | 10 |
| Assembly | 20 | 0 | 20 | 0 | 0 |
| Hammer | 20 | 0 | 20 | 1 | 1 |
| Microwave | 20 | 20 | 20 | 1 | 1 |
| Water | 20 | 8 | 20 | 5 | 5 |

* The microwave motion needs both sets of arm commands. Fixing the object readings after initialization produced no command differences above 0.000001 on any start. Substituting an unrelated scene or its commands lost 19 of 20 successes. This is consistent with tailoring the motion to initial geometry.
* Bucket commands changed on all 20 starts without any loss in the native score. Action dependence alone is weak evidence of useful correction.
* Assembly and hammer lost all successes with the initial scene alone. Water lost 12 of 20, a decrease of 60 percentage points with a 95% paired interval of 40 to 80 points. All three remained successful with delayed readings. A few well-timed measurements might suffice.
* A temporary observation error during commands 100 through 149 changed no actions above the diagnostic threshold for these five programs. This intervention provides no evidence of recovery. The time window could miss every important observation.

Both full execution and exact same-scene playback reproduced every original result. We used 10,000 bootstrap samples of matched starts. Wrong-scene and command donors swap within ten nonoverlapping pairs per task, so their paired intervals resample donor pairs. Individual Wilson intervals are descriptive for those dependent conditions. Uniform differences give degenerate bootstrap intervals. The other six task families remain outside this first feedback table. These results use one program per task and no family-wide error guarantee.

The arm intervention used 255,407 control steps and 2,628.6 CPU seconds. The five-task observation study used 689,239 control steps and 7,552.7 CPU seconds, including its replay checks. Separate audits are excluded. No accelerator or extra paid model service. Discovery inference costs remain unknown.

Next we will vary the refresh rate and isolate measurements before and after grasp. Does object feedback matter under actual physical disturbances? Should a successful coordination benchmark require evidence from an intervention on both arms in addition to the native task outcome?

[Arm outcomes](../tables/dex11_arm_roles.csv) · [Paired observation interventions](../tables/dex11_feedback.csv) · [Hand roles and task wording](dex11_wording.md)
