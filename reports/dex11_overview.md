# Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation

## Short contact histories

In four new tablet layouts, averaging three finger readings yielded 7/8 strict passes under 0.25 milliradian noise. The original controller passed 2/8 and a fixed schedule passed 5/8. Doubling the simulated noise left only 1/8 passes with averaging. At this level the fixed schedule still passed 5/8. [Decision analysis](dex11_smooth.md)

## Closed-loop finger noise

A tablet pilot found 8/8 strict passes with exact finger angles and 8/8 under either sign of constant 0.25 milliradian bias. With 0.25 milliradian frame noise the same controller passed 0/8. A fixed schedule passed 6/8 under every finger condition. A change in press timing alone is a poor proxy for failure. [Decision analysis](dex11_precision.md)

## Finger measurement precision

On 240 archived tablet paths, all 720 finger responses followed sampled contact with the intended key. The median delay was 40 ms. Adding 0.25 milliradians of Gaussian noise to the decision signal changed at least one event time on 236/240 paths. The effect reached all 80 layouts in at least one condition. [Decision analysis](dex11_joint.md)

## Assembly sensing after a push

On four assembly layouts with four push directions each, a finger-motion detector fired one command after onset in 16/16 cases. Taking a pose reading immediately yielded 3/16 physical insertions. Waiting 20 commands yielded 5/16. A fixed late reading gave 16/16 insertions with the same three readings on pushed trials. None of the 140 pilot trials passed the separate two-hand hold requirement. The detector failed its prespecified expansion rule. [Trigger study](dex11_trigger.md)

## Cross-task calibration costs

With a shared height error, a stored photography calibration and a fresh Hanoi probe each gave 64/64 strict Hanoi passes. Reuse saved 4.776 simulated seconds on Hanoi (paired 95% interval 4.771 to 4.780). Charging both tasks reversed the time difference. Probing during photography took 0.068 seconds longer overall (0.047 to 0.090). The two-task pass counts were 64/64 and 61/64, respectively. [Two-task study](dex11_reuse.md)

## Timing on the current attempt

With tablet pose errors, current finger-based timing passed 109/160 strict checks versus 67/160 with timing borrowed from another run. The paired gain was 26.25 percentage points (95% interval 18.75 to 33.13). The advantage was concentrated under persistent bias. Under framewise noise the strict gain was 5 points with an interval spanning zero. All three schedules passed 80/80 clean layouts. [Matched timing test](dex11_tapping.md)

## Paying for a second image

At the same 40 ms delay, acquiring the second hammer image two control ticks earlier raised physical passes from 1/8 to 5/8. By swing time the median position errors were similar, 3.9 and 4.1 mm. In a different four-layout integration test, a single shared calibration and a fresh post-lift image both gave 4/4 audited photographs. Uncorrected wrist propagation gave 0/4. All twelve of these image-based attempts passed the official score. [Timing and calibration](dex11_exposure.md)

## A saved-image check

One reset RGB image and wrist-based tracking yielded 8/8 official photographs, with both hands performing their roles. The subject met the crop boundary in every saved image. None passed the separate framing audit. One exact post-lift pose correction restored 8/8 audited captures. A second RGB view reduced median optical-axis error from 8.70° to 1.17° on these same eight paths. A fixed calibration could explain much of this improvement. [Optical evidence](dex11_lens.md)

## Which state measurements matter?

With external state at 0.5 Hz, the frozen hammer program achieved 29/64 loaded strikes. Correcting height alone at one decision gave 64/64. Updating every hammer field except height gave 4/64. A wrist-based height estimate also gave 64/64 and needed no extra external reading. Across 50 paired layouts, removing information about a push from the camera pose increased residual error by 0.331 mm (95% interval 0.316 to 0.347). Every two-handed trial still passed the physical screen. [Matched interventions](dex11_selective_feedback.md)

## Hammering from one or two images

A second RGB image increased physically supported hammer completions from 13/64 to 57/64 under fixed camera calibration. The gain was 68.8 percentage points with a paired 95% interval of 57.8 to 79.7. On 64 different layouts the same two-image program passed 53 with the nominal view and zero with official visual randomization. All 64 randomized failures occurred before the first motor command. [Paired tests and costs](dex11_strike_images.md)

## Responding to an unexpected push

Three independently discovered assembly observers changed motor commands 20 ms after a strong push, before any new object reading. Two supported four physical insertions out of four. The third supported two. None established a simultaneous two-hand hold at entry. In a separate microwave pilot the active eight-reading rule passed 10/10 pushes, compared with 9/10 for uniform and late fixed readings. One layout accounts for that difference. Reserving the last reading did not improve the four-reading result. [Timing and alternatives](dex11_sensing_events.md)

## Does a late image arrive in time?

A second RGB image reduced median mouse click-point error from 18.54 to 1.65 mm in the nine layouts that reached it. All 12 layouts produced physical clicks in both conditions. Adding a late-click and contact screen left 0/12 passes with one image and 1/12 with two. At 500 Hz, 11 of the 12 image-guided pushes had already exceeded 5 mm of hand overlap before the second reading. Even an exact mouse pose at that time produced only 1/12 late clicks within the limit. [Mouse experiment](dex11_mouse_vision.md)

## Contact during the grasp

Increasing grip pressure on a 25% heavier simulated carton reduced late contact depth. The hand then exceeded the same 5 mm limit earlier. Reducing pressure at the first fingertip moved the early peak to another finger in all 18 final development trials. All 18 final attempts passed the official bucket task and physical delivery check. Zero passed the added hand contact screen at either 50 or 500 Hz. No revision advanced to independent testing. [Full engineering results](dex11_bucket_grip.md)

## Additional camera measurements

On six new development layouts a second ego image reduced median hammer face error at planning from 20.8 to 5.3 mm. One frame produced 1/6 loaded strikes within the hand contact limit. Two frames produced 6/6, as did privileged control. The reset detector localized both landmarks within 15 mm on 10/12 fixed scenes and 0/12 under official visual randomization. Changing just the viewpoint or just the lighting and table appearance also gave 0/12. This second panel measures localization only. [Verification and costs](dex11_hammer_vision.md)

## Updated measurement and load tests

The faster glasses program completed all 100 layouts. With a 5 mm overlap screen it qualified on 99 at the usual 50 Hz check and 81 at 500 Hz. In the 80 pairs reserved for the follow-up measurement, the revision had 14 more missed violations than the parent (+17.5 points, paired 95% interval 10.0 to 26.3). Increasing only the simulated carton mass by 25% raised hand overlap above 5 mm in 45/48 bucket lifts, up from 0/48 (+93.8 points, 95% interval 85.4 to 100). All 96 still passed the delivery check. [Evidence and limitations](dex11_contact_sampling.md)

## Previous results

## Can HL discover a reusable physical estimator?

Three independent HL searches produced frozen assembly estimators. At steps between 2 Hz measurements, the mean peg position errors were 0.313, 0.764 and 0.311 mm on six development trajectories per search. Holding the last pose gave 61.5 to 63.0 mm on those same movements. This is a replay of selected development programs. All 157 recorded development episodes reproduced their estimates exactly with unrequested poses removed. We have no blind estimate of task benefit from these results. [Development audit](dex11_source_observers.md)

Concurrent studies already test informative probes, memory, the cost of calibration and successive program revisions. The sharper question is whether one frozen estimator improves physical performance across multiple existing task controllers. [Concurrent studies](dex11_world_review.md)

## New bimanual stress tests

Two changes to a frozen tablet controller increased audited completion from 29/160 to 118/160 under pose errors. The paired gain was 55.6 percentage points (95% interval 47.5 to 63.1). All 160 revised runs passed the official test, but 42 failed continuous left-hand support. On a custom Hanoi test, the same program passed all 156 legal manipulation checks with mass changes alone or sensor bias alone. With both changes together it passed 151/156. The 3.2-point drop fell short of the registered ten-point threshold. [Methods and physical audit](dex11_contact.md)

## A prospective test of delayed lift

On 50 fresh hammer layouts, triggering pose prediction from measured motion and starting it on a fixed clock both gave 150/150 loaded strikes across three wrist delays. No layout favored either rule. A trigger changed many actions without improving completion. With stale poses alone, the primary motor improved from 23/50 without delay to 50/50 at each delay. Slowing the lift reduced the median error in the estimated striking face from 53.2 to 11.8 mm at the two longest delays. This is an exploratory explanation. [Delayed lift, RGB and food sensing](dex11_lift.md)

## Continued discovery on all 33 early programs

Across 33 five-minute programs on 11 DexJoCo tasks, the coding agents’ 15-minute versions passed 984/1,056 new paired starts. Numerical search on the same starting programs passed 535/1,056. The official gain was 42.5 percentage points (95% interval 31.8 to 54.1). In an exploratory split, 17 programs failed all three initial development checks. They accounted for 433 of 449 net extra successes from further coding. A good start could change the return on more discovery time. The comparison reused existing discovery sessions. Both branches had the same simulator command ceiling. Feedback, reasoning and actual commands differed. The test concerns one numerical procedure and one benchmark. [Results and independent verification](dex11_continuation.md)

## Shared sensor error across four tasks

On 64 fresh devices across four tasks, a single table touch per episode improved completion with the required hand roles by 18.8 percentage points over the strongest fixed controls and 30.1 points over the same motion without its measurement. Mouse accounted for 39 of 48 extra completions over fixed controls. All 64 calibrated mouse runs exceeded 5 mm of sampled overlap. With the depth screen the pooled advantage fell to 5.9 points. Fresh calibration achieved 64/64 role-qualified completions on each task. No task met the registered condition for testing whether persistent memory improves success. Avoiding repeat probes is a separate efficiency question. [Test and uncertainty](dex11_touch.md)

## RQ1. A randomized test of grasp instructions

In ten randomized pairs of Heuristic Learning searches, adding an explicit grasp instruction increased the required hand behavior from 0/10 to 8/10 programs. All 20 passed every official trial. In 94 of 100 force replays from explicitly instructed programs, the left hand exerted a net downward force during the task event. None met the stricter test for carrying the load without surface support. [Results, force replay and pilot](dex11_instruction.md)

[Heuristic Learning and prior work](dex11_hl.md) · [Observation timing](dex11_observations.md) · [Estimator transfer](dex11_world.md) · [Earlier microwave tests](dex11_microwave.md)

## January 2 research questions

**RQ1. Capability and reproducibility.** Across 33 independent searches on 11 simulated DexJoCo tasks, 31 programs achieved 100/100 official successes. Of 3,100 official passes in 3,300 trials, 2,864 met the task-event criteria. Adding hand-role requirements retained 2,264. A further 5 mm sampled overlap screen retained 1,146.

**RQ2. Generalization and adaptation.** A second observation after 0.5 seconds raised official success from 178/528 to 225/528. Tablet unlocking gained 48 successes. The other ten tasks together lost one. With unannounced pre-grasp pushes, the microwave controller met the physical criteria in 133/144 trials at both 50 and 10 Hz. Different trials failed. A single extra food reading at either of two fixed times yielded 74 or 54 passes.

**RQ3. Efficiency and economics.** The 33 searches used 2,136,495 development commands. The median selected program contained 3,565 source bytes. The median of the 33 nominal per-program median action times was 173.4 microseconds.

## Earlier results

## January 2 update at 04:33 UTC

Bracing reduced peak camera displacement by 2.98 mm with live control and 3.00 mm during playback of undisturbed commands. On the same 24 layouts, late recovery could still depend on current measurements. A revised watering grip passed all 100 native starts under a 500 Hz contact screen. The inherited grip met the composite criterion on 0/100 despite 99 official successes. One ego image yielded two official assembly passes in 12 development starts. Neither passed the physical insertion audit. Exact initialization plus a single later peg measurement gave 12 entries and no complete insertions.

[Camera stability](dex11_bracing.md) · [Timing](dex11_active.md) · [First-image assembly](dex11_ego.md) · [Watering](dex11_watering.md)

## What changed at twelve hours?

A correction estimated from a single tray grasp restored 128/128 supported insertions at nominal mass and 127/128 with randomized mass. Simple displacement correction yielded 81/128 and 76/128. No memory passed between trials. On two difficult rotated Hanoi layouts a change in finger clearance raised coordinated completion from 60/128 to 128/128. The revision also passed all 208 checks covering every unfinished arrangement at both tested rotations. [Correction and replay](dex11_calibration.md) · [Puzzle repair](dex11_hanoi.md) · [Scientific review](dex11_scientific_review.md)

On 22 development starts across 11 tasks, a switching estimator produced 20 official successes against 17 for holding the last observation. Both achieved seven passes under the strict hand contact screen. A fixed ego camera located the peg and tray within 5 mm on 10/12 images each. With the same calibration under official visual randomization the counts fell to 0/12 for both. [Sensor evidence](dex11_sensor_pilots.md) · [RGB localization](dex11_ego.md) · [Grasp calibration](dex11_calibration.md)

## What must a robot program know?

Moving an estimated object pose with the wrist raised watering from 39/100 to 100/100 official passes. The same frozen transformation reduced hammering from 48/100 to 0/100. On a different assembly motor, updating the peg alone restored 50/50 supported insertions. On 100 fresh hammer layouts, delaying propagation until lift restored every strike with each of two related motors. A fixed clock matched it. The measured lift times varied by just one command per motor. [Transfer evidence](dex11_observer.md) · [New study](dex11_world.md) · [Competing work](dex11_world_review.md) · [RGB checks](dex11_ego.md)

## Can the robot recover when the object moves?

After a 35 mm displacement of the food, the revised microwave program completed 80/80 trials with both hand roles and clear passage. The inherited controller completed 10/80. The paired gain was 87.5 percentage points (95% interval 81.25 to 93.75) across 40 layouts. One extra observation recovered all 80 official completions when the push came early. When the push followed that observation, the same program fell to 10/80. The controller that tracked the food through approach still scored 80/80, with 13 deep contacts and 13 failures of the original doorway check. [Timing, uncertainty and contact](dex11_microwave.md)

On new development scenes a common height error left Hanoi and photography at 24/24 official completions each. Only 8 and 12 trials respectively passed the physical screen. Mouse lost 15 official completions and watering lost six. A probe estimated the sensor error with a mean absolute error of 0.20 mm over 32 development trials. Whether the benefit outweighs the added task time remains open. [Height experiment and passive alternative](dex11_adaptation.md)

The equal-duration sensing and height studies have separate cohorts and retain their own stopping rules.

## Does the benchmark score the photograph that was saved?

Three independent camera controllers went from 0/100 to 100/100 official completions after an evaluator-informed change to their aiming reference. Only one of those three corrected programs passed the full physical audit. One corrected program held the shutter for an average of 789 ms before receiving credit. The logo touched the edge in 38/100 saved images but in only 15/100 live views at scoring. Inspecting the last frame alone misses 23 cases. [Evidence from geometry, force and rendered displays](dex11_photography.md)

The corrected camera program E59 passed the physical capture checks in all 100 nominal trials. Its right hand lifted the camera first. Its left hand supported 39.6% of the weight around shutter contact.

Independent assembly and tablet discoveries continue. A paired camera disturbance experiment tests whether the second hand actually limits displacement. Numerical search is continuing past early success across all 33 archived discoveries. The shared height error screen covers all 11 tasks. The next review is due at 04:01 UTC on January 2. [Search design](dex11_scaling.md) · [Calibration screen](dex11_adaptation.md) · [Variable-layout protocol](dex11_hanoi.md)

## What did another ten minutes of discovery buy?

On ten eligible tasks, continuing code discovery from minute 5 to 15 produced 285/320 native completions. A fixed-structure numerical search from the same programs produced 206/320. The paired gain was 24.7 percentage points (95% interval 21.6 to 27.8). The agent used about twice the simulator commands. Numerical search received success feedback and often stopped early. This difference measures the two procedures as run. It cannot isolate the value of structural edits.

Numerical tuning gained 41 official completions over the starting versions but gained no net completions with the required hand roles. The camera alone accounted for 30 additional official completions, all without the specified left-hand hold. [Task results, uncertainty and costs](dex11_scaling.md)

## What broke under controlled changes?

At ±6° board rotation, combining two existing engineering revisions raised audited Hanoi completion from 0/312 to 299/312. The combined controller passed all 96 seven-move trials. All 12 official failures came from a single four-move layout. [Figure and paired analysis](dex11_hanoi.md)

Changing only thumb–table contact compliance took one watering program from 32/32 to 0/32. A second controller stayed at 32/32. The first lost substantial tool height before it changed its commands. [Pressure, motion and task results](dex11_watering.md)

Smoothing only the decision to advance to the next digit restored 14 of 64 tablet entries under framewise noise. The 21.9-point gain fell short of the 25-point target. Smoothing only finger motion restored none. [Factorial intervention](dex11_tablet.md)

## Three independent discoveries per task

In 33 independent discoveries, all three programs on each of ten tasks reached 100/100 native success. The three photography programs scored 100, 0 and 0. The official mean was 93.94% across 3,300 unseen starts. Six tasks met the 95/100 threshold on all three runs when we also checked specified hand roles. This count stays at six when shared grips are accepted on Hanoi.

![All 33 independent selections and the physical audit](../figures/dex11_repetition.png)

The 33 frozen controlled programs now have 13,200 verified trials across native, randomized dynamics and two sensor conditions. The task matrix keeps the first selection as its reference. The chart shows all three. [Full study, uncertainty and figure data](dex11_replication.md)

Fixed pose errors cost 212 successes across the 33 controllers. Tablet entry accounted for 209 of those losses. Framewise noise cost 148 successes, including 136 on the tablet.

## First controlled pass

All 11 first discoveries scored 100/100 on native nominal starts. With native dynamics randomization ten scored 100/100 and tongs scored 99/100. The benchmark covers precise simulator state and a narrow family of resets. Four of the 11 tasks showed hand contact depths exceeding 5 mm. Two of five two-arm tasks were completed using fixture support and only one active hand.

![Official successes, two sensor conditions and peak nominal overlap by task](../figures/dex11_frontier.png)

[Figure data](../tables/dex11_frontier.csv) · [Task matrix](../tables/dex11_main_results.csv) · [Confidence intervals](../tables/dex11_evaluations.csv) · [Paired changes](../tables/dex11_paired_changes.csv)

## What does 100 out of 100 tell us?

We asked whether an independent coding agent could discover an executable controller for every task without demonstrations. We expected precise state to help alignment. We also expected the geometry of contact to make some successes sensitive to small errors. The table counts tasks meeting each **point-estimate** threshold. Each condition uses 100 starts per evaluated task. A task mean gives each task equal weight.

| Condition | Tasks evaluated of 11 | Total successes | Task mean | Any | ≥10% | ≥50% | ≥80% | ≥90% | ≥95% |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Nominal | 11 | 1100/1100 | 100.00% | 11 | 11 | 11 | 11 | 11 | 11 |
| Native dynamics | 11 | 1099/1100 | 99.91% | 11 | 11 | 11 | 11 | 11 | 11 |
| Fixed bias | 11 | 1012/1100 | 92.00% | 11 | 11 | 10 | 10 | 10 | 10 |
| Framewise noise | 11 | 1018/1100 | 92.55% | 11 | 11 | 10 | 10 | 10 | 10 |

For each controller, 100/100 has a 95% Wilson interval of 96.3% to 100% and 99/100 has an interval of 94.6% to 99.8%. The 100 matched starts per task are reused across conditions. Since every nominal start succeeded, percentile intervals for each paired change follow directly from the binomial bootstrap distribution of the perturbed score. An observed zero change in all pairs gives a point interval and cannot establish equivalence. No family-wide confirmatory claims are made for the secondary comparisons.

## Scope and mechanisms

* **Sensing.** Both error conditions perturb the reported non-table poses by 1 mm and 1 degree. [Tablet entry](dex11_tablet.md) fell to 12/100 with persistent error and 18/100 with fresh errors per step. Repeated key presses accounted for 77 of 82 failures in the latter condition.
* **Reset diversity.** All 100 initial configurations per task were distinct. Across these starts, tablet, Hanoi, photography, watering and tongs showed no change in initial object orientations. Only two to seven principal components per task explained 99% of the standardized variation in nonrobot state. We used Cartesian positions, rotation vectors relative to the first orientation and articulation readings. We excluded near-constant channels before standardization. This descriptive measure depends on representation. [Task summaries](../tables/dex11_geometry.csv) and [pose ranges](../tables/dex11_pose_spread.csv) show the measured support.
* **Physics.** [Shared random streams](dex11_generalization.md) can make visible geometry a proxy for some hidden parameters. A separate experiment breaks the coupling. A single tongs failure involved a drop before closure three.
* **Manipulation quality.** The engineered hammer preserved 100/100 successes while removing deep finger self-contact on 100 new paired starts. It took 53 extra commands per success. See the [paired hammer comparison](dex11_hammer.md) and [audit of all 11 tasks](dex11_failure_analysis.md). Neither native success nor these physical checks establish feasibility on real hardware.

The [wording audit](dex11_wording.md) documents missing hand roles in the abbreviated goals. A second independent tablet solution also scored 100/100 nominally with zero left-hand tablet contacts. The first-pass table excludes this replication.

Track A used one independent first attempt per task with up to one hour and 80,000 commands. Solvers received no demonstrations, prior task solutions or success flags. Native stopping time could provide an indirect cue. Isolation was procedural on a shared filesystem. We froze each selection before drawing its blind starts. The near-ceiling scores estimate execution reliability given these programs. New independent attempts measure rediscovery. The matrix counts attempts including ongoing replications and retains the first selection in its Track A column. Track B has different budgets and inherited components. There is no matched comparison with vision-only models.

The 44 verified first-pass batches used 2,311,494 commands and 22,389.0 CPU seconds. These measurements exclude discovery and separate audits. We used no GPU or additional paid API service. Inference usage and cost remain unknown.

Which physical checks should accompany official benchmark scores? Do additional independent attempts reproduce the same competence? Next we test the contribution of each arm, object feedback, stronger pose errors and independent physics streams. Persistent learning remains conditional on finding recoverable losses after strong fixed controls.

[Protocol](dex11_protocol.md) · [Task registry](dex11_task_registry.md) · [Early snapshot](dex11_capability_frontier.md) · [Costs](dex11_costs.md)

## Mechanism tests after the initial evaluations

Three of five two-arm command sequences lost all 20 successes when either arm was held still. The assembly and tablet motions kept all 20 successes with the left arm held still. Heavier tongs dropped after two pinches. Doubling density left 0/20 tongs successes and 20/20 bucket successes. Independent geometry and physics draws yielded 1,098 successes in 1,100 trials. Two paired starts worsened and one improved relative to native randomization.

[Arm replay and object measurements](dex11_feedback.md) · [Density stress](dex11_density.md) · [Paired physics](dex11_generalization.md) · [Angular error](dex11_tablet.md)

## When the score hides a change in manipulation

The engineering revision and its inherited parent each completed 100/100 paired assemblies. Only the revision carried the tray above the table during insertion, in all 100 cases. Mean final alignment error increased by 0.39 mm. Independent second discoveries for assembly and tablet each achieved 100/100 nominally, again without using the left hand on the tray or tablet. At 1 mm and 1° of fixed measurement error the second tablet program achieved 28/100.

A custom Hanoi program passed physical checks in 24/24 development trials, including eight seven-move towers. Independent tests on previously unseen layouts are pending. The official benchmark score is unchanged. We are testing the limits of fixed control under changed tool weight before investigating persistent memory.

[Assembly and supported insertion](dex11_assembly.md) · [Seven moves](dex11_hanoi.md) · [Independent tablet discovery](dex11_tablet.md) · [Tongs recovery](dex11_density.md)

## Strong fixed baselines narrow the case for memory

With twice the nominal tongs density, a fixed revision recovered 49 of 50 starts from 0 of 50 for the parent. The gain was 98 percentage points [94, 100]. The informed selector chose the very same program. A separate fixed tablet revision gained 87.5 points [82, 92.5] across two measurement-error conditions without losing nominal success.

In 20 paired assembly replays the revised left hand bore essentially the full weight of the tray before insertion. The parent left the tray on the table. Both succeeded every time. These physical checks test the role of a hand separately from whether the simulator accepted the action sequence. The nominal results for the first controlled attempts remain 100/100 on every task. In a separate native check, the engineering Hanoi variant reached the physical goal on 100/100 new starts. Its shared carry did not pass the stricter check for designated individual grasps. Performance on held-out puzzle layouts is a separate question. The engineering experiments used different budgets. The matrix gives their own nominal sample sizes and Wilson intervals. The earlier observation, error, latency and size columns refer to the first controlled program.

Do the two fixed revisions survive simultaneous physical change and pose error? A paired 576-trial test is registered. Independent discovery replications, a suspended-tablet engineering study and harder Hanoi layouts remain separate.

[Two load conditions that separated the controllers](dex11_density.md) · [A point of reference for pose errors](dex11_tablet.md) · [Assembly forces](dex11_assembly.md) · [When to pursue memory](dex11_adaptation.md)

## Timing, feedback and independent rediscovery

The first discovery on each of 11 tasks yielded a combined score of 43/176 on the five-minute submissions and 176/176 at minute 15. Each task had 16 paired, previously unseen starts. The two later cuts were also perfect, but by minute 60 every search had already stopped. Holding all nonrobot readings at their initial values reduced native completion from 220/220 to 75/220. Delaying them by five commands preserved 220/220 even though actions changed on 200 starts. Second solvers for Hanoi, hammer and bucket each scored 100/100 on nominal starts and 100/100 under official dynamics. The new Hanoi controller used only the right hand on the disks. All 100 hammer trials had a held strike but failed the 5 mm hand self-contact screen.

[Time checkpoints](dex11_scaling.md) · [Which observations mattered](dex11_feedback.md) · [Independent replication](dex11_discovery.md)

Independent discoveries, comparisons of assigned hand roles, feedback frequency, combined stress and harder layouts are under study. We are comparing fixed-structure tuning with continued code discovery on new prefixes. The first scientific review is due at 22:01 UTC. The matrix counts launched controlled short-instruction attempts. The role comparison has separate instructions and is excluded from this count. Main success rates still refer to first discoveries.

## Six hours and two complete discovery passes

A second independent discovery succeeded on all 100 nominal starts for 10 of 11 tasks. Photography fell from 100/100 to 0/100. The second program kept the logo in frame at shutter contact in all 100 trials. In 200 failed photographs the camera body was in the scoring volume but its forward viewing point missed the axial boundary by at least 19.3 mm during otherwise qualifying contact. On matched nominal starts, the inherited and revised controllers each unlocked the tablet 100/100 times. Only the revision supported it during entry. The stricter combined check rose from 0/100 to 99/100. Under randomized dynamics the revision unlocked it 95/100 times and passed the combined check 88/100 times.

At ±3° of board rotation the original and revised Hanoi controllers both finished on every start. At ±6° the original finished on none and the revision finished on all 20 starts in each direction. A single engineering revision completed all 160 new scenes on 20 withheld Hanoi layouts with audited legal, coordinated moves. Its parent passed the native score in 24 but passed the combined audit in none. At double tool density the revised tongs program passed 44/48 clean starts, 48/48 at 1 mm and 1° persistent pose error and 40/48 at 3 mm and 3°. The stand-based tablet revision passed 48, 48 and 45 of 48 rotated scenes, respectively.

The main matrix retains the original first-pass programs and reports engineering examples separately. Two controller discoveries per task are in the full replication table. Follow-up hand-role variants and development probes do not replace original discoveries. A third controlled pass and full-instruction sessions are underway. New checks address tool carrying under randomized dynamics, pose uncertainty, update frequency and puzzle layout.

[Critical review](dex11_scientific_review.md) · [Replication](dex11_discovery.md) · [Photography](dex11_photography.md) · [Tablet](dex11_tablet.md) · [Board rotation](dex11_hanoi.md) · [Combined conditions](dex11_generalization.md)

## When the same official score conceals a different manipulation

A revised mouse controller carried the device and then clicked it in 97/100 native starts, falling to 57/100 with randomized dynamics. The original sliding strategy kept 100/100 official successes in both conditions. Watering kept 100/100 official successes with both programs. The revision reduced mean peak hand overlap by 1.55 mm at a cost of 18.94 commands on nominal starts.

Both hands shared vertical load in all 126 disk transfers sampled across the 26 Hanoi layouts. Each hand supplied at least 40% of disk weight on average during every sampled crossing. Across all 250 submissions from the first eleven searches, we observed eight declines on paired starts. They clustered in three tasks. The median time to a first 8/8 result was 7 minutes 57 seconds.

The engineering entries for mouse and watering use fixed development selections. The mouse revision is included even though its official score is lower. Each program is compared with its own parent on fresh matched starts. The first-pass and second-pass controlled results stay separate. Independent third attempts and full-instruction searches continue. The next checks separate mouse mass from geometry, test puzzle layouts under rotation and examine faster loaded bucket lifts.

[Mouse airlift](dex11_mouse.md) · [Aimed watering](dex11_watering.md) · [Hanoi loads](dex11_hanoi.md) · [All first-pass submissions](dex11_scaling.md) · [Pose errors](dex11_generalization.md)

## What the controller measures and what the goal asks it to do

With the same two object readings per second, hammering scored 25/25 with the freshest timing band and 1/25 with the oldest. Assembly failed at every tested clock offset. In two tasks, the full instructions coincided with both hands engaging on 100/100 new starts, compared with 0/100 under short goals. All four programs scored 100/100 officially. A force check showed both left hands pressed down on average. There is only one discovery per condition so far.

The next tests ask whether bracing helps with task completion and whether wrist motion can compensate for stale object poses. We also registered ten randomized pairs of independent discovery sessions to isolate the effect of explicitly assigning grasp roles. Independent discovery continues on photography and microwave manipulation. A separate engineering study measures how quickly the hand can fold and place glasses while preserving clearance and limiting collision depth. The matrix counts the original controlled attempts separately from the full-instruction follow-up.

[Clock timing](dex11_timing.md) · [Hand instructions](dex11_wording.md) · [Discovery sessions](../tables/dex11_discovery_runs.csv) · [Follow-up cells](../tables/dex11_followup.csv)

## Robustness and the cost of requiring two hands

In 64 matched starts the mouse carry program scored 63 nominal clicks, 37 with a lighter body and only 3 with a heavier body. The sliding parent scored 64 at each mass. The revised watering program passed 40/40 starts under each of four measurement errors. With accurate sensing and a real −10° turn of the sprayer, it failed all 20 starts.

With the left arm held at its starting command, tablet entry stayed at 20/20. Assembly fell from 20/20 to 12/20 with live feedback and to 0/20 under right-hand replay. Can a single change to a command limit rescue failed insertions? A new 64-scene test holds the instructions and motor program fixed apart from that change. Further studies test pose assumptions, heavy loads and recovery after movement before pickup.

The [full set of independent controlled discoveries](dex11_discovery.md) now includes three attempts for every task. The earlier selections remain frozen.

[Robustness by condition](dex11_robustness.md) · [Why did eight insertions fail?](dex11_wording.md) · [Sensitivity to small errors](dex11_generalization.md) · [Current matrix](../tables/dex11_main_results.csv)

## New evidence on contact, sensing and motion

The revised bucket lift took 43% fewer commands. Both programs scored 100/100 under randomized dynamics, but the faster one crossed 10 mm of hand overlap in four cases. All 400 hammer and Hanoi runs passed with or without the tested correction. The stronger pulse added 0.79 mm of placement benefit in Hanoi but made the hammer correction 0.32 mm worse after subtracting its nominal effect.

With 1 mm and 1° errors changing every tick, a tablet controller advanced past the first digit before any sampled first-key touch on 94/100 starts. It completed none. The third independent short-goal photography controller scored 0/100 in both nominal and randomized physics. Across three nominal discoveries the individual results are 100, 0 and 0 out of 100. The latest failure involved a sustained shutter contact. A supervised repair of the second controller is in development.

The third water and glasses selections are frozen. The [microwave recovery study](dex11_microwave.md) has since finished. A strategy that waited for the load to settle failed all 12 noisy development probes, including all four without a push. The selected alternative completed the physical sequence in 10 of those 12. No independent test outcomes were used to choose it.

[Bucket measurements](dex11_bucket.md) · [Applied forces](dex11_disturbances.md) · [Tablet transitions](dex11_tablet.md) · [Discovery outcomes](../tables/dex11_main_results.csv)

## When a successful pull is physically questionable

The third independent watering controller scored 100/100 but placed the center of its simulated thumb tip below the tabletop on all 100 layouts. We retain its score and flag the motion as physically questionable. Two watering programs each scored 192/288. One failed every time the sprayer was turned −10°. The other failed every time the sensor added +10°. A single average concealed both failure boundaries.

A software reach limit explained ten failed insertions when we withheld the left arm. Widening it restored all ten. The tray barely moved and the one-arm variant still violated the assigned hand roles. Both new microwave programs scored 100/100 under each of nominal and randomized physics. Both passed the full sequence and two-hand checks on all 100 nominal trials. One crossed the 5 mm overlap monitor on 10 starts, the other on none.

The third short-goal camera program and the role-specific program each scored 0/100 in both nominal and randomized physics. Both consistently missed the same axial requirement. The role-specific program still grasped with the left hand, carried the camera and actuated the shutter with the right in every nominal trial.

All 33 independent short-instruction attempts have started across the eleven tasks. Counts include active attempts. The first two sessions of the randomized instruction study are underway. A supervised camera repair is frozen for paired evaluation. Additional work examines contact stiffness, angle ambiguity and separating object mass from placement. Should a task count as credible when an aimed pull succeeds with a thumb below the tabletop? Can a description specify the camera goal precisely without giving away a solution? Which repeated shifts still require memory after fixed motors improve?

[Contact geometry and sensor errors](dex11_watering.md) · [Reach intervention](dex11_assembly.md) · [Camera roles](dex11_photography.md) · [Screen for recoverable loss](dex11_mouse.md) · [Verified comparisons](../tables/dex11_followup.csv)

## Can wrist readings replace some object measurements?

With object readings at 2 Hz, tracking the peg with the moving wrist recovered 50/50 physical insertions from 0/50 with stale poses. Updating position alone produced two official successes and one physically verified insertion.

![Peg estimate and insertions](../figures/dex11_peg_motion.png)

All 360 bucket trials delivered the carton. Averaging readings cut the peak overlap by about 0.34 mm under changing noise. That difference moved many deliveries across a 5 mm screen and none across a 6 mm screen.

The faster glasses controller used 42.6% fewer commands per qualifying nominal delivery [41.4%, 43.2%]. Under official dynamics changes it lost nine qualifying deliveries per hundred. All trials still passed official scoring.

All 33 primary independent programs are frozen, three per task. Blind scoring and the cross-program physical review are still in progress. Separate experiments cover randomized task wording, transfer of the motion estimate, and robustness to a tray position error. How should we value a faster delivery that crosses a contact threshold between recorded commands? Should a successful one-handed insertion count toward bimanual competence? Does estimating a sensor offset during the grasp leave any advantage for persistent memory?

[Matched observation interventions](dex11_feedback.md) · [Timed folding study](dex11_glasses.md) · [Sensor averaging](dex11_bucket.md) · [Development gates for calibration](dex11_adaptation.md) · [Additional verified scores](../tables/dex11_followup.csv)
