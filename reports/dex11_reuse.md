# When does cross-task calibration save time?

January 2, 2027 · RQ2 and RQ3 · A prospective paired test with two frozen Heuristic Learning controllers

With a shared height error, a stored photography calibration and a fresh Hanoi probe each gave 64/64 strict Hanoi passes. Reuse saved 4.776 simulated seconds on Hanoi (paired 95% interval 4.771 to 4.780). Charging both tasks reversed the time difference. Probing during photography took 0.068 seconds longer overall (0.047 to 0.090). The two-task pass counts were 64/64 and 61/64, respectively.

![Conditional and full-job costs of sharing a measurement](../figures/dex11_reuse_time.png)

## What the program knows

The robot photographs a logo and then moves disks in Hanoi. On each of 64 fresh simulated devices every externally measured height has the same hidden error, uniform from −10 to +10 mm. Other observation channels and robot proprioception remain exact. Starts differ between the two tasks. Target starts and physical parameters match across all target conditions. An engineered probe infers one vertical offset from the measured table and robot motion. The target can read that 8-byte value before acting. It sees no target support episode, true bias, task score or privileged contact information. No model revises either program during execution.

Earlier tests found ample opportunity for fresh calibration. This experiment asks about its opportunity cost. The first comparison treats the source measurement as available. The second charges for obtaining it. The alternatives use the same two underlying motor programs, with different calibration or fixed corrections. An exact correction is a diagnostic. A stale measurement comes from another photograph with the error changed by 5 mm in a random direction and reflected at the endpoints. This is a constructed drift test.

## Results and checks

| Hanoi input | Official | With role and depth checks |
| --- | ---: | ---: |
| Correct source estimate | 64 | 64 |
| Fresh target estimate | 64 | 64 |
| Exact correction | 64 | 64 |
| Stale estimate | 64 | 49 |
| Best fixed adjustment from development | 64 | 46 |
| No correction | 64 | 44 |
| Other device | 61 | 39 |
| Reversed sign | 54 | 17 |

Every denominator is 64. The strict endpoint requires native success, the registered physical role witness and no sampled overlap deeper than 5 mm. Hanoi checks ordered disk handling and support, including the registered joint-carry alternative. Photography uses the earlier hand-role witness. That test alone cannot establish that the saved image shows the whole logo. This distinction matters given the [camera audit](dex11_lens.md).

* **Device matching.** Relative to resetting, reuse gained 31.25 percentage points (paired 95% interval 20.31 to 42.19). Relative to swapping, it gained 39.06 points (25.00 to 53.13), resampling 32 intact exchange pairs. Swapping itself caused a net loss of five passes relative to reset. This separates correct matching from harmful mismatch. The average absolute remaining height error with the correct estimate was 0.194 mm. The diagnostic contrasts are descriptive.
* **Target quality.** Across 64 paired devices, neither substitution turned a passing comparison into a failure. The one-sided exact 95% upper bound on unconditional harm is 1 − (0.05)^(1/64), or 4.57%. Both arms in each comparison passed the prespecified 90% marginal floor and the 5% loss bound. A ceiling on observed successes leaves uncertainty about rare losses.
* **Paired timing.** At 50 commands per second, the target saved 238.78 commands on average. Its lower 95% bound exceeded the 150-command requirement. Charging both tasks gave −3.375 commands saved. The extra 242.16 source commands canceled the target saving. We retained failures and drew 20,000 paired bootstrap resamples. A separate exact convolution of the empirical paired counts placed both endpoints within 0.02 commands of the sampled bounds.
* **Physical scope.** Strict passes fell from 64 to 61 on the fixed source alone despite 64 official successes. A repeated-task economic model should count such failures. We have no measured cost of retrying them.

## Time and deployment decisions

The simulation clock is separate from processor consumption. Reuse saved 2.58 measured CPU seconds on Hanoi alone (95% interval 2.35 to 2.82) and cost 1.26 more across both tasks (0.82 to 1.70). Elapsed simulation-worker time showed the same direction. Recorded episode times include simulator and policy execution. Extracting the scalar separately from permitted records took about 2.10 ms on average. These figures are conditional on inherited programs and exclude their historical development cost.

In a scenario with two Hanoi jobs after one photograph, reuse takes 33.61 simulated seconds versus 38.32 with a fresh probe each time. A stronger alternative probes once at the first Hanoi job and reuses the measurement thereafter, taking an estimated 33.55 seconds. The apparent advantage over repeated probing disappears. Only one subsequent Hanoi job was observed per device. Longer workloads assume stable calibration, exchangeable task durations and no retry penalty. The timing table makes no claim of comparable quality beyond the measured workload.

Calibration reuse used 6,386.15 CPU seconds and 6,588 allocated core seconds across the registered experiment and integration attempts. This includes a preflight manifest failure before any simulated episode. No GPU or added API charge. Model tokens, inference costs and a monetary break-even remain unknown. The repaired development check used its two original layouts. Only the missing condition declaration changed. All 704 registered trials passed the input, action and outcome audits. We reconstructed the paired contrasts independently from all trial receipts.

## Interpretation and scientific review

One physical estimate carried over through an engineered interface between two existing Heuristic Learning programs. Swapping devices reduced strict Hanoi passes to 39/64. The evidence supports device-specific calibration and its conditional time value. It leaves autonomous discovery of a transferable estimator open.

The strongest alternative is that the probe simply moves work earlier. This is sufficient to explain the timing results. The next checks should inspect image content for the source, and measure whether a cheap validity check can recognize when a stale value should be discarded. Should a service count deadline savings at the second station or end-to-end time including retries? The data support different decisions for those objectives.

[All arms and Wilson intervals](../tables/dex11_reuse_cells.csv) · [Paired comparisons](../tables/dex11_reuse_pairs.csv) · [Scenario assumptions](../tables/dex11_reuse_scenarios.csv) · [Accounting](../tables/dex11_reuse_costs.csv)
