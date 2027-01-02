# When tiny pose errors dominate tablet entry

## Timing on the current attempt

With tablet pose errors, current finger-based timing passed 109/160 strict checks versus 67/160 with timing borrowed from another run. The paired gain was 26.25 percentage points (95% interval 18.75 to 33.13). The advantage was concentrated under persistent bias. Under framewise noise the strict gain was 5 points with an interval spanning zero. All three schedules passed 80/80 clean layouts. [Matched timing test](dex11_tapping.md)

## New bimanual stress tests

Two changes to a frozen tablet controller increased audited completion from 29/160 to 118/160 under pose errors. The paired gain was 55.6 percentage points (95% interval 47.5 to 63.1). All 160 revised runs passed the official test, but 42 failed continuous left-hand support. [Methods and physical audit](dex11_contact.md)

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

## Can a controller actually hold the tablet while entering the code?

The short task description asked for an unlock. The installed task also asks for holding the device. The first two solvers relied on the stand. We asked whether a separate engineering revision could carry it with the left hand while the right enters the code. This test inherits the first controller, with up to 90 minutes and 120,000 new commands. It does not inherit the measurement correction from the other tablet study. Programs received only the allowed state and no official scoring during discovery.

On matched nominal starts, the inherited and revised controllers each unlocked the tablet 100/100 times. Only the revision supported it during entry. The stricter combined check rose from 0/100 to 99/100. Under randomized dynamics the revision unlocked it 95/100 times and passed the combined check 88/100 times.

![Paired hand roles and measured load](../figures/dex11_role_support.png)

The primary supplementary check requires native success, one clean sequence of entries, left-hand carry before the first key, continuous left grasp and no stand or tabletop contact between first and third key onset. We set a 50 percentage point improvement with at most five points loss of nominal score as the engineering target. We selected on development traces, then drew 100 native starts, repeating both controllers on the same starts and the native dynamics variant. The force panel is a verification subset.

| Outcome | Original | Revised | Paired change in points, 95% interval |
|---|---:|---:|---:|
| Nominal unlock | 100/100 | 100/100 | 0 [0, 0] |
| Nominal plus clean handheld entry | 0/100 | 99/100 | +99 [97, 100] |
| Randomized unlock | 100/100 | 95/100 | −5 [−10, −1] |
| Randomized plus clean handheld entry | 0/100 | 88/100 | +88 [81, 94] |

Intervals resample 100 paired scenes 10,000 times. A saturated sample can give a zero-width interval. Wilson 95% limits on the nominal combined outcome are 94.6–99.8% for the revision and 0–3.7% for the original. The 95/100 randomized native rate has a Wilson interval of 88.8–97.8%. Secondary analyses are descriptive. Five paired losses with no reverse wins would give a two-sided exact sign test of 0.0625. The percentile interval alone would exaggerate evidence for a dynamics penalty.

### What changed physically?

In the revised nominal trials, the tablet rose an average of 101.5 mm at peak. Before typing, 34 trials included a renewed fixture or table contact. All 100 were free of that support throughout entry. A second contact with the last key disqualified one trial under the strict rule, even though the simulator accepted it. With randomized dynamics there were five failed unlocks, six otherwise successful trials with a second contact on the last key and one with incomplete grasp evidence. One of the failed attempts turned the tablet through 176° at peak without a key event. We retained all of these trials.

We replayed the first 20 paired nominal starts per task at 500 Hz, checking measured state, flags and stop times against the recorded actions. During the key sequence, the revised left hand supported a mean 100.2% of tablet weight, with no support from the stand. For the original the stand supplied 102.6% and the left hand zero. The right hand applied a small downward force. The values are signed vertical forces relative to weight. The static calibration check required the stand to provide 90–110% of weight before contact. We also verified the assembly load over the half second ending at insertion. All 20 revised trials on each task passed the load check, with a Wilson interval of 83.9–100% per task.

The revised tablet routine took 479 commands on average versus 194, about 2.47 times as many. The additional capability comes at a substantial time cost. We cannot infer typical independent discovery performance from one targeted revision, or hardware safety from simulated contact geometry. Would a solver given the full task wording support the load without inheriting any controller? Would a stable grasp against the stand meet the intended instruction? The next comparison separates those questions.

Handheld engineering added 16 distinct files in 25 submissions, 124 development episodes, 60,177 commands and 691.6 worker CPU seconds. Its inherited controller used 12 distinct files in 21 submissions, 119 development episodes, 25,103 commands and 356.8 worker CPU seconds. The matched tablet comparisons used 136,605 commands and 1,982.3 worker CPU seconds. The 40 tablet force replays added 13,460 commands and 191.3 CPU seconds. No paid API was added. Model tokens and inference cost are unknown.

[Paired outcomes](../tables/dex11_held_effects.csv) · [Failures](../tables/dex11_held_failures.csv) · [Role counts](../tables/dex11_role_support.csv) · [Forces](../tables/dex11_role_force.csv) · [Replay cost](../tables/dex11_role_audit_cost.csv)

## Did the program move on before making contact?

With 1 mm and 1° errors changing every tick, a tablet controller advanced past the first digit before any sampled first-key touch on 94/100 starts. It completed none. This retrospective check follows the failure of the new full-instruction discovery E36. We used the original measurement packets to reconstruct when the program moved on, and compared that time to the sampled fingertip touches. Independent re-execution reproduced every action within 10⁻¹¹ and matched all reconstructed program transitions. The final successful touch may end the rollout before the code would next switch.

| Condition | Official | Advanced before first touch | No transition | No sampled digit contact | Repeated a digit |
|---|---:|---:|---:|---:|---:|
| Clean | 100/100 | 0/100 | 0/100 | 0/100 | 0/100 |
| Fixed error | 22/100 | 39/100 | 25/100 | 28/100 | 28/100 |
| Fresh error each tick | 0/100 | 94/100 | 0/100 | 62/100 | 3/100 |

The 95% Wilson interval for the 94 early advances is 87.5–97.2%. The categories overlap. A missed touch at 50 Hz cannot exclude brief physical contact. Motion error might explain both an apparent early transition and the task failure. A registered follow-up uses 64 new starts to change temporal filtering independently in the finger movement and the decision to advance. It asks whether fixing recognition alone improves completion by at least 25 points under temporal noise without losing more than five observed points in clean scenes. We make no inference about other agents or learning across starts.

The offline check reused 300 previously evaluated trajectories and consumed 42.4 worker CPU seconds. No new simulations or model calls were required by this audit. [Counts and pointwise intervals](../tables/dex11_tablet_timing.csv)

## Separating the decision to advance from the movement of the finger

Smoothing only the decision to advance to the next digit restored 14 of 64 tablet entries under framewise noise. The 21.9-point gain fell short of the 25-point target. Smoothing only finger motion restored none.

A follow-up crossed two choices in the same frozen policy. One channel estimates when a press occurred. The other guides the tapping finger. Either could use current pose or a causal average of up to 12 recent readings, with rotation matrices projected back to a proper rotation. This is a researcher-designed change. It receives no task state or button feedback. The initial approach and left-hand grasp use the original signals throughout. Each of 64 new starts was repeated across all 12 cells. Paired conditions share the scene and error stream within each error model. The errors were 1 mm and 1° about random axes at each reported object origin. The audit checked pose transformations on all trials and reconstructed actions and decision times on the first five per cell.

| Smoothed channel | Clean | Fixed error | Framewise error | Moved on early, framewise | No sampled press, framewise | Clean sequence with hold and completion, framewise |
|---|---:|---:|---:|---:|---:|---:|
| Neither | 64 | 11 | 0 | 61 | 48 | 0 |
| Decision | 64 | 16 | 14 | 21 | 2 | 10 |
| Movement | 64 | 10 | 0 | 62 | 53 | 0 |
| Both | 64 | 12 | 18 | 20 | 1 | 16 |

Each count is out of 64. The first three columns count official successes. An early transition means advancing past the first key before a sampled touch. A brief physical contact could occur between readings. The primary contrast gained 14 and lost zero starts, with a paired 95% bootstrap interval of 12.5 to 32.8 points and a two-sided exact discordance probability of 0.000122. Clean completion stayed at 64/64. The observed gain missed the practical criterion even though the evidence supports some effect. The secondary interaction was +6.25 points [−6.25, 18.75]. We used 10,000 resamples of whole starts. Secondary comparisons are descriptive.

Filtering the decision alone greatly reduced the count of starts without any sampled key contact. It also produced repeated key onsets on 24 noisy starts, compared with zero without filtering in this panel. A longer dwell or a missed release could be costly. Under fixed error every variant yielded just 4/64 completions with a clean sequence and continuous left hold. A temporal average has no reason to remove a stable spatial offset. One design question is whether a finger's measured response to contact can provide a more reliable event marker. No persistent learning is involved.

The 768 trials used 507,067 commands and 6,806.1 worker CPU seconds. Verification and reconstruction used 40.2 CPU seconds. No additional paid service was used. Model usage and inference cost remain unknown.

[Counts and marginal Wilson intervals](../tables/dex11_tablet_channels.csv) · [Paired estimates and interaction](../tables/dex11_tablet_channel_contrasts.csv)

## Can the tapping finger itself signal a press?

The joint position of the pointing finger changes under load. Movement alone could reproduce this signal. In fresh development we compared a smoothed baseline with a longer approach, a coarse joint-response detector, and both changes together. The combined version passed our clean key, continuous grasp and 5 mm sampled contact check on 24/27 trials including 9/9 clean starts. The baseline passed 12/27. Only the combined version reached the 80% qualification threshold. These are development checks across nine layouts, without official scoring. The search used 58,346 commands over 165 development episodes, excluding the earlier parent and smoothing work.

The registered comparison pairs all four programs on 80 new scenes under clean measurements, persistent 1 mm and 1° bias and framewise error of the same size. The primary outcome adds official success to the physical check, averaging the two error conditions within each scene. We seek a 30-point gain over the smoothed baseline, with a positive lower paired 95% interval and at most a five-point observed clean loss. The individual components and interaction are secondary. This is feedback during one execution.
