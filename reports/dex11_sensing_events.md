# Can the robot tell when another object measurement would help?

## Prospective microwave timing test

In a fresh 64-layout microwave comparison, active timing passed 59 physical checks and the same schedule with its trigger disabled passed 60. The paired difference was −1.56 percentage points (95% interval −4.69 to 0). Each passed 63 official trials. The program changed its delivery schedule in 60 layouts. The single additional physical failure was a sampled overlap above 5 mm. No layout improved against the fixed parent. [Paired analysis](dex11_calendar.md)

## A conditional measurement

In four assembly layouts tested with and without a push, a conditional third measurement preserved all eight physical insertions with 20 readings. Always measuring used 24 readings. Two per episode gave five insertions with 16 readings. No trial passed the separate two-hand check. The sensing rule was engineered after an earlier negative result. It used a frozen Heuristic Learning motor and predictor. [Sensitivity and cost](dex11_decision.md)

January 2, 2027 · RQ2 and RQ3 · Development studies in Heuristic Learning

Three independently discovered assembly observers changed motor commands 20 ms after a strong push, before any new object reading. Two supported four physical insertions out of four. The third supported two. None established a simultaneous two-hand hold at entry. In a separate microwave pilot the active eight-reading rule passed 10/10 pushes, compared with 9/10 for uniform and late fixed readings. One layout accounts for that difference. Reserving the last reading did not improve the four-reading result.

![Displacement and response times in matched assembly layouts](../figures/dex11_sensing_events.png)

## Which information changed the first action?

Each [assembly observer](dex11_source_observers.md) ran unchanged with the first independently discovered motor. Object readings included the initial measurement and at most seven more. Hand pose and finger measurements arrived every 20 ms. The sensor broker made the request before granting an object reading. We verified replay after removing all unrequested object data. The programs received no load value, change alert, contact state or outcome.

Four new layouts each received the same four force levels, including a sham. We applied a horizontal load at the peg for 40 ms at an unknown point during transport. The layouts covered both signs of each horizontal axis. Each layout had its own timing and direction. The full-state control had a median peak displacement of 1.30, 5.24 and 13.18 mm at half, twice and five times the peg weight, relative to the matched undisturbed path over 40 commands. The largest load is a stress test. All four methods passed every lower-load insertion.

| Strongest load | Object readings across four trials | Median delay to next reading | Physical insertions | Wilson 95% |
|---|---:|---:|---:|---:|
| Full feedback | 1,571 | 1 step | 4/4 | 51.0–100% |
| Observer 1 | 32 | 4 steps | 4/4 | 51.0–100% |
| Observer 2 | 32 | 15.5 steps | 4/4 | 51.0–100% |
| Observer 3 | 16 | 143.5 steps | 2/4 | 15.0–85.0% |

Official success and the physical insertion check agreed. Insertion requires right-hand carry, entry, continuous geometric clearance and 30 consecutive bottom-seating samples. No case passed the separate simultaneous-hold requirement. Trials share starts and motor programs. We have four independent layouts and three observer discoveries.

The first changed command followed a single tick of changed robot measurements. This can be ordinary feedback. Both misses on the third observer followed X-axis pushes. The next external readings came 202 and 243 commands later. Neither trajectory entered the socket. Forty commands after onset, the peg position relative to the hand still differed by 9.7 and 5.0 mm from the respective sham trajectories. Direction, timing and layout remain confounded.

We then compared four motion signals on these same development paths. A finger second difference crossed a threshold set from the four sham paths at the first tick in 12/12 nonzero conditions. Wrist acceleration did so in none. This post hoc separation could fail during natural changes in hand motion. The signal was chosen by the coordinator. It does not establish independent discovery of a detector.

## Did requesting a reading at a different time help?

An independent microwave panel held the motor and observation interface fixed. We rationed the food pose alone. Other external and hand channels remained live. Ten of twelve new layouts received a three-command push at twice food weight, with randomly timed onset and balanced direction. Two had no push. The endpoint requires the finite doorway path, both roles and at most 5 mm of task overlap. The dense control observed at every command through action 150.

| Food readings through approach | Uniform | Late fixed | Active | Other episode's active times | Reserve last |
|---|---:|---:|---:|---:|---:|
| Four, holding the latest pose | 9/10 | 8/10 | 9/10 | 7/10 | 8/10 |
| Eight, holding the latest pose | 9/10 | 9/10 | 10/10 | 9/10 | 9/10 |
| Four, short velocity prediction | 9/10 | 9/10 | 9/10 | 7/10 | 9/10 |
| Eight, short velocity prediction | 9/10 | 9/10 | 10/10 | 9/10 | 10/10 |

The reset-only control passed 0/10 pushes. Dense feedback passed 10/10. Both passed both unperturbed layouts. For eight readings without prediction, the sole win over late fixed occurred after a push starting at action 126. The adaptive program acquired its last two measurements at 129 and 133. The late fixed rule read at 137 and 146. Their earlier calendars also differed. Replaying the successful calendar everywhere could explain the advantage. The descriptive Wilson intervals for 10/10 and 9/10 span 72.2–100% and 59.6–98.2%. The shared donor schedules create additional dependence.

## What will distinguish the explanations?

We locked a new microwave comparison on 64 layouts. It includes the inherited adaptive schedule, the same calendar with its trigger disabled and a fixed calendar taken from the single informative win. A separate 50-layout assembly experiment uses three original observers and compares their own observation times with donor, fixed and same-layout sham times. Both studies keep donor pairs intact in analysis. An additional development panel tests waiting for the grasp to settle versus sampling immediately after a finger signal.

These are small, matched development experiments. A changed command alone does not show successful correction or learning across episodes. All three observers used a common motor. Would a fixed late reading recover the same physical performance with similar or lower cost? Does the timing advantage survive when neither direction nor layout predicts the force?

The microwave and assembly pilots used 4,891.34 CPU seconds and 4,991 allocated core seconds including verification and diagnostics. The 370 microwave records include ten matched no-force references. All 64 assembly trajectories were replayed to verify physics. There were no new paid API calls or GPU allocations. Discovery costs for the inherited programs are separate and inference costs are unknown.

[Peg displacement and outcomes](../tables/dex11_assembly_pulses.csv) · [Detection](../tables/dex11_assembly_trigger.csv) · [Microwave timing](../tables/dex11_food_calendars.csv) · [Paired wins](../tables/dex11_food_timing_pairs.csv) · [Resource accounting](../tables/dex11_sensing_pilot_cost.csv)
