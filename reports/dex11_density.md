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
