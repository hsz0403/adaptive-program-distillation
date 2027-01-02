# When is another camera image worth acquiring?

January 2, 2027 · RQ2 and RQ3 · Frozen Heuristic Learning motor and classical visual engineering

A second RGB image increased physically supported hammer completions from 13/64 to 57/64 under fixed camera calibration. The gain was 68.8 percentage points with a paired 95% interval of 57.8 to 79.7. On 64 different layouts the same two-image program passed 53 with the nominal view and zero with official visual randomization. All 64 randomized failures occurred before the first motor command.

![Matched hammer trials and Wilson intervals](../figures/dex11_strike_images.png)

## What did the second image change?

The two visual conditions used the same reset pixels and produced identical first 102 actions on every layout. Only one obtained a fresh 640 × 640 ego image at 2.04 seconds. The motor received a pose estimate from images, nominal geometry, known fixed calibration and 50 Hz proprioception. No depth, masks, measured object poses, evaluator signals or further model calls were available to the visual program. A separate reference received simulator poses.

| Test | Images available | Initial detection | Official | Physical screen | Wilson 95% interval |
|---|---|---:|---:|---:|---:|
| A, privileged reference | State only | Inapplicable | 64/64 | 64/64 | 94.3 to 100% |
| A, fixed camera | Reset | 64/64 | 13/64 | 13/64 | 12.3 to 31.7% |
| A, fixed camera | Reset and second | 64/64 | 57/64 | 57/64 | 79.1 to 94.6% |
| B, fixed camera | Up to two | 60/64 | 53/64 | 53/64 | 71.8 to 90.1% |
| B, visual randomization | Up to two | 0/64 | 0/64 | 0/64 | 0 to 5.7% |

The second view converted 44 failures and lost no successes, with 20 ties. Median hammer-face position error in A started at 5.21 mm in both conditions. At the second reading it was 20.20 mm without an update and 9.29 mm with it. At command 157 it was 20.23 and 5.95 mm respectively, measured on all 64 layouts per arm. Later movements can themselves change the estimation problem. No second reading fell back to the prior. We did not test whether this was the best possible observation time.

## Where does generalization fail?

Study B used a disjoint set of native layouts. The same visual program kept its nominal calibration while the official environment varied viewpoint, lighting and textures together. Of the 60 fixed-view starts that reached execution, 53 passed. There were no conditional successes to estimate in the randomized condition because it never reached execution. The paired loss was 82.8 points (95% interval 73.4 to 92.2), with 53 losses, no wins and 11 ties. This shows a limit of the current initialization procedure. The [earlier twelve-layout diagnostic](dex11_hammer_vision.md) found that changing viewpoint alone or changing lighting and table appearance alone reduced initial localization to 0/12. The 64-layout trial measures their combined effect on completion. Individual lighting and texture effects remain unresolved.

## How much did the second image cost?

| Study A | Images charged | Commands | Trial CPU seconds | Failed-trial CPU seconds | Images per pass | Trial CPU seconds per pass |
|---|---:|---:|---:|---:|---:|---:|
| Privileged | 0 | 12,736 | 189.83 | 0 | — | 2.97 |
| Reset only | 64 | 53,759 | 628.09 | 569.63 | 4.92 | 48.31 |
| Two frames | 128 | 17,240 | 352.21 | 83.84 | 2.25 | 6.18 |

The second image doubled exposures per attempt, but failed attempts consumed many more actions. Including failures, two images required fewer exposures per completion. The median second estimate took 25.5 ms in this simulation, longer than one 20 ms control interval. Simulated success alone cannot establish real-time feasibility. In B, 124 fixed-camera images and 64 randomized images were charged. The randomized arm consumed 164.96 trial CPU seconds despite issuing no commands. Cost per success is undefined there. Timing summaries for executed actions exclude cases with no actions. These ratios pool all trial CPU, including simulation, and exclude separate verification. A quality-matched economic break-even claim would require comparable reliability.

The two hammer studies used 3,322.91 CPU seconds and 3,651 allocated core seconds in 130 allocations, including auditing. Summed eligible queue time was 2,130 seconds across jobs. No GPUs or additional paid APIs were used. The inherited motor discovery and visual engineering costs are separate. Model inference costs are unknown.

## Evidence standard and limits

Each test used a separately registered cohort of 64 paired new layouts, frozen before testing. We resampled layouts 20,000 times per primary comparison. Two-sided exact discordance probabilities were 1.14 × 10⁻¹³ and 2.22 × 10⁻¹⁶, both below .025 even if treated as one two-test family. The preregistered effect thresholds were 10 and 20 percentage points. The sample units are layouts for one controller. Tests A and B do not provide independent policy discoveries.

A pass requires native success, approximately 40 mm or more of nail travel, a loaded descending strike with two or more grasp groups at impact onset, and at most 5 mm sampled hand overlap. Native physics replay verified strike events at simulator substeps. Overlap was checked at command boundaries and can miss transient penetration. The same-hand check, loaded strike and native counts agreed here. The two studies kept every rejected start. These tests isolate sensing for one frozen Heuristic Learning motor program with an engineered visual front end. They measure within-episode correction. Persistent adaptation and performance on real hardware remain open.

**For review.** Would a camera calibration procedure driven by visual landmarks survive new views, and how much execution delay can the second reading tolerate?

[Rates](../tables/dex11_strike_rates.csv) · [Paired comparisons](../tables/dex11_strike_pairs.csv) · [Localization](../tables/dex11_strike_error.csv) · [Timing and failures](../tables/dex11_strike_usage.csv) · [Job costs](../tables/dex11_strike_costs.csv)

## Independent timing study

At the same 40 ms delay, advancing a hammer image by two control steps raised audited strikes from 7/64 to 49/64. The paired gain was 65.6 percentage points, with a 95% interval of 53.1 to 76.6. This is a scheduled measurement for one frozen HL motor in simulation. In 22 of 60 early updates, visual processing alone exceeded one 20 ms control period. The delay experiment does not validate a real-time implementation. [Camera delivery](dex11_arrival.md)
