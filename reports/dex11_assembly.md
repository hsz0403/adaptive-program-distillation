# Assembly with the tray off the table

The first independent program inserted a peg without moving the tray. Could an engineering revision maintain completion while physically supporting the tray with the other hand? This is an additional manipulation objective. The official description requests a left-hand grasp. Suspending the tray is a stronger test.

![Tray rise and peg alignment during assembly](../figures/dex11_assembly.png)

## Matched evaluation

We froze an engineering revision after a separate development session and drew 100 new native scenes. The unmodified parent (E18) and the revised program (E17) then saw the same starts. The deployed programs received privileged object poses and measured robot state. Contact checks and success evaluation ran separately. Neither program received the measurements used in the audit.

| Outcome | Inherited | Revised | Paired change and 95% interval |
|---|---:|---:|---:|
| Official success | 100/100 | 100/100 | 0 points [0, 0] |
| Physical insertion | 100/100 | 100/100 | 0 points [0, 0] |
| Insertion with both grasps and tray supported above the table | 0/100 | 100/100 | +100 points [100, 100] |
| Mean commands | 392.48 | 400.00 | +7.52 [7.14, 7.89] |
| Mean final center offset | 0.242 mm | 0.632 mm | +0.390 [0.338, 0.443] |

The independent check requires right-hand transport and seating at the bottom of the socket during the last 30 observations. The stronger event also requires earlier left-hand transport, simultaneous grasps at entry and no tray contact with the table at that moment. The grasp diagnostic checks opposing surfaces, different digits and relative motion over five samples. The largest sampled overlap stayed below 1.6 mm for both controllers. Contact geometry cannot establish how much force each finger supplied or exclude short events between observations.

The table uses 10,000 paired resamples of whole starts. For uniform binary observations the empirical distribution collapses. Separate 95% Wilson intervals are 96.3–100% for 100 successes and 0–3.7% for no successes. No scene got worse on the official score, while 91 ended with larger alignment error. This is one inherited solution and one revision. There is no estimate of engineering success across solvers.

## When precision changed

We aligned completed insertions by the last passage of the peg tip through the socket rim. At that moment the revised tray had risen 77.11 mm on average. The paired rise difference was 77.13 mm [77.11, 77.16]. The revised peg was closer to center by 0.099 mm [0.090, 0.109] at entry. The advantage reversed later. The gap measured at termination differs from the gap at any fixed time after insertion because episode lengths vary. The curves are a post hoc description, with pointwise paired resampling and no correction for inspecting many times.

The native score conceals a change in physical coordination and a small loss of final precision. Whether the left arm was necessary for this revised motion is a separate causal question. We registered a replay test holding each arm stationary in turn. A later independent wording study compares short goals with the complete task description. Does a fair comparison require a grasp, active load support, or only completion of the official goal? We report these separately.

## Costs

The parent used 16 distinct files in 24 submissions, 129 development episodes, 52,484 commands and 638.8 worker CPU seconds. The revision added 10 distinct files in 13 submissions, 77 development episodes, 30,366 commands and 451.4 worker CPU seconds. This brought development to 82,850 commands across both sessions. Source size increased from 5,662 to 8,400 bytes. Median action latency in these trials was 629 and 895 microseconds respectively. The two matched evaluations used 79,248 steps and 997.3 CPU seconds before audits. No GPU or separate paid service. Model usage and inference cost remain unknown.

[Paired differences](../tables/dex11_assembly_pairs.csv) · [Event profiles](../tables/dex11_assembly_profiles.csv) · [Original wording and roles](dex11_wording.md)

## Independent rediscovery

A second independent solver under the short goal reached 100/100 on nominal starts and 100/100 with native randomized dynamics. The 95% Wilson interval in each condition is 96.3–100%. On all 100 nominal starts we verified physical insertion, with no left-hand contact with the tray. This repeats the original tabletop behavior despite the second instruction clarifying insertion. Neither short description required a left-hand grasp. The full wording is being studied separately. We kept separate development and evaluation banks, with up to 3,600 seconds and 80,000 commands for discovery.

This attempt used 11 distinct files in 21 submissions, 122 development episodes, 57,781 commands and 749.5 worker CPU seconds. Its two verified evaluation conditions used 87,575 steps and 1,334.9 CPU seconds. Other controllers’ results and additional conditions remain distinct. [Evaluation receipts](../tables/dex11_followup.csv)

## Did the left hand actually bear the weight?

A hand can touch the tray without supporting it. To check whether that explains the earlier grasp result, we replayed the first 20 paired starts at the physics rate, retaining the original action streams. We verified the measured poses and native outcome against the originals. This is an additional diagnostic of existing episodes. No further independent policies or starts are included.

Over the 0.5 seconds ending at insertion, we measured upward contact impulse delivered to the tray by each hand, the table and other bodies. Each impulse was divided by the weight of the tray times 0.5 seconds. At rest before manipulation the tabletop measurement recovered the expected weight within the specified 10% tolerance. We required the left hand to carry more than half the load on average, with pressure on at least 95% of physics steps and no supporting fixture pressure.

| Diagnostic | Parent | Revised |
|---|---:|---:|
| Native completion | 20/20 | 20/20 |
| Left hand carries the tray | 0/20 | 20/20 |
| Average fraction of weight borne by left hand | 0 | 0.99998 |
| Average fraction borne by the table | 1 | 0 |

The paired mean change in left support was 0.99998 [0.99994, 1.00002] from 10,000 whole-scene resamples. At every 2 ms sample in each revised window the hand maintained pressure and the table supplied none. Wilson 95% limits on the corresponding binary event are 83.9–100% for the revision versus 0–16.1% for the parent. The small range of force estimates reflects the short, nearly stationary hold in this simulator. It supplies no estimate of real-world grip safety. An arm-removal intervention addresses the separate question of whether this physical role was necessary for the commands to succeed.

The physical assembly audit replayed 15,852 commands in 96.1 CPU seconds. No new discovery cost. [Load decomposition](../tables/dex11_assembly_load.csv)

## Does a failure after removing one arm establish that both were needed?

A software reach limit explained ten failed insertions when we withheld the left arm. Widening it restored all ten. The tray barely moved and the one-arm variant still violated the assigned hand roles.

An earlier intervention stopped the left arm of a controller that normally brings the tray towards the right arm. Eight failures on 20 exploratory starts all occurred at an internal limit on the right wrist. We froze a second version that extends the permissible reach by 60 mm along the world Y axis. Both limits fall inside the simulator's native range. That was the only policy change. We paired both versions on 64 fresh nominal starts, with and without left-arm commands. Live right-hand feedback was retained throughout.

| Arm condition | Original limit | Wider limit | Both assigned roles |
|---|---:|---:|---:|
| Both active | 64/64 | 64/64 | 64/64 each |
| Left held neutral | 54/64 | 64/64 | 0/64 each |

The entries require official success and independently detected insertion. The two measures agreed in all four cells. The prespecified gain with the left arm neutral was +15.6 percentage points [7.8, 25.0], ten gains and no losses. It cleared the 15-point target and positive lower-limit rule. Pointwise 95% Wilson limits are 73.6–91.3% for 54/64, 94.3–100% for 64/64 and 0–5.7% for 0/64. We resampled 10,000 whole layouts for the paired interval. With both arms active no command changed, so the interaction was also +15.6 points. We cannot infer equivalence on other scenes.

With the left arm held neutral the original bound was reached in 50 trials. All 50 first action differences were confined to the constrained coordinate when the original bound applied. Twelve trials stayed at the bound for the final 50 commands, including all ten failures. The wider version had no such stalls. Maximum tray motion before insertion or timeout was 0.192 mm in the original neutral condition. Mean peak motion with both arms active was 184.2 mm. The original left hand performed useful transport. Reaching a stationary tray was also feasible. This mechanism concerns one program, separate from the randomized instruction study.

The four assembly conditions used 256 trials, 127,585 commands, 1,900.1 simulation CPU seconds and 4.6 analysis CPU seconds. [Counts and displacement](../tables/dex11_assembly_range.csv) · [Paired outcomes](../tables/dex11_assembly_range_pairs.csv)

## Sparse sensors and uncertain locations

With object readings at 2 Hz, tracking the peg with the moving wrist recovered 50/50 physical insertions from 0/50 with stale poses. Updating position alone produced two official successes and one physically verified insertion. [Motion and input checks](dex11_feedback.md)

Both assembly programs completed 4/4 clean insertions. A 3 mm tray localization error left 6/16 and a 6 mm error left 0/16 for each program. The smaller error allowed all 16 pegs to enter the opening. Ten of those insertions per program failed the sustained seating test. These are four development layouts in a separate stress test. [Misregistration study](dex11_adaptation.md)

## Independent localization test

A correction estimated from a single tray grasp restored 128/128 supported insertions at nominal mass and 127/128 with randomized mass. Simple displacement correction yielded 81/128 and 76/128. No memory passed between trials. [Evidence and failure replay](dex11_calibration.md)

## Independent assembly comparison

After one full peg update, three position readings gave 64/64 physical insertions. Three rotation readings at the same times gave 2/64. The paired advantage was 96.9 percentage points, with a 95% interval from 92.2 to 100. No condition passed the additional two-hand requirement, including continuous state feedback. This separates successful insertion from the specified division of labor. [Measurement components](dex11_peg_fields.md)
