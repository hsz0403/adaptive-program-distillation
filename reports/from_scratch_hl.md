# From-scratch heuristic learning

[Advisor briefing](../STATUS.md) · [Development curves as CSV](../tables/hl_learning.csv) · 30 December 2026

## Question and motivation

Can an independent coding model discover the entire high-level policy by interacting with a simulator, starting with no candidate controller, reward implementation, demonstrations or reference solutions? The earlier calibration work supplied both skills in advance.

**Hypothesis.** An agent can discover useful behavior in a bounded session. Complex manipulation may reach contact well before functional success. The five tasks have different observations, per-step costs and pass definitions.

## Results and uncertainty

| Task | Frozen | Per-run cap, time / commands | Dev commands | Selected dev score | Test score [95%] | Held-out pass rate [95%] | Run range |
|---|---|---|---|---|---|---|---|
| Finger Spin | 3/3 | 240 s / 2M | 5,496,475 | 0.881 | 0.876 [0.857, 0.893] | 0.990 [0.974, 1.000] | 0.969–1.000 |
| Finger Turn Easy | 3/3 | 240 s / 2M | 5,306,021 | 0.923 | 0.918 [0.903, 0.932] | 1.000 [1.000, 1.000] | 1.000–1.000 |
| Dex5-S pen | 3/3 | 330 s / 15M | 32,655,360 | 0.010 | 0.033 [0.027, 0.039] | 0.033 [0.027, 0.039] | 0.000–0.098 |
| DexJoCo tongs | 3/3 | 240 s / 100k | 205,916 | 0.701 | 0.542 [0.417, 0.667] | 0.542 [0.417, 0.667] | 0.250–0.812 |
| DexJoCo mouse | 3/3 | 240 s / 100k | 58,291 | 1.000 | 0.979 [0.938, 1.000] | 0.979 [0.938, 1.000] | 0.938–1.000 |

A and B are Finger Spin and Turn Easy. C is the pen. D and E are tongs and mouse. The development column averages selected versions with reported measurements. For pen development, the selected version may have been picked from a larger trial bank. Held-out averages give each run equal weight. Paired 95% intervals resample common unseen starts 5,000 times with all programs together. Run ranges show variability across contexts. The intervals condition on the frozen programs. If every outcome is identical, the bootstrap interval collapses. Consult the per-run Wilson intervals below for uncertainty near zero or one.

## Design and comparison groups

Each independent Codex context receives only one task, a physical model, unscored simulation access and a bounded budget. Its own trajectory measurements guide search. No neural learning, gradient updates, outside solutions or model calls in deployment. The budget column counts 20 ms control steps across all simulations. Earlier programs and numerical revisions form within-run comparisons. There is no fixed human controller in this track. Compare independent runs and retain unsuccessful attempts.

**Isolation limits.** The simulator subprocesses run with isolated mounts and networking. Editing tools share an account and are limited by instructions to separate directories. This is a bounded protocol-aligned pilot. There is no claim of fully enforced separation or of reproducing a published score.

**Sample and metrics.** The design uses three fresh contexts per task. Once all three programs for a task are frozen, the independent evaluator creates unseen starts. Finger uses 64 starts per run, mean official reward over 1,000 commands, and an added pilot pass threshold of 0.20. The suite has no native episode pass bit. DexJoCo uses 16 starts and native binary task success. The pen uses 1,024 releases, 100 solver iterations and a 60-second horizon. Its policy gets a single noisy release observation. The pen must touch the hand, avoid the floor and complete ten effective net turns. Pen and DexJoCo scores denote success fractions.

## Discovery process

| Run | Stages / version files | Candidate evaluations | Rollouts | Commands | First pass, index / time | Bytes | Syntax nodes / branches |
|---|---|---|---|---|---|---|---|
| A1 | 5 / 5 | 1,404 | 9,955 | 1,544,620 | 1,692 / 60s | 490 | 244 / 1 |
| A2 | 8 / 8 | 3,215 | 10,080 | 1,965,805 | 6,151 / 54s | 904 | 378 / 13 |
| A3 | 8 / 8 | 1,631 | 6,504 | 1,986,050 | 2,410 / 62s | 651 | 289 / 5 |
| B1 | 7 / 7 | 10,937 | 21,945 | 1,974,830 | 2 / 34s | 10,517 | 5250 / 13 |
| B2 | 7 / 7 | 1,127 | 12,188 | 1,642,796 | 6 / 44s | 955 | 517 / 18 |
| B3 | 5 / 5 | 7,493 | 25,555 | 1,688,395 | 7 / 45s | 19,926 | 6768 / 9 |
| C1 | 32 / 32 | 11,536 | 39,680 | 8,841,216 | — | 806 | 405 / 0 |
| C2 | 8 / 7 | 15,329 | 44,032 | 11,206,656 | 43,582 / 313.64s | 1,079 | 501 / 0 |
| C3 | 6 / 5 | 36,400 | 75,776 | 12,607,488 | — | 1,614 | 71 / 0 |
| D1 | 11 / 11 | 11 | 115 | 39,147 | 17 / 90s | 694 | 424 / 3 |
| D2 | 8 / 8 | 38 | 294 | 85,371 | 70 / 120s | 851 | 490 / 4 |
| D3 | 7 / 6 | 63 | 294 | 81,398 | 3 / 115s | 846 | 536 / 9 |
| E1 | 4 / 4 | 6 | 53 | 19,108 | 6 / 68s | 385 | 178 / 1 |
| E2 | 3 / 3 | 3 | 30 | 9,662 | 2 / 67s | 711 | 291 / 4 |
| E3 | 3 / 3 | 3 | 35 | 12,111 | 9 / 75s | 555 | 262 / 5 |

Stages distinguish structural revisions from numerical tuning in the CSV. Counts include repeated parameter evaluations. First passes use the first recorded episode meeting the criterion, including any required hold, with approximate discovery time. Rollout order includes short probes and imposes an index order within concurrent batches. A dash means no verified value. Complexity counts syntax nodes and control-flow constructs. The program size includes the frozen submission. These measures complement behavior and do not establish interpretability.

[Discovery times and workload](../tables/hl_discovery.csv) give the first recorded stages averaging at least 0.20, 0.50 and 0.90 on the agent’s own development samples. Blank means unobserved. Times include agent work up to that stage, except that C1 reported allocated seconds per batch member and has no cumulative time estimates. Execution wall time sums all submitted processes including analysis. Stages and candidate evaluations differ because a single revision can test many parameter settings. The development logs use agent classifications and different sample sizes and horizons.

![Learning curves on matched starts](../figures/hl_learning.png)

[Matched version scores and changes](../tables/hl_versions.csv) come from 40 archived Finger policies replayed after freeze on 16 additional starts per task. No solver saw these measurements. Across 23 structural changes, 17 improved mean reward, with median change +0.1045. Across 11 tuning changes, eight improved it, with median change +0.0202. The biggest positive change was a tuning step. Some new structures lost nearly all prior reward. Search stages, starting scores and computation vary, so these are descriptive associations. Each change has a paired bootstrap interval in the table.

## Independent test

| Run | Pass | Wilson 95% | Mean score [95%] | Test commands | Execution errors | Latency µs |
|---|---|---|---|---|---|---|
| A1 | 64/64 | 1.000 [0.943, 1.000] | 0.957 [0.952, 0.961] | 64,000 | 0 | 3.77 |
| A2 | 64/64 | 1.000 [0.943, 1.000] | 0.896 [0.879, 0.913] | 64,000 | 0 | 4.14 |
| A3 | 62/64 | 0.969 [0.893, 0.991] | 0.776 [0.728, 0.817] | 64,000 | 0 | 3.72 |
| B1 | 64/64 | 1.000 [0.943, 1.000] | 0.883 [0.852, 0.911] | 64,000 | 0 | 1.71 |
| B2 | 64/64 | 1.000 [0.943, 1.000] | 0.943 [0.934, 0.951] | 64,000 | 0 | 1.02 |
| B3 | 64/64 | 1.000 [0.943, 1.000] | 0.929 [0.912, 0.945] | 64,000 | 0 | 1.67 |
| C1 | 0/1024 | 0.000 [0.000, 0.004] | 0.000 [0.000, 0.000] | 3,072,000 | 0 | 0.000411 |
| C2 | 100/1024 | 0.098 [0.081, 0.117] | 0.098 [0.080, 0.116] | 3,072,000 | 0 | 0.00999 |
| C3 | 0/1024 | 0.000 [0.000, 0.004] | 0.000 [0.000, 0.000] | 3,072,000 | 0 | 9.1e-05 |
| D1 | 13/16 | 0.812 [0.570, 0.934] | 0.812 [0.625, 1.000] | 7,194 | 0 | 14.1 |
| D2 | 4/16 | 0.250 [0.102, 0.495] | 0.250 [0.062, 0.500] | 12,998 | 0 | 32.8 |
| D3 | 9/16 | 0.562 [0.332, 0.769] | 0.562 [0.312, 0.812] | 9,294 | 0 | 14.6 |
| E1 | 16/16 | 1.000 [0.806, 1.000] | 1.000 [1.000, 1.000] | 5,636 | 0 | 25.8 |
| E2 | 15/16 | 0.938 [0.717, 0.989] | 0.938 [0.812, 1.000] | 6,101 | 0 | 24.4 |
| E3 | 16/16 | 1.000 [0.806, 1.000] | 1.000 [1.000, 1.000] | 6,250 | 0 | 12.7 |

[Aggregate test metrics](../tables/hl_test.csv) include the command counts and any excursions beyond declared action limits. Each line includes a Wilson interval on the pass fraction and a bootstrap interval on mean score. Latency is the median of episode median action times, excluding communication. Pen planning is amortized over commands.

## DexJoCo milestones

| Run | Near | Contact | Grasp | Stable | Displaced | Functional | Success |
|---|---|---|---|---|---|---|---|
| D1 | 12 | 16 | 16 | 16 | 16 | 16 | 13 |
| D2 | 6 | 16 | 16 | 9 | 16 | 16 | 4 |
| D3 | 11 | 16 | 16 | 16 | 16 | 16 | 9 |
| E1 | 16 | 16 | 0 | 0 | 16 | 16 | 16 |
| E2 | 16 | 16 | 0 | 0 | 16 | 15 | 15 |
| E3 | 16 | 16 | 0 | 0 | 16 | 16 | 16 |

The native wrist and finger interface retains its built-in actuator servo. Controllers receive only the headless 23-element robot observation. No demonstration replay or object truth enters the policy. A hand geom center within 10 cm of the object counts as near. Grasp is a proxy requiring simultaneous contact by two digits and 2 cm of lift, with 25 consecutive frames for stability. Displacement uses 2 cm horizontally. Function is one tongs cycle or a latched click. Only the official criterion counts as full success. A task may skip milestones. Tongs require three squeeze cycles and 30 successive steps at or above the lift threshold. Mouse requires a button press on the pad and ten consecutive qualifying steps.

## Pen diagnostics

| Run | Hand contact | Off floor | Mean effective turns | Active late |
|---|---|---|---|---|
| C1 | 1024 | 0 | 0.281 | 0 |
| C2 | 1024 | 100 | 3.621 | 100 |
| C3 | 1024 | 0 | 0.138 | 0 |

Every 5 ms the evaluator adds the vertical component of the cross product of consecutive unit pen axes. The absolute signed sum divided by 2π gives effective turns. Failed drops stop accruing credit at floor contact. Late activity means at least half an effective turn in the final five seconds while still off the floor and free of physics errors. This diagnostic alone cannot establish continuous full revolutions.

## Compute and API costs

Completed jobs consumed 2,735.1 CPU seconds and 1160 allocated GPU seconds. This includes interpreter and scheduling overhead where metered. Allocated GPU time includes idle time. The 13 closed jobs reserved 20,344 CPU core seconds and 0 jobs ended unsuccessfully. No incremental API or rented cloud spending. Exact model snapshots, token usage and upstream model charges are unavailable. Initial throughput probes yielded about 33,738 Finger commands per second on one worker, 158,562 on four, and 162–170 on the two DexJoCo tasks per worker. A GPU physics probe reached 102,749 commands per second across 1,024 worlds after compilation. These probe rates exclude policy search and do not predict end-to-end cost.

## Interpretation and limitations

**Negative results.** Early spin attempts missed the rotor or stalled. Early turn attempts jammed. Deployment evidence is kept separate from development. Small session counts and unequal simulation costs preclude a universal difficulty ranking. No hardware generalization or economic advantage is established.

## Next experiment and scientific review

Complete the matched-start evaluations. Repeat under equal compute and compare numerical optimization of a fixed structure with unrestricted structural search. Should comparisons match elapsed discovery time, total simulated interaction, or both? What minimum nominal competence is necessary before introducing hardware variation?
