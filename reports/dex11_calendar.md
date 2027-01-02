# Does a better time to look depend on the episode?

## Additional fixed controls

Active microwave timing changed 60 of 64 command streams. Its only extra physical failure involved one sample of food against the oven above the 5 mm overlap limit. In a four-layout assembly replay, estimating noise online gave no extra insertions over a fixed threshold. With shared finger noise it spent 0.262 more readings per episode at the tested lower doses. [Evidence](dex11_control_checks.md)

January 2, 2027 UTC · Heuristic Learning · RQ2 and RQ3 · Prospective microwave comparison

In a fresh 64-layout microwave comparison, active timing passed 59 physical checks and the same schedule with its trigger disabled passed 60. The paired difference was −1.56 percentage points (95% interval −4.69 to 0). Each passed 63 official trials. The program changed its delivery schedule in 60 layouts. The single additional physical failure was a sampled overlap above 5 mm. No layout improved against the fixed parent.

![Paired recovery differences and successes grouped by intervention time](../figures/dex11_calendar.png)

## Motivation and design

An [earlier development study](dex11_sensing_events.md) gave active timing 10 physical passes out of ten compared with nine for a fixed alternative. One case accounted for the advantage. The new primary control keeps the precise schedule the robot would have used had it never reacted. The hypothesis was that adjusting later measurement times when observed food motion changed would improve recovery.

We froze the motor, schedules, intervention and analysis before drawing 64 new layouts. Each received a matched horizontal push of twice food weight for three commands in a random direction along one axis. The hidden onset ranged from 55 to 136 inclusive. The evaluator verified matching pre-push action and object histories against a dense undisturbed control. The measured displacement difference after three commands was 15.28 to 17.31 mm in the intended direction. These are custom simulation disturbances. Native success, episode limits and command ranges were preserved.

Only the external food pose is rationed. Robot measurements and other external fields remain live. Between readings, each method holds the most recent measurement. The active program can advance later readings based only on previously requested positions. All five sparse conditions received exactly eight food poses per episode, including reset. The dense condition got 151 through command 150. The earlier final read comes from a schedule selected on development data. Borrowing swaps the active schedules within each of 32 pairs of independently drawn layouts. Each layout's decisions were verified by replay with unrequested observations masked.

## All outcomes

| Food measurements | Official / 64 | Physical / 64 | Earlier / 54 | Later / 10 | Active minus method in physical points, 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: |
| Active | 63 | 59 | 54 | 5 | — |
| Fixed parent | 63 | 60 | 54 | 6 | −1.56 [−4.69, 0.00] |
| Earlier final read | 61 | 60 | 54 | 6 | −1.56 [−4.69, 0.00] |
| Uniform | 63 | 60 | 53 | 7 | −1.56 [−7.81, 3.13] |
| Borrowed | 60 | 58 | 53 | 5 | +1.56 [−3.13, 6.25] |
| Dense | 63 | 61 | 54 | 7 | −3.13 [−7.81, 0.00] |
| Dense without push | 64 | 64 | 54 | 10 | Separate control |

The physical screen requires official success, passage through the finite doorway, the intended hand roles and no sampled task overlap above 5 mm. Every official success met the first two additional requirements. Counts fell at the overlap screen. The timing groups refer to the paired push time, including for the unperturbed control. Later means command 118 or after. The single layout at 118 passed every condition. The table also reports both sides of this boundary separately in the [subgroup data](../tables/dex11_calendar_groups.csv).

We retained all failures. The 95% intervals use 20,000 resamples of whole two-layout blocks to preserve pairing and donor dependence. Only active versus fixed parent is primary. It required at least a ten-point advantage, a lower limit above zero and discordance in at least three blocks. One block differed and favored the control. The earlier pilot advantage did not replicate. A single discordance gives weak information about small effects. These data establish neither equivalence nor harm. The secondary comparisons are descriptive.

## What might limit recovery?

All five physical failures under active timing followed late pushes. Even dense food feedback failed three of those ten layouts. Other state channels remained live throughout. The food may have moved too late for the motor to stabilize its grasp. Another possibility is that a small difference in sampled overlap determined the classification. An exploratory trace review will distinguish missed readings, changed actions and sensitivity to the depth threshold. The 5 mm endpoint remains primary. A separate measurement of hand-held motion at and after first contact would help distinguish a schedule limitation from a motor limitation.

The seven distinct active schedules demonstrate within-episode response. The controller does not learn across episodes. The question for review is whether the small late subgroup merits a balanced stress study that varies the remaining time for correction, given the weak evidence for an advantage from rescheduling.

## Cost

The 448 simulations took 356,456 commands. Simulation, independent replay and verification used 4,684.57 CPU seconds and 4,873 allocated core seconds across 65 allocations. Eligible queue times summed to 1,338 seconds. No new paid model use or GPU time. Prior program discovery, model tokens and inference costs are outside these measurements. The active arm delivered 512 food observations over 64 episodes. Medians across episodes were 162.48 microseconds for the motor median and 5.59 and 6.52 microseconds for the median and 95th percentile of the observation update. This saves measurements of one object relative to dense sensing. It does not establish a reduction in full camera or end-to-end deployment cost.

[All methods](../tables/dex11_calendar_totals.csv) · [Timing and direction](../tables/dex11_calendar_groups.csv) · [Paired checks](../tables/dex11_calendar_pairs.csv) · [Resource accounting](../tables/dex11_calendar_cost.csv)

In the tables clock means fixed parent, fixed means the earlier final read and yoked means borrowed. Joint denotes official success with physical passage and role checks. Passed adds the depth limit. Over denotes sampled task overlap above 5 mm regardless of native outcome. Reacted counts a change flag. Differ from clock compares delivered schedules. At 118 and after 118 are separate sensitivity rows within the larger group from 118.
