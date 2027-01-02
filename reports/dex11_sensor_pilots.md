# What can two starts tell us about intermittent sensing?

January 2, 2027. Both pilots are development evidence. Each keeps the first frozen discovery per task, 50 Hz proprioception, native dynamics and independent outcome checks. Initial readings count. Distinct pilots use distinct layouts. No controller receives physical audit flags.

## How many successes survive a slower sensor?

With two layouts per task and the same seven schedules on each, the official counts were 22, 22, 21, 17, 18, 18 and 8 out of 22 for 50, 10, 5, 2, 1, 0.5 Hz and reset only. The corresponding passes with assigned roles and sampled hand overlap at most 5 mm were 9, 8, 8, 8, 6, 6 and 3. A fixed measurement frequency can land on different events as phase changes. The nonmonotonic counts do not identify a useful rate threshold. An audit import error stopped eleven workers before they could write results. Reverification used the original 154 unchanged traces. [All seven schedules](../tables/dex11_frequency_pilot.csv)

## Can prediction substitute for frames?

On 22 development starts across 11 tasks, a switching estimator produced 20 official successes against 17 for holding the last observation. Both achieved seven passes under the strict hand contact screen. Each task contributes one new case at 2 Hz and another at 0.5 Hz. Each has an independently randomized phase. The fifth arm uses the same switching code and requests up to 16 readings. The filter compares motion consistent with a stationary object and motion consistent with attachment. This engineering design inherits earlier task findings. Independent source-only search is a separate study.

| Method | Official | With event | With roles | Roles and ≤5 mm | Packets | First object error, mm |
|---|---:|---:|---:|---:|---:|---:|
| hold | 17 | 15 | 13 | 7 | 402 | 62.3 |
| velocity | 14 | 12 | 11 | 6 | 406 | 80.4 |
| rigid | 13 | 11 | 7 | 4 | 417 | 93.9 |
| switch | 20 | 18 | 14 | 7 | 316 | 22.1 |
| active | 19 | 16 | 14 | 6 | 301 | 47.7 |

Counts use 22 trials per row. Error averages each trajectory's root mean squared position error for the first bound object, giving equal weight to short and long trials. The held output serves all unbound channels between readings. Different policies stop at different times, so packet totals can differ under the same schedule. New processes reproduced each estimate and every delivered packet with all unqueried measurements removed. Timing, estimated poses, official scores and physical screens are separate endpoints. The strict overlap screen is a simulation diagnostic.

**Failures matter.** The periodic switch lost a mouse and a bucket trial that holding the most recent value passed. A rigid observer completed both assembly trials but failed both hammer trials. Neither switching variant demonstrated the two assigned assembly roles. One active trial earned the official pass without meeting the seating check. Fewer packets alone cannot establish efficient sensing because the controller can stop early. Two starts cannot measure discovery variability or support an interval for a single task and rate.

The two observation pilots used 97,351 and 71,560 commands, with 1,085.5 and 651.8 rollout CPU seconds respectively. They include sensor communication where used. Image estimates used 2.54 CPU seconds including successful scoring, excluding rendering and the failed serialization pass.

**Next tests.** The sealed periodic panel uses 100 fresh paired layouts per task and seven schedules. Separately, compare causal requests against a paired schedule from another episode, random and uniform sampling, a development-derived clock and continuous reference. The first hammer timing test is reported below. Should transfer require preserving the assigned hand roles even for a source program that never performed them?

[Per-task estimator data](../tables/dex11_estimator_pilot.csv) · [Preregistered thresholds and scope](dex11_world.md) · [Closed transfer tests](dex11_observer.md)

## A large displacement need not change the timing

We asked whether interrupting the wrist channel separates a clock from a motion trigger. This was a new development pilot with two related frozen hammer motors and three independent layouts shared by the motors. Each layout included an undisturbed control, loss of 6 or 12 wrist commands starting at tick 49 and loss of six from tick 73. The last wrist target was repeated while fingers, clock and physical simulation continued. The controller received no outage notification. Controls were full sensing and three schedules with 0.5 Hz external readings. We checked the executed commands, pre-interruption equality and substep loaded impact on every success.

In the 18 perturbed full-sensing trajectories the wrist deviated by 4.2 to 68.9 mm. All 18 retained a loaded strike. The trigger moved by **at most two commands**. None of the six predeclared motor and fault combinations reached the three-command timing screen. The largest wrist displacement moved the tool less than half a millimetre on that motor. Wrist motion and tool motion can decouple before grasp.

Over the 24 executions per approach including controls, full, clock and motion trigger each produced 24 loaded strikes. Holding produced eight. Every triggered strike on the first motor exceeded the 5 mm hand self-contact screen, versus none on the second. The 96 executions used 31,213 commands and 245.1 rollout CPU seconds. With only three paired layouts these are feasibility results. We retained all six null timing results and opened a distinct development test with outages spanning the expected lift. [Timing and contact ranges](../tables/dex11_wrist_interruption.csv)

## Which live measurements actually change commands?

A second diagnostic replayed the original 22 full-input paths on all combinations of current or reset information by channel. We counted 272 policy replays, 154,840 command requests, 124.46 CPU seconds and no failed replays. We reproduced every original action sequence under full input and checked the first divergence against the original closed-loop reset-only trials. Each channel was refreshed at 50 Hz or held at reset. Proprioception always remained current.

The smallest sets that reproduced every command on both recorded paths were as follows.

| Current information needed for exact action identity | Tasks |
|---|---|
| No external update | Microwave |
| Object position | Hanoi |
| Position and orientation | Glasses, mouse, hammer, tablet, photograph |
| Position, orientation and articulation | Watering, tongs, bucket |
| Position, orientation and fixture pose | Assembly |

All tasks still received the initial external packet. The assembly tray counted as a fixture for this table-supported motor. In hammering, nail position changed without changing commands when held at reset. For glasses, the same was true of hinge angles. Replaying an altered input can reveal the first response. After that the recorded state may no longer follow the counterfactual action. These are exact command comparisons on two development paths each, with no additional simulated completions. To establish quality losses we need a separate closed-loop intervention. [Field-by-field checks](../tables/dex11_channel_pilot.csv)

## Timing follow-up

On three new layouts per task, feedback-timed queries, schedules copied from another layout and a fixed calendar gave identical physical success counts at every budget. In hammering, the live times themselves were identical across layouts. [Active sensing comparisons](dex11_active.md)
