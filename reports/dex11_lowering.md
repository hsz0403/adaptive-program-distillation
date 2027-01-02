# Why the assembly motor lowered a misaligned peg

Heuristic Learning · January 2, 2027 UTC · RQ2 · Retrospective decision audit

In all 62 misses with late rotation readings, the assembly program chose to lower and release. At the decision it estimated a median 0.86 mm horizontal offset from the hole. The actual median was 3.22 mm. The program also chose to lower outside its actual alignment condition in all 64 successes with late position readings. Those estimates were closer to the truth, and the program could still correct the trajectory.

![Horizontal offset when lowering begins and the number of physical insertions](../figures/dex11_lowering.png)

## Did the motor stall?

The [prospective field comparison](dex11_peg_fields.md) found 64/64 physical insertions with three late position readings versus 2/64 with orientation readings. Both conditions had an earlier full peg measurement, the same wrist predictor, live robot measurements and a frozen motor. We considered two explanations for failure. The motor could wait indefinitely for apparent alignment, or it could proceed while misaligned. Every trial reached both lowering and release, including all 509 misses across the original 17 conditions. Stalling cannot explain those misses.

## Measuring the decision

We reconstructed permitted inputs and verified exact action agreement across 994,524 evaluation commands. We checked the first lowering decision against an independent reconstruction using the estimated tip position and shaft direction. Only after replay did we apply that same decision rule to physical poses on the recorded paths. The tip is the center of the cylinder's lower end. Offsets are horizontal distances to the hole axis in world coordinates at the instant of decision. Marginal medians below are computed separately and need not come from the same layout.

| Later readings after full update | Median step | Estimated offset, mm | Physical offset, mm | Physical insertions |
|---|---:|---:|---:|---:|
| Complete peg | 270 | 1.41 | 1.83 | 64/64 |
| Position | 271 | 1.43 | 1.73 | 64/64 |
| Orientation | 268 | 0.86 | 3.22 | 2/64 |
| None | 265 | 1.44 | 3.53 | 3/64 |

The continuous reference had the same estimated and physical input and passed the alignment test at all 64 decisions. In all 1,024 sparse trials, inserting the physical pose at that same instant would have failed at least one alignment condition. Even so, 515 sparse trials achieved physical insertion. An instantaneous decision mismatch need not cause failure. A hypothetical run that changed the trigger would follow another path. We did not run that intervention.

Across the two primary schedules, the median absolute error in shaft direction was **smaller** for orientation updates, 0.13 degrees versus 0.82. Yet the true tip was farther from the hole. This controller can act on position after beginning the descent. A single direction error or threshold crossing is an inadequate description of what happened.

## Limits and next test

The replay reuses 64 layout clusters and one program. The original estimate of +96.9 percentage points for positions versus rotations retains its paired 95% interval of +92.2 to +100. No new uncertainty test or independent replication follows from replay. The two-hand role screen failed throughout. The 17 conditions do not constitute independent discoveries.

All sparse arms in the figure first committed between steps 263 and 272. Of the three late refresh opportunities at steps 260, 290 and 310 only the first preceded this decision. This replay locates the error on existing paths. A fresh timing experiment will test whether an equally costly update helps more before or after lowering begins. We registered all eight subsets of these position updates. The primary comparison uses a single update at 290 versus a single update at 260. A gain in physical insertion rate of at least 15 points, positive lower paired limit and exact two-sided discordance test below .05 are required. For review, can measurement timing be generalized across motors with different decision rules?

The replay checked 34 integration trajectories and 1,088 evaluation trajectories. It added 341.68 CPU seconds and 355 allocated core seconds with 1,009 seconds of eligible queue time. No new simulated starts, GPU or paid API calls. Model reasoning costs remain unknown.

[Stage counts](../tables/dex11_lowering_counts.csv) · [Pose errors](../tables/dex11_lowering_errors.csv) · [Cost](../tables/dex11_lowering_cost.csv) · [Original definitions and condition codes](dex11_peg_fields.md)
