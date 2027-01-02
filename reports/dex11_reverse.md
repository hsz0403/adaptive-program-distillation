# What transfers when the motor is held fixed?

Heuristic Learning · January 2, 2027 UTC · RQ1 through RQ3 · Prospective paired discovery and bidirectional module transfer

Three estimators discovered for assembly scored 50/50 each there. Without modification they achieved 13, 13 and 49 verified hammer strikes out of 50. Transferring in the other direction gave zero insertions for each of three hammer estimators.

![Assembly and hammering event counts by independent estimator and classical baseline](../figures/dex11_reverse.png)

## What was transferred?

Two competent motor controllers were available before this comparison. Each received its normal 50 Hz robot measurements and object estimates. Estimators received an initial external observation and a 2 Hz stream with randomized phase, matched within each task and layout. A frozen declarative interface associated objects with their corresponding hands. It contained no per-task decision rule. Motor, estimator and mapping were locked before drawing 50 new native starts per task. We compared 15 conditions on hammering and ten on assembly. No rollout failed to execute.

Three independent coding agents had previously developed estimators using assembly alone. Six fresh hammering searches ran in three blocks. In each block one agent started with the corresponding assembly estimator, the other received no inherited solution. Each had a 45-minute ceiling and up to 52,000 development commands. Each pair drew refinement first in the recorded randomization. Execution order and access to a prior program therefore coincide. Measurements from deployment never returned to discovery. All nine discoveries are retained.

## The primary hypothesis failed

All six hammer searches achieved 50/50, with or without an inherited estimator. A classical switch matched them. Starting with an assembly program gave no measured advantage in the primary comparison. In every block both programs produced a loaded strike on every layout. The gain over independent discovery was 0 points against a prespecified threshold above 5. All paired differences were zero. The exact sign-flip reference gave 1.0. Resampling layouts alone or crossing them with the three discovery blocks 20,000 times yielded a degenerate interval at zero. This ceiling cannot establish equivalence between search strategies. With three nonzero blocks even a unanimous sign would give a two-sided reference probability of 0.25.

| Estimator | Hammer strikes out of 50 | Insertions out of 50 |
|---|---:|---:|
| Continuous reference | 50 | 50 |
| Reset only | 0 | Outside design |
| Last observation | 13 | 0 |
| Constant velocity | 17 | Outside design |
| Rigid propagation | 12 | 50 |
| Classical switch | 50 | 50 |
| Assembly discovery, each run | 13, 13, 49 | 50, 50, 50 |
| Direct hammer discovery, each run | 50, 50, 50 | 0, 0, 0 |
| Refined for hammer, each run | 50, 50, 50 | Outside design |

A strike requires physical impact during downward motion with the tool under load. An insertion requires the registered path and sustained bottom seating. All counted events also passed the official test. Across these arms the official and event counts agreed. The estimator moved between tasks. Each task retained its own frozen motor controller. No assembly arm met both hand roles. No newly discovered hammer estimator passed the 5 mm screen on the hammer trials. The classical switch had only 5/50 hammer passes after the extra overlap test. The third assembly estimator had 4/50. The terminal scores hide these contact limitations.

## Discovery variability changes the inference

For the three assembly estimators on hammering, the average gain over holding the last pose was 24 percentage points. The paired 95% interval conditional on the programs was 20 to 28 points. Resampling discovery identities as well expanded it to 0 to 68. Omitting the third program erased the mean gain. The individual Wilson intervals for 13/50 and 49/50 are 15.9% to 39.6% and 89.5% to 99.6%. For 50/50 and 0/50 they are 92.9% to 100% and 0% to 7.1%. These layout intervals say little about the probability of generating another such program.

Reverse transfer failed despite the strong classical alternative. A frozen hammer estimator solved its own task, then lost every insertion compared with rigid propagation. This establishes a failure of reuse in this pair under these bindings. It does not show that every task pair behaves similarly. A broader prospective transfer study remains separate. These comparisons cannot support a claim of autonomous adaptation over episodes.

## What did prior code save?

| Search family | Distinct candidates summed over runs | Submitted commands | Commands returned by deadline | Allocated core seconds | CPU seconds |
|---|---:|---:|---:|---:|---:|
| Assembly discovery | 13 | 67,221 | 63,682 | 895 | 807.8 |
| Direct hammer discovery | 18 | 54,743 | 53,867 | 967 | 813.9 |
| Hammer refinement only | 23 | 47,216 | 47,216 | 861 | 721.6 |

Across three sessions, refinement used 7,527 fewer new commands than direct discovery. Including the three source discoveries raises the combined count to 114,437. Processor use includes late work. Eligible queue waits summed to 6,724, 4,477 and 3,331 seconds respectively. These sums across submissions cannot be subtracted directly from the session windows. Queue delays, a common order and three pairs limit any claim of efficiency. The transferred estimators required no new target search, but only one came within one strike of the direct programs. No claim of performance-matched dollar savings follows.

The 1,250 evaluation trials used 726,338 commands, 54,056 measurement packets, 11,183.803 CPU seconds and 11,511 allocated core seconds including verification. No GPU use or additional API charge. Token counts and inference costs remain unknown. These costs exclude earlier motor discovery. The matched task event counts conceal unequal durations and packet use. For example, the successful hammer switch consumed 343 packets versus 1,604 for hold across the same 50 starts. A common rate does not imply equal total cost.

## What would strengthen the claim?

An independent audit will compare estimates, actions and object associations on the stored paths. Can a mechanism distinguish a pose held fixed from one propagated by the wrong hand? Does transfer fail on the moving part, its fixture, or the interaction between them? The decisive outcome is the benefit over a strong generic alternative across fresh tasks. The higher of three discovery scores cannot answer it.

[Per-program counts and intervals](../tables/dex11_reverse_scores.csv) · [Block comparisons](../tables/dex11_reverse_pairs.csv) · [Crossed and conditional intervals](../tables/dex11_reverse_studies.csv) · [Discovery and inherited costs](../tables/dex11_reverse_search.csv) · [Resource accounting](../tables/dex11_reverse_compute.csv)

## A prospective test of archived checkpoints

At 15 minutes the searches with an inherited assembly estimator averaged 22.7 percentage points more verified hammer strikes. One of three search pairs accounted for the entire difference. At final selection all six scored 50/50. The interval for the change in advantage was 18.0 to 26.7 points over layouts alone. Resampling the search pairs too widened it to 0 to 66.0 points. The earliest advantage did not replicate across discoveries. [The full search trajectories](dex11_headstart.md)

## After the trajectory audit

Three hammer estimators failed when transferred unchanged to assembly. All three reported the last measured peg position on all 48 starts without a new reading at the decision step. Median position error was 109.8 mm. [Estimate and command comparisons](dex11_estimate_audit.md)
