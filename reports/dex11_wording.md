# Does stating the hand roles change the manipulation?

## Randomized follow-up complete

In ten randomized pairs of Heuristic Learning searches, adding an explicit grasp instruction increased the required hand behavior from 0/10 to 8/10 programs. All 20 passed every official trial. In 94 of 100 force replays from explicitly instructed programs, the left hand exerted a net downward force during the task event. None met the stricter test for carrying the load without surface support. [Results, force replay and pilot](dex11_instruction.md)

All four new paired-instruction programs scored 100/100 nominally. Both full-instruction programs met their hand-role check on 100/100 starts. Neither short-goal program ever moved its left hand command. The contact result leaves a mechanical ambiguity. Either hand could steady an object while a fixture bears its weight.

## Exploratory comparison

We paired one independently synthesized controller per goal description for each task. Both conditions provided the same privileged geometric interface, with no demonstration, inherited policy or official reward. Solvers received either a short goal or the installed task description, which asks them to hold the tablet or to grasp the tray and peg with the specified hands. The change also affects other details. Each session had up to 3,600 elapsed seconds and 80,000 development commands. The order was randomized within each pair. After each selection and freeze, we drew 100 new native starts, with separate banks between programs.

| Task and goal | Program | Official | Official and roles | Official with randomized dynamics | Development commands |
|---|---|---:|---:|---:|---:|
| Tablet, short | E35 | 100 | 0 | 100 | 25,217 |
| Tablet, full | E36 | 100 | 100 | 100 | 78,182 |
| Assembly, short | E38 | 100 | 0 | 99 | 79,735 |
| Assembly, full | E37 | 100 | 100 | 100 | 79,737 |

Counts are out of 100. Wilson 95% limits are 96.3–100% for a perfect score, 94.6–99.8% for 99, and 0–3.7% for zero. Each contrast clears our descriptive 20-point screen without a nominal loss. We have **one discovery per cell**. Within-program limits cannot establish a reliable instruction effect. On tablet the full description coincided with more than three times as many development commands.

The tablet check requires a clean entry sequence with continuous measured left grasp. Left handedness is our diagnostic choice. The assembly check requires physical peg insertion by the right hand with both grasps at entry. In every full-description case, the stand still touched the tablet or the tray still touched the table. On assembly the full-description program transported the tray before entry but retained the peg at seating in all 100 cases. The short-goal program released the peg every time. All four programs remained below 5 mm of sampled overlap. Release and unsupported grasp are additional diagnostics.

## What did the second hand do?

We replayed the first 20 nominal starts of each full-description program, retaining every physics sample at 500 Hz. We checked static load direction before contact. We integrated over key entry for the tablet and the final 25 control ticks through insertion for the tray. The left hand remained in contact throughout both windows. With upward positive, mean vertical forces in units of object weight were as follows.

| Object | Left hand | Fixture | Cases supported clear of fixture |
|---|---:|---:|---:|
| Tablet | −0.032 | 1.037 | 0/20 |
| Tray | −4.352 | 5.352 | 0/20 |

In both cases the left hand pressed down on average. The assembly program applied a surprisingly large compressive load. A supported contact can still prevent sliding. None met the stricter screen of majority left support with sustained contact and no fixture support, with a Wilson upper limit of 16.1% for each program. We registered a comparison that withholds the left arm during both action replay and live feedback. Can the right hand complete the original task without that bracing? Does the answer depend on online corrections?

## Registered follow-up with a single added sentence

In a new randomized study, two fresh sessions per block receive the same short goal, with one additional sentence specifying grasp roles in a randomly assigned session. Each task has five blocks, for 20 sessions in total. Every session has the same resource ceilings as above. Sessions have disjoint development banks. We freeze before drawing 100 nominal scenes per submitted program. An exhausted discovery without a solution counts as zero for capability. An infrastructure failure is missing. All assigned sessions remain in the record.

The primary estimate is the average within-block change in official completion with the role check, weighting tasks equally. We seek a gain of at least 30 points with at most a five-point observed loss on official completion. This loss guard is descriptive. The primary test uses all 1,024 block sign assignments, two-sided. We will report 10,000 bootstrap resamples of blocks within tasks, intervals that also resample scenes, and all individual controller outcomes. No significance claim will be made for an incomplete or inequivalent design. Earlier pairs are excluded. A remaining question is how often explicit role instructions buy meaningful control rather than mechanically redundant contact.

These four discovery sessions used 262,871 commands and 3,921.3 CPU seconds. Their nominal and randomized tests used 323,546 commands and 4,641.2 CPU seconds. The 40 force replays used 16,019 additional commands and 154.9 CPU seconds. Model inference usage is unknown. No GPU or additional paid API was used.

[Controller outcomes and uncertainty](../tables/dex11_role_wording.csv) · [Forces and contact coverage](../tables/dex11_role_pressure.csv)

## Was the left arm necessary?

With the left arm held at its starting command, tablet entry stayed at 20/20. Assembly fell from 20/20 to 12/20 with live feedback and to 0/20 under right-hand replay. These are within-program interventions on the full-instruction controllers E36 and E37. They use the first 20 nominal starts from each program. Each intact replay and intact live execution reproduced the original outcome, motion and contacts. We kept the simulated arms free to move and replaced one arm's commands with its normalized starting posture. In the live condition the program kept receiving the actual measured state. Replay uses the original right-hand actions and holds the last action if execution continues longer.

| Task | Intact live | Neutral left and live right | Neutral left and replayed right | Neutral right |
|---|---:|---:|---:|---:|
| Tablet | 20 | 20 | 20 | 0 |
| Assembly | 20 | 12 | 0 | 0 |

Counts are out of 20. With the left arm neutral, all trials necessarily failed our additional role check. Official completion with live right feedback fell by **40 percentage points [20, 60]** for assembly. That feedback rescued 12 of the 20 replay failures, a gain of **60 points [40, 80]**. Tablet completion was unchanged in both comparisons, even though right-hand commands changed on all 20 live runs. The stand remained available. The evidence is specific to these starts and these placements.

The arm intervention also moved the target relative to the original right-hand path. In the full program mean peak tray displacement was 190.4 mm. Without left commands it was 0.07 mm. Right-hand replay could miss simply because it was reaching for a tray that was elsewhere. A change in bracing force alone cannot explain this test.

### A competing explanation for all eight failures

The eight failed live runs never brought peg and tray into contact. The peg tip ended more than 150 mm above the floor of the socket. On all eight runs the right hand commanded exactly its internal lateral limit for the last 50 actions. None of the 12 successes did so. The simulator allowed additional motion. This pattern emerged from inspecting the failures and does not establish causality.

We froze a variant with only this command range widened. A fresh comparison on 64 scenes crosses the original and widened range with intact and withheld left commands. The primary contrast asks whether the change rescues at least 15 points of physically verified official completion with the left arm withheld and a positive paired lower limit. The change may also harm intact performance. A successful rescue would weaken the case for mechanical necessity and leave the role requirement intact.

All intervals on changes use 10,000 paired whole-start resamples. Wilson 95% intervals are 83.9–100% for 20/20, 38.7–78.1% for 12/20 and 0–16.1% for 0/20. The physical assays and post hoc diagnosis are descriptive. The 200 interventions and replay checks used 147,166 commands and 1,833.0 CPU seconds. Verifying the results and stall mechanism used 6.9 more CPU seconds. No GPU or incremental API payment was used. Model costs are unknown.

[Five conditions by task](../tables/dex11_arm_intervention.csv) · [Paired effects](../tables/dex11_arm_pairs.csv)

## Camera and microwave

The third short-goal camera program and the role-specific program each scored 0/100 in both nominal and randomized physics. Both consistently missed the same axial requirement. The role-specific program still grasped with the left hand, carried the camera and actuated the shutter with the right in every nominal trial.

Both new microwave programs scored 100/100 under each of nominal and randomized physics. Both passed the full sequence and two-hand checks on all 100 nominal trials. One crossed the 5 mm overlap monitor on 10 starts, the other on none. These are separate independent programs. One pair per task cannot identify an effect of wording. [Nominal checks](../tables/dex11_two_hand_rechecks.csv) · [Camera geometry](dex11_photography.md)

## Prospective comparison of camera goals

Registered on January 2 at 01:30 UTC, before any assignments in this comparison. Two of three short-goal discoveries failed every nominal photograph. The installed description leaves room for different interpretations of what aiming means. We will test whether stating a single geometric relationship helps independent agents discover complete controllers. This clarification draws on our inspection of the evaluator. The study is separate from the primary 33 and from post-discovery engineering.

Both groups receive the full installed description, identical geometry and the same permitted poses. One receives an additional relationship between the camera viewing marker and a marked target region. No numerical tolerance, algorithm, earlier solution, demonstration or success signal is supplied. We randomized the order of the two descriptions within eight pairs, with a fresh context, independent development bank, 3,600 seconds and 80,000 commands per session. We will test each frozen selection on 100 fresh native scenes. A deadline without a submission counts as zero capability. A service or hardware interruption leaves an assignment missing and precludes the planned confirmatory claim.

The primary outcome is the mean paired gain in official completion over the eight discovery pairs. We require an observed gain of at least 30 points and a two-sided exact randomization probability below 0.05 over all 256 assignments. Each pair is one unit. We will report the paired median, individual rates with Wilson intervals, count reaching 95/100, and descriptive 95% intervals resampling pairs with and without within-session resampling. We will report full-logo framing, left-hand transport and sustained grasp, and right-hand shutter interaction separately. Does the extra relation change manipulation or only where the controller takes a picture? Either is possible. Discovery costs will include failed runs and simulation time. No outcome is available at registration.
