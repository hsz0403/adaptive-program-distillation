# When tiny pose errors dominate tablet entry

## Question and experiment

Does one frozen controller keep its nominal performance when estimates of tablet and stand pose are imperfect? We tested the same 100 scene configurations with exact state, fixed bias, and errors resampled every control step. Each pose independently received a 1 mm translation and a 1 degree world-axis rotation about its reported origin. The table and robot state remained unmodified. No internal progress or key acceptance flags reached the controller. The perturbation levels were specified before this evaluation. Classification of physical failure modes was exploratory.

![Tablet outcomes from 100 matched starts per condition](../figures/dex11_tablet.png)

| Measurement | Native success | 95% Wilson interval | Paired change from exact state | 95% paired interval |
|---|---:|---:|---:|---:|
| Exact | 100/100 | 96.3 to 100% | Reference | |
| Persistent bias | 12/100 | 7.0 to 19.8% | −88 points | −94 to −81 |
| Independent each step | 18/100 | 11.7 to 26.7% | −82 points | −89 to −74 |

Each interval concerns starts for a single discovery. The nominal baseline always succeeded, so the empirical paired bootstrap for a change is a rescaled binomial draw. We used its exact percentile bounds. The same starts were reused across conditions. These are secondary estimates without a family-wide claim. We have no evidence here that either error process is universally harder.

## Contact-level diagnosis

The tablet remained on its stand at the final step in every trial. Under fixed bias, 39 starts recorded no press, 36 repeated a key before completing the sequence, seven stopped at an incomplete correct prefix and six took a different wrong path. With changing noise, 77 of 82 failures involved a repeated key. Four other failures took a different wrong path and one stopped at a prefix.

The native benchmark accepts the correct prefix and then enters a confirmation phase. Twelve of the 18 temporal-noise successes included another press after the accepted sequence. Only six of the 100 noisy trials produced exactly the requested sequence with no extra press. The primary score remains 18/100. This distinction matters for uses where repeated input is costly.

## Mechanisms to challenge

A key roughly 0.32 m from the pose origin can shift by about 5.6 mm under a 1 degree rotation. This lever arm makes an angular error potentially more consequential than the added translation. We registered a matched translation-only and rotation-only comparison after observing the combined result. Repeated contacts provide a competing mechanism. The frequency of repeated contacts does not establish why they arose.

A separate engineering condition will test whether stand geometry can regularize the measured pose. This could trade robustness to noise for brittleness to a changed apparatus. We therefore validated a custom reset rotating the stand and tablet together. Each of 0, ±3 and ±8 degrees retained stable support on four development scenes. The original policy succeeded in all four at each angle. This is a reachability check, with only four unique scenes and a 95% Wilson interval of 51.0% to 100% at each angle. Custom resets remain separate from official scores.

Should scientific evaluation require reporting both prefix success and clean entry? Is robustness tied to known fixture alignment an acceptable assumption for benchmark comparisons? Any recovery under engineered geometry should be separated from between-episode learning.

[Contact counts and paired estimates](../tables/dex11_tablet.csv) · [Evaluation resources](../tables/dex11_evaluations.csv) · [Broader physical audit](dex11_failure_analysis.md)

The three tablet conditions consumed 94,562 control steps and 1,197.8 worker CPU seconds, excluding follow-up diagnostics. No GPU or separately billed model. Discovery inference cost is unknown.

## How much of the loss comes from angular error?

We isolated the two perturbations on the same 100 scenes and directions. With fixed error the original program succeeded 11 times with 1° rotation alone and 80 times with 1 mm translation alone. The paired change was −69 percentage points, 95% interval −79 to −59. Rotation helped in three pairs and hurt in 72. With fresh errors each step the comparison was 16 versus 99, a change of −83 points with interval −90 to −75. It hurt in 83 pairs and helped in none.

The intervals resample 100 paired starts 10,000 times per mode. Both exact two-sided paired discordance tests have Holm-adjusted p below 0.001 across two comparisons. This follow-up was motivated by the original failures. It uses the same program and scenes. One degree about the object origin can displace the key row by 5.6 mm. Comparing it with 1 mm translation does not hold fingertip target displacement constant. We will separate orientation from displacement at the button.

The four component conditions used 134,493 control steps and 1,752.5 CPU seconds. [Paired component results](../tables/dex11_pose_components.csv)

## Does a second independent discovery have the same weakness?

A new controlled solver received the same short goal, 3,600-second and 80,000-command limits, a disjoint development bank and no access to the first program or its scores. Each independently selected controller was frozen before drawing its own 100 evaluation scenes. The two discovery sessions used separate evaluation starts, so the comparison between solvers is unpaired. Isolation used fresh contexts and scoped workspaces on shared infrastructure.

| Condition | First discovery | Second discovery |
|---|---:|---:|
| Native nominal | 100% [96.3, 100] | 100% [96.3, 100] |
| Native randomized dynamics | 100% [96.3, 100] | 100% [96.3, 100] |
| Fixed measurement error | 12% [7.0, 19.8] | 28% [20.1, 37.5] |
| Fresh error each step | 18% [11.7, 26.7] | 46% [36.6, 55.7] |

Intervals are 95% Wilson intervals over starts conditional on each frozen program. At 1 mm and 1° the second program also suffered a large loss, with less severe degradation. Two discoveries cannot establish a typical sensitivity or its cause. In the second nominal cohort all 100 entries had clean key contacts, all used the stand throughout entry and none had sampled left-hand contact with the case. This repeats a shortcut allowed by the abbreviated instruction. The separate full-description condition will test how often explicit roles change the solution.

The second discovery used 8 distinct files in 15 submissions, 95 development episodes, 18,412 commands and 279.4 worker CPU seconds. Evaluation across its four conditions used 173,619 steps and 2,219.7 CPU seconds before audits. No extra paid inference or accelerator. Model usage is unknown. [Both discoveries](../tables/dex11_tablet_rediscovery.csv)

## Which point does an angular error move?

The original controller lost most of its reliability under a one-degree attitude error. The center of the middle button is about 0.32 m from the reported origin. Rotating the reported pose by one degree can displace that button by up to 5.6 mm. We asked whether moving the button explains the loss. We reused the 100 original starts and error directions for two diagnostic transformations. In the first, rotate the reported pose about the middle button. In the second, translate the pose to reproduce the original displacement of that button without an angular change. All interventions affect measurement only. A gain of 20 percentage points from fixing the middle button was the prespecified threshold for this follow-up.

| How the pose was changed | Fixed within trial | Redrawn at each command |
|---|---:|---:|
| Original rotation about the object origin | 11/100 | 16/100 |
| Rotation about the middle button | 56/100 | 100/100 |
| Translation matching the middle button's displacement | 13/100 | 17/100 |

Keeping the center fixed improved success by 45 points [33, 56] under bias, with 50 improvements and five losses. It improved success by 84 points [77, 91] under temporal noise, with 84 improvements and zero losses. Both Holm-adjusted paired exact tests gave p < 10⁻⁸. We resampled paired starts. The displacement alone reproduced much of the failure. The 44 remaining failures with fixed bias show that center displacement is an incomplete explanation. The outer keys still moved by up to 1.22 mm.

[Pose interventions](../tables/dex11_tablet_pivot.csv) · [Paired estimates](../tables/dex11_tablet_pivot_tests.csv)

## A fixed revision on 100 new starts

Before drawing scenes, we froze a revision using the known geometry of the supporting fixture and within-episode measurements. The parent is exactly the original controller, rerun here on new scenes. Pose errors act on the reported origin and attitude together. The same measurement directions and starts were supplied to each program. No information passes between episodes. We asked for an average paired gain of 20 points across the two error conditions, with a positive lower interval endpoint and at most five points of nominal decline.

| Condition | Parent | Revised | Change in percentage points (95% interval) |
|---|---:|---:|---:|
| Native nominal | 100/100 | 100/100 | 0 [0, 0] |
| Native randomized dynamics | 100/100 | 100/100 | 0 [0, 0] |
| Bias of 1 mm and 1° | 13/100 | 100/100 | +87 [80, 93] |
| Framewise error of 1 mm and 1° | 12/100 | 100/100 | +88 [81, 94] |

The mean improvement was **87.5 percentage points [82.0, 92.5]**. The unit was a paired scene averaged over its two error conditions, with 10,000 resamples. On this measure 96 scenes improved, four tied and none worsened. A 100/100 result has 95% Wilson limits of 96.3–100%. Constant paired contrasts produce degenerate empirical intervals. Repeated key onsets accounted for 83 of the parent's 88 failures with framewise error. The revised program produced the three required inputs in order in every condition. Both programs used the fixture. The test does not establish grasping ability or persistent learning.

### Does the revision require one orientation?

We rotated the stand and tablet as a unit around a vertical axis. In a separate custom test, each policy had 20/20 clean entries at each of 0°, ±3° and ±8°. The 95% Wilson interval is 83.9–100% at each angle. The paired change and observed losses were zero in each comparison. We checked the physical transform, observations, contact order and continuous fixture support on all 200 runs. The same 20 scenes recur across angles. Neither measurement bias nor free movement of the screen was tested in this rotation check. A follow-up crosses pose bias with rotation on fresh scenes.

The paired tablet study, its fixture rotation check and four additional error interventions together used 366,725 commands and 5,615.4 CPU seconds. The engineering revision added 20 distinct files in 24 submissions, 185 development episodes, 36,380 commands and 567.9 worker CPU seconds. The parent used 12 distinct files in 21 submissions, 119 development episodes, 25,103 commands and 356.8 worker CPU seconds. No GPU or separately billed inference. The coding model's usage and cost are unknown. How much of the gain survives an imperfect fixture model or a genuinely mobile screen? Those limit how far this result can generalize.

[All engineered outcomes](../tables/dex11_tablet_engineering.csv) · [Paired estimates](../tables/dex11_tablet_paired.csv) · [Fixture rotations](../tables/dex11_tablet_yaw.csv)
