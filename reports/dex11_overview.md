# How far can heuristic learning go in dexterous manipulation?

## State-based discovery across all 11 tasks

11 of 11 tasks have verified nominal scores, with a task mean of 100.0%. Native randomized physics is verified for 9 tasks with a mean of 100.0%. These results cover one frozen discovery per task. The question is whether a coding agent can repeatedly discover convincing manipulation from a simulator and measured state. We expected geometry to aid alignment. We tested both sensitivity to hidden dynamics and the possibility that small measurement errors undermine high nominal scores.

The entries below are official successes **out of 100** per verified cell. Two types of pose error each use 1 mm displacement and 1 degree of rotation. Each policy uses paired starts across conditions. Missing scores are pending.

| Task | Nominal | Native dynamics | Fixed bias | Framewise noise |
|---|---:|---:|---:|---:|
| water_plant | 100 | 100 | 100 | 100 |
| fold_glasses | 100 | 100 | 100 | 100 |
| click_mouse | 100 | pending | pending | pending |
| pinch_tongs | 100 | pending | pending | pending |
| pick_bucket | 100 | 100 | 100 | 100 |
| hammer_nail | 100 | 100 | 100 | 100 |
| bimanual_microwave_cook | 100 | 100 | 100 | 100 |
| bimanual_unlock_ipad | 100 | 100 | 12 | 18 |
| bimanual_hanoi | 100 | 100 | pending | pending |
| bimanual_assembly | 100 | 100 | 100 | 100 |
| bimanual_photograph | 100 | 100 | pending | pending |

| Nominal threshold | One success | 10% | 50% | 80% | 90% | 95% |
|---|---:|---:|---:|---:|---:|---:|
| Tasks meeting it out of 11 evaluated | 11 | 11 | 11 | 11 | 11 | 11 |

Threshold counts use point estimates. A 100/100 result has a 95% Wilson interval of 96.3% to 100%. [All confidence intervals](../tables/dex11_evaluations.csv) describe variation across starts for fixed candidates. They do not estimate the chance of rediscovering the controller. Later attempts remain separate. The [matrix](../tables/dex11_main_results.csv) counts attempts including active replications. Its score and worker cost columns refer to the first Track A candidate.

## What the score misses

Tablet success fell from 100/100 to 12/100 under persistent pose error and 18/100 with errors resampled every step. Repeated key presses caused 77 of the 82 framewise-noise failures. [Read the contact diagnosis](dex11_tablet.md).

[Physical review](dex11_failure_analysis.md) distinguishes three demonstrations of coordinated bimanual activity from two fixture-supported, one-hand solutions. Hammer strikes were reproduced at the physics rate, with deep finger contact. A [reset audit](dex11_generalization.md) shows how the same seed for geometry and dynamics can introduce a physical proxy. Decoupled physics tests and hand-suppression replays address these possible explanations.

Agents used privileged state and received no demonstrations or scores. They could observe stopping time. Isolation was procedural on a shared filesystem. The first development selection per task was frozen before sampling held-out configurations. An inactive hand never scored during the small preflight. Its two distinct starts per task are insufficient for a matched effect estimate. We have no comparable visual policy evidence. This is an offline discovery study. Success alone does not establish post-deployment learning.

The 34 verified first-pass evaluation batches used 1,838,440 commands and 17,623.5 CPU seconds. These costs exclude discovery and audit workers. We used no GPUs or additional paid API services. Inference usage and cost are unknown.

Should a score reflect both fixture support and active two-hand coordination? How much measurement error should a reliable physical controller tolerate? Next we will test the same policies with stronger sensing errors and missing feedback, evaluate new independent discoveries and compare engineered changes on fresh starts.

[Evaluation protocol](dex11_protocol.md) · [Task registry](dex11_task_registry.md) · [Reset checks](../tables/dex11_preflight.csv) · [First results](dex11_capability_frontier.md) · [Resources](dex11_costs.md)
