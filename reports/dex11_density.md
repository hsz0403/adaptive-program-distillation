# A failure after two successful pinches

The first tongs controller was almost perfect under native physics randomization. Would this survive a change to the density of the entire tool? We changed mass and principal inertia together, leaving shape, joint settings and friction unchanged. The bucket provided a second lifting task. Its food mass stayed fixed. This is a **custom stress test**. The official tongs randomizer varies one body mass along with hinge friction and stiffness. It does not implement this same experiment.

![Density changes and measured tool height](../figures/dex11_density.png)

## Outcomes on fresh starts

| Density | Tongs | 95% Wilson interval | Bucket | 95% Wilson interval |
|---|---:|---:|---:|---:|
| 0.5× | 20/20 | 83.9–100% | 20/20 | 83.9–100% |
| 1× | 20/20 | 83.9–100% | 20/20 | 83.9–100% |
| 1.5× | 3/20 | 5.2–36.0% | 20/20 | 83.9–100% |
| 2× | 0/20 | 0–16.1% | 20/20 | 83.9–100% |

We used 20 fresh starts per task matched across four levels, one original program per task, unmodified native scoring and no post-freeze edits. The tongs lost 85 percentage points at 1.5× density with a paired 95% interval of 70 to 100 points from 10,000 resamples of starts. All pairs failed at 2×. The empirical interval collapses to a 100-point loss there. At 2× the bucket still passed on every start. This small sample does not establish insensitivity or generalize to other designs.

## What broke?

All 37 tongs failures reached a body height above 20 cm, completed two closures and then dropped. At step 260 the median downward displacement relative to the wrist since the start of the lift was about 18 mm for the doubled density and 6 mm at nominal density. The 2× group’s mean tool height fell from 210 mm at step 260 to 26 mm by step 280. The same timing was visible in the three failures across the original and independent physics streams. This suggests a vulnerability during reopening. The event pattern does not identify friction, inertia or squeeze force individually.

We checked idle stability on four matched starts per level for each of three tasks and verified the object parameters, initial state and workspace. We deferred the hammer stress test because even its native reset moved about 31 mm during settling, with independent evidence of initial scene overlap. We retained the native hammer results. The engineering stability check was exploratory.

The 160 active episodes used 124,937 control steps and 879.9 CPU seconds. Passive checks, extra analyses and inherited development are separate. No GPU or separately paid model. Inference cost remains unknown. Each trajectory band is a pointwise interval for mean height using 10,000 resamples of starts. Heights are reported for the first 300 commands without padding terminated episodes.

Can modified fixed control prevent the slip at all four densities? Would an informed choice do materially better? A new development screen tests these questions before any memory study. A single robust program would weaken the case for adaptation here.

[Success and uncertainty](../tables/dex11_density.csv) · [Aggregate height curves](../tables/dex11_lift_height.csv) · [Initial physics audit](dex11_generalization.md)

## Can a single fixed change prevent the drops?

We screened the inherited controller and 14 numerical variants on three **development starts** repeated at four densities. This was researcher-guided engineering without a density input to the deployed program. We ranked candidates first by their worst level, then by pooled physical completions, peak hand overlap and number of changed parameters. A completion required three elevated closures with sampled contact on both sides and continuing support. We checked motion independently from recorded trajectories.

The original met this physical criterion in 6 of 12 trials. One of the 15 candidates met it in all 12, including the six heavier cases. The runner-up met it in 11. The winner also showed continuous sampled hand contact between the first and third closures. This is selection on three geometries. It does not estimate blind success or prove that adaptation is unnecessary.

The screen used 180 trials, 58,992 commands and 470.2 CPU seconds before verification, in addition to the original discovery (17 distinct files in 24 submissions, 142 development episodes, 51,719 commands and 418.8 worker CPU seconds). No accelerator or separately billed inference. Model cost remains unknown. We froze the parent, the global selection and the four level-specific choices before allocating 50 new matched starts per level. Two choices coincide at the heaviest setting. There are 550 distinct trials and no independent comparison between identical programs. The primary outcome is the fixed program’s change in native success at twice nominal density. Substantial recovery from a fixed choice alone would argue against spending the next budget on device memory under this shift.

[Development checks](../tables/dex11_grip_development.csv) · [All candidate outcomes](../tables/dex11_grip_candidates.csv)

## Paired validation on new scenes

![Tongs success and geometric sensor height under changes in density](../figures/dex11_density_recovery.png)

**The fixed revision made 49 of 50 heavy-tool starts successful.** The inherited version completed none of those 50. We asked whether a single change chosen across loads could recover at least 30 percentage points at twice the original density while losing less than 10 points at nominal density. The point estimates cleared both targets. One inherited agent and one engineering search cannot estimate the reproducibility of that search.

We froze each policy and the level-specific selector before drawing the 50 scenes. Within each scene we crossed the same start with four density levels, scaling mass and inertia together. The non-nominal levels are custom tests. The simulator's native stopping rule and result were unchanged. Only the diagnostic selector received true density, outside policy execution. Each trial started with empty program state. All 550 distinct trials ran to the native endpoint. No controller errors occurred.

| Tool density | Original | Fixed revision | Informed selector | Fixed minus original, points (95% interval) |
|---|---:|---:|---:|---:|
| 0.5× | 50/50 | 50/50 | 50/50 | 0 [0, 0] |
| 1× | 50/50 | 50/50 | 50/50 | 0 [0, 0] |
| 1.5× | 3/50 | 50/50 | 50/50 | +94 [86, 100] |
| 2× | 0/50 | 49/50 | 49/50, same file | +98 [94, 100] |

The primary 2× comparison has 49 improvements, zero losses and one shared failure. A two-sided paired exact test gives p = 3.55 × 10⁻¹⁵. Individual 95% Wilson intervals are 0–7.1% and 89.5–99.6%. All other contrasts are descriptive. The intervals in the table use 10,000 resamples of whole scenes. A constant paired contrast has a degenerate empirical interval. For example, a 50/50 result still allows a one-sided 95% upper failure rate of 5.8%. At 2× the informed and fixed choices were identical and were executed once. At other levels different files achieved the same scores. The selector was limited to the development pool.

### The remaining failure

Every original 2× run reached two closures before dropping the tool. The revision reached three on all 50 starts. In the single failure the sensor was about 217 mm above the table at the third closure. The tool lost support and fell below the lift threshold 18 commands later. The criterion requires 30 consecutive elevated samples. This trajectory had the only sampled hand overlap above 5 mm in either double-density group, peaking at 6.39 mm. The association in one case cannot establish cause.

### Two measurements of lift

Earlier physical checks used the tool body's origin. The task instead measures a point on a geometry attached to that body. The two points need not have the same height during rotation. The chart above uses the geometry point. It shows averages at fixed times through 6.12 s while all 50 trials are observed, with pointwise bootstrap intervals. The earlier body-height curves retain their original definition. Their continuous-contact and sustained-support check agreed with the native binary result on all 550 validation trials.

An independent reconstruction using the geometry point and the sampled hinge position reproduced the exact stop on 542/550 trials. We replayed the eight exceptions, the missed heavy-tool hold and one control per unique program and density. The native joint sensor crossed the third-closure threshold one command later in all eight exceptions. Sampling the actual sensor reproduced every stop in the 20 checks. We retained the original scores. A diagnostic computed from the observation packet can differ from the task's sensor clock even on the same trajectory.

### Interpretation and costs

The magnitude of the original loss overstated the need for persistent calibration. The discrete selector gave no incremental benefit. We are keeping this condition out of the memory experiment. Would a less predictable force or simultaneous measurement error expose a different weakness? A separate paired study crosses tool density with pose bias on fresh scenes. It keeps the fixed choice frozen.

The 550 validation trials added 238,378 commands and 1,892.9 measured CPU seconds. The 20 diagnostic replays added 8,295 commands and 28.2 CPU seconds. Worker times exclude scheduling, verification outside replay and inference. The fixed program occupies 2,834 source bytes versus 2,803 for the parent. At 2×, their median action times were 61 and 66 microseconds respectively. The fixed program's 95th percentile was 452 microseconds versus 82 for the parent. These timings include host variation. The original search and subsequent engineering costs are separate above. No GPU or new API payment. Model inference cost is unknown.

[Rates and uncertainty](../tables/dex11_density_validation.csv) · [Paired differences](../tables/dex11_density_paired.csv) · [Sensor geometry checks](../tables/dex11_density_sensor.csv) · [Sensor-height means](../tables/dex11_density_profiles.csv)
