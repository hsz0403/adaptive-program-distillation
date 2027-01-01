# First blind evaluations of privileged state policies

Historical first release. See the [latest results](dex11_overview.md) and [completed physical review](dex11_failure_analysis.md).

## Question and evidence

Can an independent coding agent discover reliable manipulation from a simulator without demonstrations? We expected precise geometry to help with alignment, with greater uncertainty about contact and tool use. Five of 11 tasks have verified nominal results. Each scored 100/100 on held-out starts and 100/100 under native dynamics randomization. The 95% Wilson interval for each proportion is 96.3% to 100%. Physical audits and independent discovery replications remain open.

| Task | Nominal | Native dynamics | Source bytes | Median µs | p95 µs |
|---|---:|---:|---:|---:|---:|
| pick_bucket | 100/100 | 100/100 | 4578 | 287.7 | 498.8 |
| fold_glasses | 100/100 | 100/100 | 5779 | 149.1 | 325.0 |
| bimanual_assembly | 100/100 | 100/100 | 5662 | 640.4 | 819.9 |
| hammer_nail | 100/100 | 100/100 | 2690 | 499.4 | 714.5 |
| bimanual_microwave_cook | 100/100 | 100/100 | 4403 | 173.4 | 195.5 |

The nominal macro-average is 100% over the five evaluated tasks. All five clear one native success and the 10%, 50%, 80%, 90% and 95% point-estimate thresholds. Six tasks are missing from this release. Physical verification is pending for all five. We cannot infer population reliability of discovery from one solver per task.

## Design and uncertainty

Track A allowed 3,600 elapsed seconds and at most 80,000 commands per independent solver. The agents received task descriptions, state, nominal geometry and development trajectories. They could see episode length. Official scoring was withheld. We sealed the development selection before generating 100 new scenes per task and paired the seeds across conditions. Nominal and native randomized physics use the same executable and 50 Hz interface. We verified stored trajectory digests, action finiteness, lengths and final official flags. Zero controller errors occurred. Latency is measured inside the actor on nominal starts.

An inactive hold had zero successes in preflight with only two distinct scenes per task. The samples were too small for a matched comparison. The native dynamics contrast was zero on every pair. A paired bootstrap collapses to zero in this situation and does not establish equivalence. The per-condition Wilson intervals describe uncertainty across starts. Shared random streams could couple physical changes to visible geometry.

## Early measurement stress tests

Each of the first four tasks in the table also scored 100/100 with persistent 1 mm and 1 degree pose error. Bucket and glasses each scored 100/100 with fresh errors of the same magnitude each step. Each interval is 96.3% to 100%. These are secondary paired measurements of the same 100 starts per task. Bias and noise are separate conditions. The matrix noisy column describes time-varying errors. Empty cells await verification.

## Interpretation and open review

The assembly policy uses one active hand. Its native score cannot establish coordinated two-hand manipulation. Exact object poses and limited reset variation could explain strong performance. How often does the native criterion admit a shortcut? Can a controller do as well when only the initial object pose is available? Audit motion and contacts, complete the remaining blind evaluations, then challenge the same frozen policies with decoupled dynamics, pose errors and feedback interventions.

The first 16 verified batches used 1,142,306 controls and 9,670.9 measured CPU seconds, including actor execution and simulation. No GPU or additional paid API. Discovery, queue time and audit costs are excluded. Model usage and inference costs are unknown.

[Per-condition aggregates](../tables/dex11_evaluations.csv) · [Protocol](dex11_protocol.md) · [All 11 tasks](../tables/dex11_main_results.csv)
