# How much does the contact measurement change the result?

## Contact during the grasp

Increasing grip pressure on a 25% heavier simulated carton reduced late contact depth. The hand then exceeded the same 5 mm limit earlier. Reducing pressure at the first fingertip moved the early peak to another finger in all 18 final development trials. All 18 final attempts passed the official bucket task and physical delivery check. Zero passed the added hand contact screen at either 50 or 500 Hz. No revision advanced to independent testing. [Full engineering results](dex11_bucket_grip.md)

January 2, 2027 · RQ2 and RQ3 · Physical generalization and the cost per completed task

We asked whether faster Heuristic Learning programs still qualify at higher measurement resolution and under a heavier load. Three studies kept the original controllers and official criteria. We distinguish benchmark success, a task-specific physical witness, and an additional numerical contact screen. The 5 mm cutoff is a diagnostic of simulated geometry. It does not establish physical safety. No model was called during execution and no controller received the contact measurements.

## A faster fold can fail a cost and quality target

The faster glasses program completed all 100 layouts. With a 5 mm overlap screen it qualified on 99 at the usual 50 Hz check and 81 at 500 Hz. In the 80 pairs reserved for the follow-up measurement, the revision had 14 more missed violations than the parent (+17.5 points, paired 95% interval 10.0 to 26.3).

![Contact phase and commands per qualifying delivery](../figures/dex11_contact_sampling.png)

The selected revision and its parent used identical nominal layouts. Both folded and placed the glasses on all 100. Our extra check requires placement and release, clearance of at least 10 mm, and peak overlap at most 5 mm across all contacts. The 50 Hz result is the original endpoint. We replayed unchanged actions at 500 Hz and checked states and success. Four missed peaks in the first 20 revised trials motivated a registered follow-up on the other 80. Those layouts already had 50 Hz outcomes. The new timing analysis is exploratory.

| Layouts | Monitoring | Faster qualified | Parent qualified | Relative cost per qualified delivery, 95% interval |
|---|---|---:|---:|---:|
| Remaining 80 | 50 Hz | 79 | 80 | 0.576 [0.568, 0.591] |
| Remaining 80 | 500 Hz | 65 | 80 | 0.700 [0.640, 0.784] |
| All 100 | 50 Hz | 99 | 100 | 0.574 [0.568, 0.586] |
| All 100 | 500 Hz | 81 | 100 | 0.702 [0.646, 0.779] |

We divide all commands, including failed attempts, by the number of qualified deliveries. The revision used 65,465 commands and the parent used 115,167. Ratios divide the revision's cost by the parent's. Intervals use 10,000 paired layout resamples. Our original target required a ratio at most 0.75 and no more than five percentage points of lost qualification. The 500 Hz point estimate still meets the cost threshold, while the reliability loss exceeds it. This prevents a performance-matched economic claim.

The 19 peaks above 5 mm were all between the glasses and the box bottom. Total time above threshold ranged from 2 to 12 ms per affected episode. Three peaks occurred after the final hand contact with the glasses. Sampling once every 20 ms at different offsets caught between zero and 17 of the 19 episodes. These contacts can therefore be missed systematically. A stronger follow-up would change approach speed or release height on new development scenes while scoring every substep.

[Cost ratios at 4 to 6 mm](../tables/dex11_depth_ratio.csv) · [Clock offsets](../tables/dex11_depth_clocks.csv) · [Peak timing](../tables/dex11_depth_timing.csv) · [Missed peaks](../tables/dex11_depth_missed.csv) · [Original comparison](dex11_glasses.md)

## How much would perfect yaw sensing buy?

A fixed watering revision qualified on 160/160 perturbed layouts at 50 Hz and 158/160 with the finer contact check. Accurate sensing qualified on 160/160 at both rates. This comparison leaves little measured room for calibration.

Each of 160 new native layouts received a true sprayer yaw change and a separate persistent yaw error, each uniform over ±10 degrees. A second panel used 16 layouts at each of the four extreme combinations. These are custom perturbations. We compared a fixed tapered correction, an earlier midpoint correction and the same inherited motor given accurate measurement. The additional check requires a sustained aimed pull, hand support and hand overlap within 5 mm. Replay checked aim and grip continuously during the pull. No originally witnessed trial lost the aim or grip check.

| Panel | Program | Native | Witnessed | Joint at 50 Hz | Joint at 500 Hz |
|---|---|---:|---:|---:|---:|
| Main, 160 | Fixed revision | 160 | 160 | 160 | 158 |
| Main, 160 | Midpoint | 152 | 152 | 152 | 152 |
| Main, 160 | Accurate measurement | 160 | 160 | 160 | 160 |
| Extremes, 64 | Fixed revision | 64 | 64 | 64 | 64 |
| Extremes, 64 | Midpoint | 48 | 48 | 38 | 37 |
| Extremes, 64 | Accurate measurement | 64 | 64 | 64 | 64 |

The prespecified test required at least 95% joint qualification and a one-sided 95% upper bound below five points on the frequency of accurate-only passes. We counted zero at 50 Hz, exact upper limit 1.85%. At 500 Hz we counted two, exact upper limit 3.88%. The paired advantage at 500 Hz was 1.25 points [0, 3.13]. The worst fixed overlap in this panel went from 4.991 to 5.053 mm. The refinement is a sensitivity analysis. Neither analysis rules out other benefits from feedback or memory in other environments. We did not run a memory experiment on this small residual gap.

[Original rates](../tables/dex11_spray_control.csv) · [Peak checks](../tables/dex11_spray_checks.csv) · [Threshold curves and Wilson intervals](../tables/dex11_spray_rate.csv) · [Paired comparisons](../tables/dex11_spray_contrast.csv) · [Earlier ambiguity tests](dex11_watering.md)

## Can a randomized scene reveal its hidden load?

Increasing only the simulated carton mass by 25% raised hand overlap above 5 mm in 45/48 bucket lifts, up from 0/48 (+93.8 points, 95% interval 85.4 to 100). All 96 still passed the delivery check.

A prior dynamics study linked heavy cartons with one end of the bucket position range. The native simulator reuses a random draw so that bucket position and carton mass had a correlation of −1 in the new native panel. With independent streams the observed correlation was 0.22. We then intervened on carton body mass within each scene, leaving initial geometry, inertia, bucket mass and handle friction unchanged. We verified the actual parameters and observations. This isolates a simulated mass change under the benchmark convention. It is a limited model of changing an object's material.

| Setting, 48 layouts each | Revised above 5 mm | Revised above 10 mm | Parent above 5 mm | Parent above 10 mm |
|---|---:|---:|---:|---:|
| Official dynamics | 6 | 2 | 48 | 0 |
| Independent dynamics | 11 | 4 | 48 | 0 |
| 0.75 times mass | 0 | 0 | 48 | 0 |
| Nominal mass | 0 | 0 | 48 | 0 |
| 1.25 times mass | 45 | 23 | 48 | 0 |

All 480 episodes achieved native and witnessed loaded lift. The hand peak involved the carton in all of them. This screen samples at 50 Hz. The threshold difference for the revision exceeded the prespecified 20 points with a positive paired lower bound. Mean peak depth increased from 4.66 to 11.15 mm, a paired rise of 6.49 mm [5.18, 7.86]. The parent already failed the 5 mm screen at nominal mass. The 10 mm screen reveals how strongly the high-load tail differs between the programs.

The reported reset gap from the carton bounding geometry was −7 mm throughout. Carton support on the table was observed during settling and the hand did not yet touch the object. At command 250 the heavy cartons had risen 166 mm on average from their settled height, versus 214 mm for the nominal cartons. Last hand contact occurred about 40 commands later with extra mass. Slippage and late release are plausible causes. The experiment identifies an effect of mass on depth. It leaves the mechanism open. We started a separate development comparison of transport, grip and release changes.

[Mass and trajectory summaries](../tables/dex11_carton_load.csv) · [Paired effects](../tables/dex11_carton_pairs.csv) · [Original bucket results](dex11_bucket.md)

## Costs and scientific review

Rechecking 200 glasses trials at every physics step used 2,349.08 CPU seconds. The 672 watering trials used 1,760.54 CPU seconds and 1,936.75 for full replay including the pilot replays. The new bucket panel used 3,082.00 CPU seconds for 480 trials. These are overlapping accounting categories with earlier reports. The cost table separates executed commands from replays and analysis. Discovery, waiting and model costs are separate. No measured model price or deployment break-even is available. [Simulation and replay totals](../tables/dex11_depth_cost.csv)

Each uncertainty calculation resamples layouts within one program pair or family. The watering and bucket contrasts use 10,000 paired draws, with watering extremes stratified by corner. Primary decisions are separate by study. All extra thresholds, clock phases and proposed mechanisms are exploratory. No claim covers a population of independently discovered algorithms. The apparent benefits of changing physical checks differ across tasks because the monitored contacts also differ.

For review, should the paper always report cost over a range of sampling frequencies and thresholds? Should contacts after release be charged to control quality when they are consequences of an earlier action? Can a stronger fixed grasp remove the mass effect without extra observations?
