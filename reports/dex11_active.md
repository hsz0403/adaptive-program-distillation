# Does it matter when the program looks?

## Closed-loop tablet comparison

With a biased tablet pose, 0.25 mrad of finger measurement noise reduced strict passes from 49 to 7 on 64 paired layouts. The fixed schedule retained 13 in each condition. On 50 further layouts a three-reading average recovered 32 strict passes versus 8 with raw timing and 15 with a fixed schedule. It lost two clean-signal grips. The joint requirement failed. [Results](dex11_signal.md)

## Prospective microwave timing test

In a fresh 64-layout microwave comparison, active timing passed 59 physical checks and the same schedule with its trigger disabled passed 60. The paired difference was −1.56 percentage points (95% interval −4.69 to 0). Each passed 63 official trials. The program changed its delivery schedule in 60 layouts. The single additional physical failure was a sampled overlap above 5 mm. No layout improved against the fixed parent. [Paired analysis](dex11_calendar.md)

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

## Paying for a second image

At the same 40 ms delay, acquiring the second hammer image two control ticks earlier raised physical passes from 1/8 to 5/8. By swing time the median position errors were similar, 3.9 and 4.1 mm. In a different four-layout integration test, a single shared calibration and a fresh post-lift image both gave 4/4 audited photographs. Uncorrected wrist propagation gave 0/4. All twelve of these image-based attempts passed the official score. [Timing and calibration](dex11_exposure.md)

## Responding to an unexpected push

Three independently discovered assembly observers changed motor commands 20 ms after a strong push, before any new object reading. Two supported four physical insertions out of four. The third supported two. None established a simultaneous two-hand hold at entry. In a separate microwave pilot the active eight-reading rule passed 10/10 pushes, compared with 9/10 for uniform and late fixed readings. One layout accounts for that difference. Reserving the last reading did not improve the four-reading result. [Timing and alternatives](dex11_sensing_events.md)

## January 2. Two prospective timing experiments

Predicting object motion may help even when the choice of measurement times is unimportant. In the first study, we cross holding or predicting poses with five timing rules for assembly and hammering. We compare requests triggered by the current trial with a development-selected fixed calendar, times borrowed from another trial, uniform spacing and random times. The hard caps are 4, 8, 16 and 32 external packets, including reset. One initial reading and full feedback anchor the curves.

We registered 4,300 conditions over 50 fresh layouts per task. Swapped timing creates 25 independent pairs per task. Exact schedule matches can share a trajectory after checking controller identity and every delivered input. Each comparator is charged its realized readings, and simulation costs are charged only once. We will report both totals. The replay and analysis preflight verified four masked cases and synthetic controls. The primary physical comparison averages over tasks and caps. To favor live requests over both fixed and borrowed timing we require at least five percentage points, a positive lower bound in both 97.5% paired intervals and at most 0.25 extra readings per episode in each comparison.

The second study is a development pilot motivated by the [unknown push times](dex11_observations.md). Only the food pose is metered. The robot and other channels stay live. The pilot tests whether an extra burst after a measured movement helps before grasp. It includes matched schedules, two fixed alternatives, a borrowed schedule and a prediction ablation. A request must precede access to the current food pose. The frozen motor's known reading window limits this finding to one engineering design. This study has no persistent state between episodes.


January 2, 2027 UTC · Two engineering pilots on hammering and assembly

**On three new layouts per task, feedback-timed queries, schedules copied from another layout and a fixed calendar gave identical physical success counts at every budget. In hammering, the live times themselves were identical across layouts.** This comparison tests two particular heuristics. It does not establish equivalence or an optimal sensing rate.

## What counts as a query

Every control step supplies current robot proprioception at 50 Hz. A separate process requests external data before seeing any of that step's object readings. A grant releases the object and fixture packet and costs one query, including reset. No actions can use simulator internals, task state, reward or future observations. Verification reran the estimator in a fresh process with unrequested packets removed. We checked query times, predictions and motor input hashes. We charged actual grants, including those on failed attempts. All external measurements here provide exact state. The cost of inferring a pose from pixels is separate.

## The first trigger spent too early

We tested an inherited switching estimator and holding the last measurement. For two matched development starts per task we crossed both prediction choices with live, transferred, uniform, random and movement-based schedules at four and sixteen readings. Separate initial-only and full references brought the total to 92 trials. A transferred schedule copies the other start's live request times. Uniform schedules use a development horizon. The fixed movement schedule used the distribution of object motion on two earlier full-feedback paths.

At four queries, live sampling consumed the last reading by command 36 or 49, depending on the task. This produced no loaded hammer strike or verified insertion in either predictor. Four uniform samples sufficed for 2/2 loaded strikes with either predictor. In assembly four movement-based observations plus prediction gave 1/2 insertions. Uniform sampling gave none. At sixteen readings the live, transferred and uniform schedules each gave 2/2 on both tasks with prediction. Keeping the latest pose under uniform sampling gave 2/2 strikes but no insertions. A reading can be valuable because it corrects the estimate, even when its precise timing does not matter.

## Reserve observations for the critical interval

In 72 additional trials we used three new layouts per task and kept the predictor fixed. Each budget reserved one reset measurement and then one observation in each of several disjoint windows chosen on earlier development evidence. The active rule could move each observation within its window based on proprioception and previous errors. The fixed schedule used the centers. The transferred schedule copied the times from the next layout in a three-way cycle.

| Query cap | Hammer, each schedule | Assembly, each schedule |
| ---: | ---: | ---: |
| 4 | 3/3 | 0/3 |
| 8 | 3/3 | 3/3 |
| 16 | 3/3 | 3/3 |
| 32 | 3/3 | 3/3 |

All 72 trials spent their exact budgets. Transferred timing differed from live timing on 0/12 hammer trajectories and 6/12 assembly trajectories. It changed commands on only four of the latter. The numbers above require a loaded strike or a physical insertion. No run in this second pilot cleared the stricter combined checks for hand roles and contact depth. The first hammer motor has hand self-contact issues. The assembly motor does not hold the tray with its left hand. These are mechanistic tests of the named motor programs. Three layouts cannot support precise uncertainty estimates.

## Is synchronization more valuable when lift is delayed?

The previous 96-trial fault pilot moved the wrist but rarely moved the lift time. A separate development study introduced longer communication outages around planned lift, keeping finger commands and the physical clock active. Two related hammer programs and three new layouts covered 8, 12 and 16 stale wrist commands plus clean references. Under full sensing the measured lift moved by 4, 7 or 11 commands. All six motor and fault combinations passed the timing screen. All four sensing approaches retained all 18 perturbed loaded strikes, including the fixed clock and latest-reading controls. Only the second motor passed the additional hand-depth test on all nine perturbed paths. Independent evaluation uses 50 paired layouts, both motors, fresh sensor phases and the three interruptions plus clean controls.

The scientific question is whether the live scheduler can outperform a well-chosen fixed calendar when the two produce genuinely different inputs. The next comparison should include timing transfer across independent pairs, enforced equal caps, realized counts, and both hold and predictive output. A large benefit over a schedule that simply spends its budget too early is insufficient evidence.

[Timing and resource table](../tables/dex11_timing_pilots.csv) · [Interruption checks](../tables/dex11_lift_interruption.csv) · [First interventions](dex11_sensor_pilots.md) · [Cost record](dex11_costs.md)
