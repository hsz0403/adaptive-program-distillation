# Late position readings outperform late rotation readings for one assembly controller

Heuristic Learning · January 2, 2027 UTC · RQ2 and RQ3 · Prospective measurement experiment

After one full peg update, three position readings gave 64/64 physical insertions. Three rotation readings at the same times gave 2/64. The paired advantage was 96.9 percentage points, with a 95% interval from 92.2 to 100.

No condition passed the additional two-hand requirement, including continuous state feedback. This separates successful insertion from the specified division of labor.

![Physical insertions for every combination of the first and three later peg updates](../figures/dex11_fields_assembly.png)

## What can the program reconstruct from its wrist?

The [earlier assembly diagnostics](dex11_selective_feedback.md) motivated a specific prediction. After a full peg measurement at command 220, late measurements of translation should improve insertion by at least 20 percentage points over measurements of rotation at the same times. The registered paired 95% lower limit also had to exceed zero. The integration check verified packet masking and identical action prefixes on two development layouts before the independent panel.

We held one task-specific motor and a wrist-based predictor fixed across all 17 conditions. Every condition started with the complete permitted scene, including the peg, tray and table. Proprioception continued at 50 Hz. The sparse programs retained the initial fixture estimates and propagated the peg with the right wrist after command 106. At command 220 the program received the peg pose, position alone, orientation alone or nothing. We crossed that choice with the same four options at commands 260, 290 and 310 as a group. A missing component remained at its predicted value. The reference measured all external fields at every action.

All 64 previously unseen layouts had the same starts across conditions. We checked every episode against the frozen motor and records, verified action limits and compared the prefixes that should agree. The independent replay removed unrequested fields before reconstructing the input stream. There were no execution errors. The registered primary event requires native completion, right-hand transport before entry, a continuous insertion path and supported seating for the final 30 samples. The supplementary hand-role check also requires both holds at entry. The 5 mm overlap criterion is additional.

## Paired results

| External measurements | Readings per trial | External scalars per trial | Official | Physical insertion | Both holds at entry |
|---|---:|---:|---:|---:|---:|
| Continuous reference | 392.75 | 8,247.75 | 64 | 64 | 0 |
| Reset then four full peg poses | 5 | 49 | 64 | 64 | 0 |
| Reset, full peg, three positions | 5 | 37 | 64 | 64 | 0 |
| Reset, full peg, three rotations | 5 | 40 | 2 | 2 | 0 |
| Reset and one full peg pose | 2 | 28 | 3 | 3 | 0 |
| Reset and three late positions | 4 | 30 | 59 | 59 | 0 |
| Reset alone | 1 | 21 | 0 | 0 | 0 |

Each outcome column counts passes out of 64 layouts. Each quaternion costs four reported scalars. Counts exclude robot measurements. The main contrast matches exposure times, with nine late position scalars versus twelve rotation scalars. There were 62 wins, two ties and no losses. The exact paired two-sided probability is 4.34 × 10⁻¹⁹. We used 20,000 paired resamples of whole layouts and Wilson intervals for each rate. The primary comparison passed its registered rule. All other contrasts are descriptive. The tied comparison of five full readings with continuous feedback has a one-sided 95% upper loss probability of 4.57%. Its zero observed losses cannot establish equivalence.

At command 310 the median remaining rotation error after measuring position was 1.91 degrees. The median remaining position error after measuring orientation was 6.48 mm. The observed component has zero error by construction at that instant. These are two different closed-loop trajectories, so the errors do not identify a universal insertion tolerance. Without the first full correction, three late positions still yielded 59 passes. With an earlier orientation reading they yielded 64. This suggests a possible role for rotation before the final alignment. The early orientation contrast has five discordances, all favorable, and an unadjusted two-sided exact p of 0.0625. It was one of several secondary comparisons. The study does not establish an early requirement for rotation measurements.

## Costs and implications

The 1,088 evaluations used 994,524 commands and 29,232 external readings. Simulation and checks took 14,375.46 CPU seconds and 14,781 allocated core seconds across 65 allocations, with 1,310 seconds of summed eligible queue time. The separate two-layout preflight had 34 runs, 30,697 commands, 486.13 CPU seconds and 501 allocated core seconds. No GPU or additional paid model calls. Motor discovery and engineering effort are separate. Inference costs remain unknown.

The successful position condition used 25,467 total actions against 25,136 for continuous observation. With the same number of external reads the rotation condition used 93,792, largely due to failures running longer. Median per-episode observer time in the position condition was 311 microseconds per action. The median within-episode 95th percentile was 330 microseconds. These count sensor-interface work separately from physical sensing costs. A 98.7% reduction in the mean number of external packets does not imply the same savings in wall time or money.

The result concerns one frozen HL motor with a hand-designed schedule, exact simulator measurements and a wrist-based predictor. It does not establish a minimum observation budget or autonomous learning. The primary comparison tests an engineered interface on a state-based program. It cannot show that a coding agent discovered the measurement schedule. The next question is whether the same channel priority survives a physical disturbance and a change of motor. Should the main paper score physical insertion and bimanual compliance as co-primary outcomes for future replications?

[Condition counts and intervals](../tables/dex11_fields_assembly.csv) · [Paired contrasts](../tables/dex11_fields_contrasts.csv) · [Resources](../tables/dex11_fields_resources.csv) · [Assembly audit](dex11_assembly.md) · [Research questions](dex11_hl.md)

## Replaying the assembly decision

In all 62 misses with late rotation readings, the assembly program chose to lower and release. At the decision it estimated a median 0.86 mm horizontal offset from the hole. The actual median was 3.22 mm. The program also chose to lower outside its actual alignment condition in all 64 successes with late position readings. Those estimates were closer to the truth, and the program could still correct the trajectory. [Decision audit](dex11_lowering.md)
