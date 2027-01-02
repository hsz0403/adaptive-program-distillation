# The second hammer image mattered at planning time

Heuristic Learning · January 2, 2027 UTC · RQ2 and RQ3 · Prospective paired RGB evaluation

At the same 40 ms delay, advancing a hammer image by two control steps raised audited strikes from 7/64 to 49/64. The paired gain was 65.6 percentage points, with a 95% interval of 53.1 to 76.6. By swing time the two schedules had similar median hammer-face errors, 5.78 and 6.02 mm. With earlier delivery the motor changed its commands at step 103. With later delivery it first changed them at 157 or 158.

![Hammer camera timing, audited strikes and hammer-face errors](../figures/dex11_arrival.png)

## What did we change?

A small [development experiment](dex11_exposure.md) suggested that the detector could locate a tool well after the motor had committed to a swing. We asked whether scheduling capture earlier would recover the benefit of an instantaneous measurement. The primary comparison keeps the two-command delivery lag and the opportunity to obtain two images fixed. Both methods receive an initial image. Capture at step 100 makes the next estimate available at step 102, when the program plans its strike. Capture at 102 delivers it at 104. Each command spans 20 ms. Images acquired at 102 for immediate and delayed use are identical on matched layouts.

The camera has fixed calibration. An engineered non-neural vision module supplies an inherited, frozen manipulation program with its estimate. During execution it uses the ego image, robot measurements, known nominal geometry and past estimates. Simulator poses, contacts and impact checks are evaluator information. This is a deployment intervention on one discovery. It does not test independent visual discovery or autonomous adaptation across episodes.

## Outcomes on 64 new layouts

| Second exposure and delivery | Images delivered | Official | Loaded impact | Also passes overlap screen | Wilson 95% |
|---|---:|---:|---:|---:|---:|
| None | 64 | 12 | 12 | 12 | 11.1–30.0% |
| 102 to 102 | 124 | 49 | 49 | 49 | 64.9–85.3% |
| 102 to 104 | 124 | 7 | 7 | 7 | 5.4–20.9% |
| 100 to 102 | 124 | 49 | 49 | 49 | 64.9–85.3% |
| 97 to 102 | 124 | 51 | 51 | 51 | 68.3–87.7% |

Every row includes four initial detection failures on the same four layouts. Position diagnostics use the remaining 60. We required official completion, a loaded downward hammer contact driving the nail, and at most 5 mm of sampled hand overlap. Replaying physics at substeps verified the strike. The evaluator independently replayed sensor deliveries and checked the full action stream.

The early schedule won 42 pairs, lost none and tied 22. The only primary test passed the registered 15-point margin, positive lower bound and exact two-sided discordance test (p = 4.55 × 10⁻¹³). We resampled whole layouts 20,000 times. All other comparisons are descriptive. Immediate delivery and early capture each passed 49 layouts but differed on two. The 100 ms schedule passed 51, winning four and losing two relative to early capture. This small difference cannot establish a preference for longer delays.

## Why a better late estimate can still fail

At planning, the median error was 19.72 mm in the late condition and 6.54 mm with early capture. The late image improved the estimate by the swing, but the action sequence still matched the single-image control through step 156 on all 60 paths. The late schedule actually won two and lost seven pairs against that control. Its paired interval spanned −17.2 to +1.6 points. Early capture changes image content as well as availability. The secondary comparison of the same step-102 pixels with immediate versus late delivery also produced 42 wins and no losses. That control strengthens the interpretation that the decision time matters.

## Compute and next question

This is a scheduled measurement for one frozen HL motor in simulation. In 22 of 60 early updates, visual processing alone exceeded one 20 ms control period. The delay experiment does not validate a real-time implementation. Median update processing under early capture was 18.14 ms and the 95th percentile was 25.68 ms. The reset image was processed before the first command. Processing was synchronous and delivery was imposed by the experiment. Rendering, transport and control would also consume time on a physical system.

The 320 trials and their checks used 162,313 commands, 560 RGB frames, 3,682.71 CPU seconds and 3,866 allocated core seconds. The sum of eligible queue times over 65 allocations was 6,929 seconds. Image rendering used 352.76 CPU seconds in the test episodes. No GPU or new paid API use. Historical motor discovery and perception development are separate. Model inference costs remain unknown.

A separately registered replay decomposes the position errors by direction. For review, would a controller that replans after late delivery recover without changing the exposure schedule? The present experiment cannot answer that question.

[Arm counts and time](../tables/dex11_arrival_counts.csv) · [Rates](../tables/dex11_arrival_rates.csv) · [All paired contrasts](../tables/dex11_arrival_pairs.csv) · [Pose errors](../tables/dex11_arrival_tracking.csv) · [Compute](../tables/dex11_arrival_cost.csv)

## Decision-time errors

In the hammer study, earlier sensing reduced the estimated height error relative to the nail in 56 of 60 visible layouts at planning. By the swing the count was 31 of 60. [Replay and error decomposition](dex11_height.md)
