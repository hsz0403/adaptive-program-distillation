# Can a bimanual controller recover after the food moves?

After a 35 mm displacement of the food, the revised microwave program completed 80/80 trials with both hand roles and clear passage. The inherited controller completed 10/80. The paired gain was 87.5 percentage points (95% interval 81.25 to 93.75) across 40 layouts.

One extra observation recovered all 80 official completions when the push came early. When the push followed that observation, the same program fell to 10/80. The controller that tracked the food through approach still scored 80/80, with 13 deep contacts and 13 failures of the original doorway check.

![Microwave completion, motion and contact under timed forces](../figures/dex11_microwave.png)

## What the experiment tests

The first independent microwave controller E05 succeeded without updated object poses in a previous observation intervention. This could reflect a predictable scene. In this engineering study we predicted that updating the food position during approach would rescue at least 30 percentage points of completion after a displacement, with a positive paired lower confidence limit and at most five points of observed loss under nominal conditions. We also tested whether one update suffices. The controllers receive exact robot and scene state in the main test. They have no privileged access to the disturbance schedule, contacts, score or task state. All state is cleared between trials.

We locked E57, a revision that uses food pose through command 102, and E58, the original on the same new layouts. Two sparse versions received the initial food pose and one later reading at command 84 or 96. Control runs at 50 Hz with the native 1,100-command limit. We selected the revision on development trajectories using physical passage and grasp checks, including noisy inputs. One rejected strategy kept waiting under noise and failed all 12 noisy probes, including four without a push.

## Standard test with no disturbance

The two main programs each passed 100/100 official, sequence and passage checks in each of four conditions. These were the native reset distribution, official dynamics randomization, persistent 1 mm and 1° pose errors, and framewise errors at the same magnitude. A 95% Wilson interval for each rate runs from 96.3 to 100%. Per program we observed nine contacts deeper than 5 mm under randomized dynamics and one with persistent error, counted by episode. There were none with exact nominal readings or framewise noise. The 100 paired starts recur across conditions. The revised program had exposure to the noise model during development. Its result concerns unseen scenes and error draws.

## Custom intervention with 40 new matched starts

Each program received an intact control, both signs of a smaller pulse, and both signs of a stronger pulse at three timings. During three commands we applied a horizontal force at the food equal to 1.5 or 2 times its weight. We never teleported it. No sampled hand contact with the food occurred at onset or during the pulse. We compared to intact motion on the same layout and checked identical pre-pulse states and commands. Eight additional unforced native replays reproduced all poses, actions and flags exactly.

The stronger pulse produced a median movement of 16.4 mm by its end, followed by sliding to about 35.5 mm. At command 30 the primary outcome required official success, the original passage test, opening with the left hand, transport with the right before crossing, internal support before closure, release and a new button press. We averaged the two signs within each layout and resampled 40 complete paired layouts 10,000 times. Only the early strong pulse against the parent is primary. The other intervals are pointwise and descriptive. One layout contributes multiple outcomes, and only one motor lineage was revised.

| Food observation schedule | Push at 30 | Push at 68 | Push at 87 |
|---|---:|---:|---:|
| Initial only | 10 / 10 / 40 | 10 / 10 / 40 | 10 / 10 / 40 |
| Initial and 84 | 80 / 68 / 3 | 80 / 68 / 5 | 10 / 10 / 40 |
| Initial and 96 | 51 / 36 / 42 | 51 / 36 / 42 | 51 / 36 / 41 |
| Through 102 | 80 / 80 / 0 | 80 / 78 / 0 | 80 / 67 / 13 |

Cells give official completions, completions also passing the original physical checks, then trials with task contact deeper than 5 mm. Each count is out of 80. These sets can overlap. The separate finite doorway check agreed with the official count throughout. All four programs passed both physical checks on all 40 intact scenes.

**The parent did not react.** Its commands stayed identical to its intact commands for their common duration. Both versions opened the oven in all 80 early trials. The parent obtained interior support before closure just ten times, all following leftward pushes. All 40 leftward pushes produced deep hand contact with the food. E57 changed its commands one step after the force began, rescued 70 failures without a regression and had no deep contacts. With 740 commands per success it used 315 fewer commands per attempt on average than the parent, whose unsuccessful trials lasted 1,100 commands. Under the smaller early force the parent succeeded on all 40 leftward and none of the rightward pushes. E57 succeeded on all 80. This asymmetry persisted across layouts.

**The timing of a second reading matters.** A single new reading at 84 rescued every early and intermediate official failure, even though the command response to an early push came 54 steps later. The other sparse program waited until 96. It succeeded on all 40 rightward but only 11 of 40 leftward trials at each timing. Its largest single wrist correction typically exceeded 35 mm, and at least 41/80 trials at each timing had a deep contact. These are changes in commanded position, distinct from measured physical motion. The chart uses differences between consecutive commands in steps 55 through 124. A separate time-matched experiment tests whether waiting and smoother steering reduce these failures.

## What the physical audit missed

The original audit looked at the first inward crossing of the plane containing the opening. A movement on the table beside the oven could flag a crossing before the grasp. We retained that registered endpoint. Before evaluation we specified another check using the first inward crossing whose projected food box overlaps the finite opening in both lateral and vertical extent. We kept the remaining passage, carry, support, closure and release checks.

Among 1,440 custom trials, 88 passed only the second version of the physical test. For example, one late rightward trial crossed the infinite plane at step 133 with an apparent margin of −433 mm. The minimum recorded separation from the door was 78 mm. The food reached the actual opening at step 372 with 6.5 mm clearance. For the early pulse, the revised program beat the second reading at 84 by 15 points on the original check (95% interval 7.5 to 22.5) and by zero on the finite check. This discrepancy changes the interpretation of sparse feedback. It leaves the primary comparison with the parent unchanged.

The late pulse illustrates a remaining safety question. The live controller received full official and finite-passage credit with 13 deep contacts. The depth screen samples at command frequency, so short impacts may be missed. Only **one trial** had both a deep contact and a crossing discrepancy. In the seven leftward cases the deepest contact was between the thumb and food during approach. In the six rightward cases it was between food and oven tray during placement. The same total masked two different mechanisms. All checks are specific to this simulated task. We have no evidence here of cross-episode learning.

## Resources and open questions

The parent discovery used 9 distinct files in 12 submissions, 60 development episodes, 38,830 commands and 364.9 worker CPU seconds. The revision added 16 development batches with seven distinct programs, 139 episodes, 106,052 commands and 1,345.1 measured CPU seconds. The 800 standard evaluations used 592,000 commands and 7,544.7 CPU seconds. The 1,440 custom evaluations and eight replays used 1,218,760 commands and 14,095.6 CPU seconds. Physical verification added 89.5 CPU seconds. Two interrupted replay workers remain in scheduler accounts. No further model calls occurred during deployment. Offline reasoning cost and tokens are unknown.

E57 occupied 4,420 source bytes and took a median 164.0 microseconds per action, with p95 of 185.1 microseconds. E58 occupied 4,403 bytes and took 170.7 and 190.6 microseconds respectively. These point estimates come from nominal runs on shared hardware. They do not establish a latency advantage.

How much does response time matter if the robot can deliberately pause before closing its fingers? Should the next physical audit treat a deep transient contact as a separate safety failure even when the food is placed correctly? We will compare matched approach durations at unannounced push times and retain the original official score separately.

[Standard evaluations](../tables/dex11_microwave_native.csv) · [All pulse conditions and Wilson limits](../tables/dex11_microwave_pulse.csv) · [Paired contrasts](../tables/dex11_microwave_effects.csv)

### Development follow-up and registered timing test

We tested the late steering explanation on three new development scenes, each with intact and four pushed starts. Giving the hand 48 extra actions (0.96 s) and redirecting it gradually after the second observation produced **15/15** physical passes at both step 96 and step 108 with no task contact deeper than 5 mm. Smoothing without the pause gave 7/15 passes at that threshold. The original step 96 controller gave 11/15. Those timings all followed the latest push. We used physical observations only in this development stage.

On another six development trials with an identical pause, the controller reading at 108 passed just two, including the intact start. Even tracking throughout the slower approach lost a leftward push at step 128. We therefore froze five schedules with the **same pause**. We included initial only, one further reading at 108 or 132, a refresh every five commands, and tracking as before. None sees the intervention schedule. The timing alternatives consumed 129 development episodes, 101,608 commands and 1,224.6 measured worker CPU seconds, plus 2.7 seconds for verification. [All development variants](../tables/dex11_microwave_timing_dev.csv)

The registered follow-up uses 72 new layouts, 24 each with pulse time drawn uniformly in steps 45 to 95, 96 to 115 or 116 to 135. Compare intact and both directions for every schedule. The primary contrasts require a 15-point gain for tracking over each two-reading alternative on official completion with the finite passage and role checks and no sampled task overlap above 5 mm. We require both lower limits above zero using two-sided 97.5% intervals for the two contrasts, averaging signs per layout and resampling layouts within timing stratum. The 1,080 runs represent a designed mixture of pulse times. We will report all scores separately and check precontact timing. This comparison cannot identify the minimum sufficient sensing frequency.
