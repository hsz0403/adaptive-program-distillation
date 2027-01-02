# Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation

[Current briefing](STATUS.md) · [Results](RESULTS.md) · [Task matrix](tables/dex11_main_results.csv) · [Methods and prior work](reports/dex11_hl.md) · [Cost ledger](COSTS.md)

How reliably can a coding agent discover a robot controller, and how much of that work can a frozen program reuse? We study **Heuristic Learning (HL)**, inspired by [Jiayi Weng's work and simulated pen-spinning demonstration](reports/dex11_hl.md). The agent writes, runs and revises programs during discovery. The deployed controllers act without language-model calls or neural policies.

The 365 bytes refer to Weng's reported program. We measure program size alongside physical behavior, generalization and cost. Our main setting supplies privileged robot and object state. RGB experiments are separate. All results are from simulation.

## RQ1. Capability and reproducibility

Across 33 independent searches on 11 simulated DexJoCo tasks, 31 programs achieved 100/100 official successes. Of 3,100 official passes in 3,300 trials, 2,864 met the task-event criteria. Adding hand-role requirements retained 2,264. A further 5 mm sampled overlap screen retained 1,146. [Independent replications](reports/dex11_replication.md) · [Engineering interventions](reports/dex11_overview.md)

In ten randomized pairs of Heuristic Learning searches, adding an explicit grasp instruction increased the required hand behavior from 0/10 to 8/10 programs. All 20 passed every official trial. [Grasping and support forces](reports/dex11_instruction.md)

## RQ2. Generalization and adaptation

Three estimators discovered for assembly scored 50/50 each there. Without modification they achieved 13, 13 and 49 verified hammer strikes out of 50. Transferring in the other direction gave zero insertions for each of three hammer estimators. [Paired target discovery](reports/dex11_reverse.md)

At 10 Hz, frozen HL programs retained all 1,000 task events seen at 50 Hz and used 79.9% fewer external packets. Both schedules scored 1,100/1,100 officially. Adding the hand-role and 5 mm overlap checks reduced the 50 Hz count to 453. At 10 Hz only 400 passed. All 53 lost cases came from the mouse task. [Frequency and physical checks](reports/dex11_frequency_study.md)

With full state the first frozen Heuristic Learning program on each of eleven tasks scored 550/550. Holding object position at reset cost 350 successes. Holding orientation instead cost 200. [Which measurements matter?](reports/dex11_channel.md) · [Prior work on the cost of sensing](reports/dex11_world_review.md)

A second observation after 0.5 seconds raised official success from 178/528 to 225/528. Tablet unlocking gained 48 successes. The other ten tasks together lost one. We distinguish fixed feedback, within-episode state estimation, persistent memory and transfer of a frozen estimator. [Observation timing](reports/dex11_observations.md) · [State estimation and transfer](reports/dex11_world.md) · [Adaptation](reports/dex11_adaptation.md) · [RGB](reports/dex11_ego.md)

## RQ3. Efficiency and economics

If a search stopped at the first program to meet the hand-role threshold, the three-try ceiling would cost 1.93 million discovery and validation commands across eleven tasks, averaged over all orders. This is a retrospective scenario. [Search effort and acceptance criteria](reports/dex11_effort.md)

The 33 searches used 2,136,495 development commands. The median selected program contained 3,565 source bytes. The median of the 33 nominal per-program median action times was 173.4 microseconds. Fast actions alone cannot establish financial break-even. [Discovery budgets](reports/dex11_scaling.md) · [Controller costs](reports/dex11_costs.md) · [Economic comparisons](reports/economic_analysis.md)

Across 33 five-minute programs on 11 DexJoCo tasks, the coding agents’ 15-minute versions passed 984/1,056 new paired starts. Numerical search on the same starting programs passed 535/1,056. The official gain was 42.5 percentage points (95% interval 31.8 to 54.1). [Matched command ceilings and costs](reports/dex11_continuation.md)

## Research record

[Earlier dashboard and studies](reports/dex11_dashboard_history.md) · [Research log](RESEARCH_LOG.md) · [Limitations](FINDINGS.md) · [Roadmap](ROADMAP.md)

This repository contains reviewed reports, figures and aggregate data. Controller implementations and raw trajectories remain private. The January 8, 2027 manuscript is in preparation.
