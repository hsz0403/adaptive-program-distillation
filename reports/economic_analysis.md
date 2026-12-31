# What does an executable controller cost?

The comparison separates one-time motor discovery, additional module discovery, calibration on a new device, runtime, and failures. The first four simulation studies were CPU-only. These figures describe work inside the experiment workers. Queue time, idle reserved capacity, model reasoning and program construction are separate.

| Development study | Trials | Commands | Worker CPU seconds | Elapsed seconds |
|---|---:|---:|---:|---:|
| X01 Spin uncertainty screen | 672 | 672,000 | 10.5 | 3.3 |
| X02 Tongs failure screen | 168 | 136,144 | 403.6 | 52.3 |
| X04 Tongs replay intervention | 396 | 178,245 | 577.5 | 70.0 |
| X05 Height and position crossing | 640 | 280,795 | 803.3 | 69.3 |

Additional paid API and cloud spend is $0. GPU allocation is zero. Institutional computing has opportunity cost. Model tokens, subscription allocation and inference dollars are unknown. The table excludes historical discovery and new coding-agent sessions. Reusing a controller requires reporting its historical acquisition separately.

For methods meeting a common quality threshold, compare total cost for N deployments as discovery cost plus N times per-deployment cost. The latter includes amortized startup time, ordinary control and expected losses per failure. Relative to repeated rediscovery, a break-even volume exists only when the executable saves enough per deployment to cover any extra fixed cost. Repeated changes may trigger additional calibration or new discovery. No numerical payback claim is justified yet. The next analysis should vary both failure penalties and the number of restarts per device.

## Resource checkpoint after the first evaluations

The ten initial five-minute discoveries consumed 10,210,587 actions in total. The first four discovery allocations also hosted two follow-on replications. Together these allocations consumed 1,591.6 measured CPU seconds and 10,800 reserved core seconds. The accounting system groups concurrent agents. These numbers cannot be assigned entirely to the first ten or divided into per-candidate reasoning prices.

| Additional work | Measured CPU seconds | Reserved core seconds |
|---|---:|---:|
| Native parity on both tasks | 51.6 | 58 |
| Tongs pilot | 602.6 | 1,104 |
| Spin pilot | 59.1 | 108 |
| Noisy calibration screen | 95.4 | 140 |

Cumulative through these closed allocations and all earlier development and infrastructure checks, 4,206.3 CPU seconds and 14,718 reserved core seconds were recorded. Worker timers in individual reports exclude scheduling and auxiliary processes. Use allocation accounting for the overall total. A whole-campaign reasoning counter was visible at 783,667 tokens roughly 25 minutes after launch. Its coverage of input reuse, supervising work and the individual solvers is unclear. It is neither a per-program usage measurement nor an invoice. No additional spending was incurred.

## Restart economics from the independent study

One support takes 500 commands, or ten seconds of simulated time. Let h be the deadline in actions, R the average reward count with retained state, F the fixed controller's reward count, and Q the credited work during support. K repeated starts have useful rate (Q + KR) / (500 + Kh), compared with F / h. When R exceeds F and no support work is credited, the strict crossover requires K greater than 500F / [h(R − F)]. This is a conditional throughput calculation. It omits discovery expense and assumes that long setup is feasible.

For a deadline of 100 actions we observed R = 43.41 and F = 29.35. The mean-rate comparison favors retention starting at 11 restarts. At 1,000 actions the point estimate requires 29 restarts. The latter gain over the robust alternative is uncertain across discoveries. Relative to reset, the corresponding values are eight and 23. Frequent device switches or drift can erase this advantage. [Observed rates and opportunity costs](startup_memory.md) · [All modeled restart schedules](../tables/x24_startup_work.csv)

## The cost of retaining a stale estimate

On the 128-device prospective remount stream, an average episode had 500 actions. Across 50 episodes, clearing state gained 7,260 rewarded actions per simulated device over keeping it, with a familywise interval of about 6,713 to 7,806. The mean number of episodes below .20 work fell from 16.98 to .34. These outcomes already charge reacquisition time. Combining this work loss with a separately monetized failure penalty would double count unless the penalty represents an additional expense. Under equal non-task costs, retaining these programs is dominated by reset on this schedule. The conclusion depends on how frequently hardware changes. [All methods](../tables/x24_timing_work.csv)

## Discovery accounting correction

One five-minute second-stage Spin search flagged a discrepancy. Its archived sweep has 60 combinations, 22 starts and 250 actions per start, or 330,000 commands. The original counter logged 34,939. We replayed the exact request in a separate simulator process on local storage. It produced byte-identical output and counted 1,320 starts and 330,000 commands. An independent exit tally agreed. This revises that session's total from 1,674,414 to 1,969,475. It remains under its two-million limit. The selected program is unchanged. This role has no associated numerical branch. The anomaly concerns development accounting. Held-out scoring counts actions directly within each episode.

The original counters are preserved. We have begun an audit of the other archived sessions, including the numerical branches' parent budgets. Until it closes, treat the original usage and matched-command comparisons as provisional. Earlier releases remain available. Future discovery uses local counters and a separate exit tally when the worker exits normally. A complete explanation of the earlier discrepancy is unresolved.
