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
