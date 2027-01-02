# How reliably did independent controllers complete the tasks?

## January 2 review of discovery reliability

**All three HL searches produced a program reaching 90/100 official passes on ten of eleven tasks. The corresponding counts were eight tasks for task events, six for assigned roles and one for the additional 5 mm screen.** These figures use a 90/100 threshold to connect with the economic analysis. The original 95/100 summaries below happen to give the same task counts on these four endpoints.

| Criterion | Trial passes of 3,300 | Programs at 90/100 of 33 | Tasks with at least one of three | Tasks with all three |
|---|---:|---:|---:|---:|
| Native flag | 3,100 | 31 | 11 | 10 |
| Also task event | 2,864 | 28 | 11 | 8 |
| Also hand roles | 2,264 | 22 | 9 | 6 |
| Also 5 mm screen | 1,146 | 10 | 6 | 1 |

The event check excludes 200 Hanoi trials under the prescribed disk carriage and 36 glasses trials under the sampled release check. Some task events already concern coordination. The extra role requirements exclude 300 tablet and 300 assembly trials. Tongs is the only task for which all three programs reach 90/100 through the 5 mm check. Some original short instructions omitted the later hand-role tests and early clarifications varied. A missed diagnostic does not establish a failure to follow the instructions. Permitting the separately documented shared grip restores 100 Hanoi role passes without changing how many tasks pass on all three discoveries. [Alternative interpretations](../tables/dex11_role_readings.csv)

### What can 100 trials resolve?

This retrospective sensitivity analysis asks about each frozen policy on new nominal starts. It makes no inference about the probability that a future agent will discover a successful program. Use a binomial model for independent layouts within a program and a one-sided exact lower limit on its pass probability. The family contains 33 programs and four nested rules, for 132 limits. Dividing .05 by 132 controls the chance of any overstatement in this family under the model. This conservative adjustment permits dependence between rules and programs. It does not cover other experiments or all possible choices of endpoint.

For 100 successes in 100 trials, the lower limit is (.05/132) raised to the power 1/100, or 92.42%. The unadjusted limit is 97.05%. At a 90% target the simultaneous lower bounds give exactly the coverage counts in the table. At a 95% target no program can qualify under this adjustment with 100 trials. This is a precision limit and offers no evidence of a physical failure. A future fixed sample with the same 132 comparisons would need at least 154 independent successes without a miss for the lower limit to reach 95%. The original panel stays closed.

[All 132 limits](../tables/dex11_reliability_bounds.csv) · [Targets and coverage](../tables/dex11_reliability_check.csv) · [Original counts](../tables/dex11_physical_runs.csv)

### What was independently checked?

A reviewer matched program identities, costs and task counts across the published aggregates. We then recomputed nested counts, coverage and exact limits. External readers can check aggregate statistics. Controllers and raw trajectories remain private, limiting independent executable reproduction. This reanalysis uses the original 33 searches and 3,300 nominal evaluation trials. It adds no simulation or paid API use. Review inference and local analysis costs are unknown.

The [measurement intervention](dex11_channel.md) is a different study with only the first discovery per task. Of 1,550 withdrawals, 1,150 changed a command and 600 of those preserved success. The position and orientation conditions alone account for 1,100 withdrawals, 950 changes and 400 preserved successes. The other conditions covered articulation and fixture measurements. A further 550 trials had full input.

## Original nominal and randomized studies

In 33 independent discoveries, all three programs on each of ten tasks reached 100/100 native success. The three photography programs scored 100, 0 and 0. The official mean was 93.94% across 3,300 unseen starts.

![Native, randomized, event, hand-role and contact checks for every independent discovery](../figures/dex11_repetition.png)

[Official results and figure data](../tables/dex11_native_runs.csv) · [Physical checks and figure data](../tables/dex11_physical_runs.csv) · [Program costs](../tables/dex11_controlled_cost.csv)

## Question and design

Does one successful discovery imply that the same opportunity usually produces a competent program? We expected a stronger answer on the short native objectives than on checks of how the hands moved. The first 11 discoveries all scored 100/100. We now report every independent primary selection, including unsuccessful ones. The task list and scoring were fixed in advance. This joint analysis is descriptive. Earlier outcomes were known when we designed the aggregate checks.

We used three separate Codex discovery contexts per task, each with up to one hour and 80,000 development commands, short task instructions, nominal geometry, privileged robot and object state and access to development trajectories. Agents received no previous programs, demonstrations or official scoring feedback. Native episode length was observable. Context separation was procedural on a shared filesystem. The three groups include chronological differences in scheduler load. We do not assume they sample independent model families.

Each agent selected its own program on development data. We froze the source and dependencies before drawing 100 new starts. A separate evaluator checked the native success field, including on a second execution with the official randomized dynamics and the same starting geometry. Programs received no dynamics values or evaluator state. The audit checked the archived hashes, packet equality to the permitted state, finite actions, bounds and quaternion norms. There were no execution failures in 6,600 evaluations. [Observation and evaluation protocol](dex11_protocol.md)

## What replicated?

| Endpoint | Count | Equal-task mean and descriptive 95% interval | Programs ≥95/100 | Tasks with ≥95/100 on every run |
|---|---:|---:|---:|---:|
| Native | 3,100/3,300 | 93.94% [90.91, 100.00] | 31 | 10/11 |
| Official randomized dynamics | 3,093/3,300 | 93.73% [90.52, 99.73] | 31 | 10/11 |
| Native plus task event | 2,864/3,300 | 86.79% [80.52, 93.94] | 28 | 8/11 |
| Also require assigned roles | 2,264/3,300 | 68.61% [62.33, 75.76] | 22 | 6/11 |
| Roles and hand overlap ≤3 mm | 591/3,300 | 17.91% [8.76, 29.33] | 4 | 0/11 |
| Roles and hand overlap ≤5 mm | 1,146/3,300 | 34.73% [24.79, 45.24] | 10 | 1/11 |
| Roles and hand overlap ≤10 mm | 1,957/3,300 | 59.30% [48.27, 69.61] | 19 | 3/11 |

All eleven tasks had a program with 100 native successes. At every threshold from one success to 95/100, ten tasks met it on all three runs. Photography alone accounts for the difference between the first pass and the mean over all three. One success among three discoveries on photography has a 95% Wilson interval of 6.1–79.2% if the sessions are exchangeable. Testing each program on more scenes would not resolve that uncertainty.

Official dynamics changed seven paired outcomes from success to failure and none in the opposite direction. Three losses came from watering, three from tongs and one from assembly. The mean change was −0.21 percentage points [−0.48, −0.03]. Every program that passed 95/100 nominally still passed it. The native generator can [couple visible geometry and dynamics](dex11_generalization.md). This comparison does not establish tolerance to independent physical changes.

[Task means](../tables/dex11_native_tasks.csv) · [Paired estimates](../tables/dex11_native_panel.csv) · [Native coverage by threshold](../tables/dex11_native_coverage.csv) · [Physical task means](../tables/dex11_physical_tasks.csv) · [Physical means](../tables/dex11_physical_panel.csv) · [Physical coverage](../tables/dex11_physical_coverage.csv)

## What do the additional checks require?

Each diagnostic requires official success first. We checked aimed sprayer activation, folded placement and release, supported button press, repeated jaw contact and lift, bucket lift with contents, and a downward loaded hammer strike with a held tool. For microwave and photography we checked event order, object geometry and hand use. For tablet and assembly we first checked clean digit entry and physical peg seating. The role test adds continuous left-hand tablet hold or simultaneous tray and peg holds at insertion. For Hanoi the initial test checked the ordered tower and assigned-hand carriage. Some event tests already require both hands. [Physical definitions and limitations](dex11_failure_analysis.md)

All 600 tablet and assembly trials met the event check. None met the extra hold requirement. The short instructions omitted some role details, so these observations alone cannot show that agents ignored an instruction. A separate randomized instruction experiment is testing that explanation. It uses new solvers and does not feed outcomes back to them.

The overlap diagnostic measures the largest sampled penetration involving a hand, including self-contact, at the 50 Hz command rate. Of 3,300 trials, 1,148 exceeded 5 mm. In 231 there was hand-to-hand or within-hand overlap above 5 mm, and in 1,045 a hand overlapped other geometry by more than 5 mm. The categories overlap. Physics substeps can contain larger values. Tongs alone met the 95/100 role and 5 mm criterion on all three runs. Threshold sensitivity is large. A single distance is not a safety boundary, a direct measurement of damage or evidence that a program relied on the penetration.

### A check that misses a real strategy

We retained the original assigned-hand Hanoi test. It misses the first program's shared grip. All three programs completed the ordered geometry in 100/100 cases each. The first held each disk between two hands. The second used the right hand without any left contact on the small disk. The third had evidence of the specified individual carries. In the geometry-only analysis we caught a leftover veto for missing hand contact. We removed that veto only from this additional reading and kept all physical contradictions.

The previously used shared-grip test requires continuous contact from both hands above the posts, opposing contact directions on at least 95% of those samples, and more than 100 mm planar transport for each moved disk. Admitting that method alongside the assigned-hand test raised the suite's role count from 2,264 to 2,364, and the 5 mm count from 1,146 to 1,246. The number of tasks passing 95/100 on all three discoveries remained six and one respectively. Accepting just the seated and correctly ordered tower raised the task-event count to 3,064. The three readings answer different questions. [Hanoi readings](../tables/dex11_hanoi_readings.csv) · [Suite sensitivity](../tables/dex11_role_readings.csv)

## Uncertainty, resources and open decisions

We treated the eleven tasks as fixed. For each of 10,000 draws we resampled the three solver sessions within each task, then whole starts within the sampled sessions, keeping matched outcomes together. The tables also give per-program Wilson intervals. With only three discoveries, resampling can give a point interval when all observed outcomes agree. A program scoring 100/100 has a scene-level Wilson interval of 96.3–100%, and 0/100 gives 0–3.7%. No adjustment for simultaneous inference was applied. We use these intervals descriptively and make no family of significance claims.

The 33 sessions logged 792 submissions, 467 distinct sources counted within sessions, 4,289 development episodes, two development episode errors and 2,136,495 commands. Median elapsed time to selection was 33.55 minutes, ranging from 17.58 to 48.59. This includes queueing. It does not measure model reasoning time. Median program size was 3,565 bytes. The median across program-specific action medians was 173 microseconds and the corresponding median of p95 timings was 325 microseconds. The 33 controlled searches used 23,386.8 worker CPU seconds. Their paired native and randomized tests used 3,568,329 commands and 38,034.3 CPU seconds. Rechecking the panel, including the alternative Hanoi readings, took 116.5 CPU seconds. No extra paid API calls or GPUs were used. Model inference tokens and costs are unknown.

The central review question is which physical events must accompany native success to support a claim of dexterity. Should a hand role specified only in a fuller task description be evaluated separately? Should mechanical fidelity be judged by measured force and sensitivity to contact settings? Ongoing work compares randomized wording, contact interventions and fresh engineering revisions. This panel alone cannot establish physical deployment, persistent adaptation or a scaling law.

## Does a small observation error hurt every task?

Fixed pose errors cost 212 successes across the 33 controllers. Tablet entry accounted for 209 of those losses. Framewise noise cost 148 successes, including 136 on the tablet.

We repeated the measurement comparison on all 33 selections. Each object origin moved by 1 mm in the reading and its orientation rotated by 1° around a world axis. Errors were fixed within a trial or resampled independently at each reading. Different objects had different errors. We paired geometry across conditions. The first error vectors need not be equal. The sensor audit reconstructed 8,528,073 reported object poses from the clean and received states. It checked displacement norms, relative rotations, time variation, unchanged proprioception, table and scalar joints. This deliberately simple noise model can break rigid constraints between measured parts. There is no vision front end.

| Measurement condition | Native successes | Mean and 95% interval | Controllers ≥95/100 | Tasks passing on all three |
|---|---:|---:|---:|---:|
| Clean | 3,100/3,300 | 93.94% [90.91, 100] | 31 | 10/11 |
| Persistent error | 2,888/3,300 | 87.52% [83.30, 93.24] | 28 | 9/11 |
| Framewise error | 2,952/3,300 | 89.45% [83.94, 95.73] | 28 | 8/11 |

Relative to the fixed-error condition, 97 paired starts improved under framewise error and 33 worsened. The suite mean rose 1.94 points [0.12, 4.03]. Omitting tablet for a concentration check changed the contrast to −0.30 points [−0.90, 0.13]. The three tablet programs scored 12, 28 and 51 under fixed error versus 18, 46 and 100 with framewise error. These counts do not demonstrate why a particular program tolerated temporal noise. Any causal explanation must isolate filtering, contact timing and pose sensitivity.

The two sensor conditions added 3,759,336 commands and 39,360.0 simulation CPU seconds for 6,600 trials. The independent packet and statistical checks consumed 85.4 CPU seconds.

[Sensor results by discovery](../tables/dex11_sensor_runs.csv) · [Tasks](../tables/dex11_sensor_tasks.csv) · [Suite and sensitivity](../tables/dex11_sensor_panel.csv)
