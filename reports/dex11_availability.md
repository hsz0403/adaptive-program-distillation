# How much of a search budget reaches the coding agent?

January 2, 2027 UTC · Heuristic Learning · RQ3 · Complete accounting of nine estimator searches

Nine estimator searches each had 45 minutes and 52,000 simulator commands. Only two had a valid execution after one minute, four after five minutes and all nine after fifteen. By selection, valid results covered 3,065 to 46,212 commands per search. Of 169,180 charged commands, 4,415 finished after the deadline and another 876 finished after selection but before the deadline.

![First valid result and selection times in nine sessions, with actions returned by selection](../figures/dex11_availability.png)

## Equal limits and unequal opportunities

The [assembly discovery study](dex11_source_observers.md) yielded three frozen estimators. Three new agents then refined these for hammering, one per source estimator. Three other agents independently developed hammer estimators without the source program. The underlying task-specific motors stayed fixed. The trials examine transfer of a module. A search can be valid and still yield an ineffective estimator.

Before opening prospective target outcomes we matched every development submission to a worker receipt, the corresponding candidate and the resource record. A valid return must execute without an error. We distinguished completion on the worker, availability in the solver workspace and final selection. The last two do not have to coincide. We charged every submission including work returned outside the window. Three candidates failed execution in one refinement session. They remain in the costs.

| Development group | Jobs | Distinct sources within searches | Valid sources | Charged commands | Valid by selection | CPU seconds |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Assembly source | 31 | 13 | 13 | 67,221 | 63,682 | 807.81 |
| Hammer refinement | 55 | 23 | 20 | 47,216 | 47,216 | 721.61 |
| Hammer direct | 57 | 18 | 18 | 54,743 | 52,991 | 813.93 |

The three late batches together used 4,415 commands. Another 876 were on time but too late to affect selection. The difference is 5,291 commands or 3.13% of charged work. All nine sessions had a timely selection. Median overlap of pending work with the interval up to selection was 71.8%, ranging from 35.9% to 93.7%. This calculation uses the union of intervals between submission and worker entry within each search. It can include initialization. A usable result can arrive while the solver works on something else. The timestamps establish availability. They cannot tell us whether a solver read the result or whether it improved performance.

The 1, 5, 15, 30 and 45 minute cuts are correlated observations on the same histories. All nine searches had a valid return by 15 minutes but none had made its final choice. By 30 minutes three had selected. At 45 minutes valid returns covered 163,889 commands. We report the complete set of nine observed histories. With three histories per group these fractions are descriptive. For scale, even 3/3 in a group gives a 95% Wilson interval of roughly 44% to 100% under independent sampling. Differences in queueing violate a simple common-rate interpretation.

## What does reuse cost?

The refinements used 7,527 fewer commands than the direct group. Charging their three source discoveries once raises the combined total to 114,437 commands and 1,529.42 CPU seconds. For a hypothetical sequence of equally sized future target panels, the simulation CPU cost per panel would be the mean refinement panel cost plus the one-time source panel cost divided by the number of uses. That accounting assumes the same costs recur. Treating the source as already useful in its own right instead gives the marginal cost. These calculations omit inherited motor development and inference. We cannot establish a performance-matched economic break-even here.

All three randomized blocks happened to run refinement first. Access to a prior program is therefore entangled with order in this sample. The search windows and caps were matched but actual interaction counts were not. A useful replication would counterbalance order and compare matched interaction prefixes as well as elapsed time. Does source reuse still improve the physical outcome under those controls? This report keeps that question open. It contains no held-out task scores.

Across 143 development jobs we counted 787 episode records, 2,343.36 CPU seconds and 2,723 allocated core seconds. Eligibility to start summed to 14,532 seconds across jobs. This is a workload measure with overlaps. No GPU allocation or new paid API services. Coding-model tokens, reasoning time and economic cost remain unknown.

[Session accounts](../tables/dex11_availability_runs.csv) · [Group totals](../tables/dex11_availability_groups.csv) · [Checkpoint histories](../tables/dex11_availability_limits.csv) · [Checkpoint totals](../tables/dex11_availability_times.csv)

A source count is the number of different candidate files within a session. Repeated tests of a file count as separate jobs. Counts across searches sum those within-session counts. The index links each source to the corresponding pair. Valid counts exclude execution errors. Visible means a matching result had reached the solver workspace. First valid and selection times are elapsed seconds. Wait fractions use interval unions. Raw queue seconds can exceed elapsed time.
