# Does an existing program save time before convergence?

Heuristic Learning · January 2, 2027 UTC · RQ1 through RQ3 · Exploratory checkpoint evaluation on a new paired cohort

At 15 minutes the searches with an inherited assembly estimator averaged 22.7 percentage points more verified hammer strikes. One of three search pairs accounted for the entire difference. At final selection all six scored 50/50.

![Independent paired searches at four intermediate checkpoints and final selection](../figures/dex11_headstart.png)

## What comparison is possible?

Our previous comparison found a ceiling at final selection. A useful head start might disappear by then. We froze every eligible declared checkpoint from six earlier searches before testing on 50 new hammer layouts. Three coding agents had access to one assembly estimator each. Three others began without that estimator. Each pair used the same existing target motor and a 45-minute discovery ceiling. The order draw happened to put refinement first in all three pairs. Measurement phases were shared across evaluations. The initial packet was followed by 2 Hz external observations and continuous 50 Hz robot feedback.

The first return was the first usable program back from a simulation worker. Later checkpoints used the agent's recorded incumbent if the corresponding result had returned by that time. Some declarations were retrospective. No program was chosen using these tests. We preserved programs repeated across checkpoints, evaluating identical source and sensing conditions just once for each start. Twenty-seven distinct conditions include the three unmodified sources, continuous feedback, hold, constant velocity, rigid propagation and a classical switching rule. We verified every packet, physical strike, starting state and command bound. No execution failed.

## How much did the early gain depend on one search?

We specified the difference between the 15-minute and final refinement advantages. In the first two pairs both searches already reached 50/50 after five minutes. At 15 minutes pair three scored 50/50 with the source and 16/50 without it. Removing this pair leaves an advantage of zero. The loaded strike required a witnessed downward impact with a held tool, positive face load, sufficient penetration of the nail and official completion.

The interval for the change in advantage was 18.0 to 26.7 points over layouts alone. Resampling the search pairs too widened it to 0 to 66.0 points. The earliest advantage did not replicate across discoveries. We used 20,000 paired resamples preserving all checkpoints within each layout, and separately crossed those samples with the three discovery pairs. The intervals are descriptive. Three pairs are too few to estimate the distribution of discovery effects precisely.

| Pair | Results returned by minute 15, with / without source | Commands in those results | Cumulative dispatch wait in seconds |
|---|---:|---:|---:|
| 1 | 13 / 14 | 13,511 / 13,685 | 260 / 311 |
| 2 | 16 / 17 | 11,806 / 17,158 | 379 / 402 |
| 3 | 2 / 1 | 1,313 / 2,000 | 794 / 682 |

The first returned programs in pair three scored 42/50 versus 16/50. The inherited search initially submitted the unchanged source. Its first result arrived after 455 seconds versus 709 seconds for direct discovery. The direct search had received only that first result at minute 15. The observation is consistent with useful reuse and with differing opportunities to experiment. Dispatch waits count only completed submissions at the cutoff and can overlap reasoning. No inference token count can be recovered from them.

## Failures, attrition and the acceptance rule

No eligible five-minute checkpoint was available in the third pair. At 30 minutes only one complete pair remained in the recorded checkpoint set. Treating missing checkpoints as zero discovery utility gave a 33.3-point disadvantage at 30 minutes. Comparing the one complete pair gave a tie. This discrepancy cannot demonstrate that longer search damaged a policy. Missing entries carry no conditional task score.

Holding the last pose gave 16/50 loaded strikes. Constant velocity gave 17/50, rigid propagation 10/50 and the switching rule 50/50. The unchanged assembly sources gave 16, 16 and 42 on this cohort. Only the switching rule retained one trial under the added 5 mm contact screen. No other condition, including continuous feedback, retained any. This constrains claims about physical quality.

## Economic interpretation

The 1,350 evaluation episodes used 440,600 commands and 25,817 pose packets. The technical preflight added 14,726 commands. Including verification, this study used 7,463.173 CPU seconds and 7,706 allocated core seconds. No new policy discovery, GPU allocation or paid API use. Historical inference cost is unknown. Prior assembly development used 807.81 worker CPU seconds. The [separate cost ledger](dex11_reverse.md) reports incremental versus full search costs. A single strong prefix cannot establish that reuse saves money or that a program generalizes across tasks. Updating the observer code in discovery remains an offline action.

These were checkpoints from searches with 45-minute budgets. An independent short-budget study is registered. All six final estimators missed the additional 5 mm hand-overlap screen on every start. The next question is whether a solver given exactly 15 minutes achieves a reproducible benefit under randomized order. The proposed comparison retains failed searches, first submissions and all preselected outcomes. Resource pressure can reduce feasible replication. A reviewer should ask whether elapsed time or usable feedback opportunities better describe the intended deployment decision.

[Assignments including missing](../tables/dex11_headstart_assignments.csv) · [All conditions](../tables/dex11_headstart_outcomes.csv) · [Block and layout sensitivity](../tables/dex11_headstart_effects.csv) · [Evaluation costs](../tables/dex11_headstart_compute.csv)
