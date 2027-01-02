# When does a hand-relative estimate transfer?

## A prospective test of delayed lift

On 50 fresh hammer layouts, triggering pose prediction from measured motion and starting it on a fixed clock both gave 150/150 loaded strikes across three wrist delays. No layout favored either rule. A trigger changed many actions without improving completion. With stale poses alone, the primary motor improved from 23/50 without delay to 50/50 at each delay. Slowing the lift reduced the median error in the estimated striking face from 53.2 to 11.8 mm at the two longest delays. This is an exploratory explanation. [Delayed lift, RGB and food sensing](dex11_lift.md)

January 2, 2027. Two frozen engineering comparisons, followed by a separate observer discovery study.

**Moving an estimated object pose with the wrist raised watering from 39/100 to 100/100 official passes. The same frozen transformation reduced hammering from 48/100 to 0/100. On a different assembly motor, updating the peg alone restored 50/50 supported insertions.**

On 100 fresh hammer layouts, delaying propagation until lift restored every strike with each of two related motors. A fixed clock matched it. The measured lift times varied by just one command per motor.

![Estimator transfer and a timing control on a new hammer cohort](../figures/dex11_observer.png)

## Which part of the solution travels?

A measurement taken before pickup may be more reliable in world coordinates than in the moving hand frame. After grasp, motion of the hand can predict object motion. A previous assembly test recovered 50/50 physical insertions by propagating the complete pose between sparse measurements. We asked whether the same transformation could help other frozen motors without tuning. The wrist transformation rotates the last measured object about the earlier wrist origin, then moves that origin to the current position. It updates orientation as well as position. Only the object and hand bindings change.

We compared the transformation to holding the last pose, with full live state as a reference. Live robot state arrived at 50 Hz. Sparse object and fixture readings arrived at reset and at a randomized periodic phase. One complete sweep of 100 phases per tool used 0.5 Hz. Two sweeps of 25 phases for tray assembly used 2 Hz. These choices followed earlier development observations. Every condition uses identical layouts and phase assignments within task. The task programs had already been developed. This tests transfer of a state estimator into existing policies. No new task was solved from its description in this comparison.

| Recipient | Hold | Propagate | Full | Paired official change in points, 95% interval |
|---|---:|---:|---:|---:|
| Watering | 39/100 | 100/100 | 100/100 | +61 [51, 70] |
| Hammering | 48/100 | 0/100 | 100/100 | −48 [−58, −38] |
| Two-hand assembly | 0/50 | 50/50 | 50/50 | +100 [100, 100] |

We required an increase of at least 20 points and a deficit of at most 10 points relative to full readings. Watering and assembly met the score thresholds. The three two-sided paired exact tests have Holm-adjusted p below 10⁻¹³. Descriptive intervals resample complete starts with their phases 10,000 times. A constant observed difference gives a degenerate bootstrap interval. For 50/50 the marginal 95% Wilson interval is 92.9–100%. Assignment without replacement across phases makes these intervals approximate. One motor per comparison precludes a population claim across controllers.

## Mechanism and physical verification

For the held tray, propagating the peg alone worked 50/50. Propagating the tray alone and reversing the hands both failed 0/50. We required a seated peg and distinct grasps during an unsupported entry. The dual estimate erred by 75.6 mm on the peg before first recorded contact and 1.83 mm afterward, averaging first within episode. The stale alternative erred by 0.26 and 40.3 mm respectively.

The sprayer estimate erred by 250 mm before first contact, yet all 100 propagated trials sustained an aimed pull with a grasp and trigger contact. Only 19 of 39 official stale-pose passes met that test. Every successful watering trial in the transfer comparison exceeded 5 mm of sampled hand overlap. All strikes by the original hammer controller exceeded the separate self-contact threshold. The revised hammer controller passed both the strike and self-contact checks in 100/100 lift-triggered trials. We report overlap as a separate simulation quality diagnostic. The limits do not certify physical safety.

In hammering, pre-contact position error rose from 21.7 to 149.8 mm. Only 10/100 propagated runs supplied a post-contact error measurement. Conditioning on contact would therefore discard most of the failures. This is why success and the full set of lost contacts matter more than a conditional pose average.

## Could a trigger help simply because lift timing is predictable?

We first used six new development starts per motor to test six variants. A single extra measurement on ascent with subsequent propagation produced the required nail travel on 6/6 original trials and just 1/6 revised trials. We kept that failure. We then locked the periodic schedule, a lift rule shared across motors and a separate motor-specific clock fitted on development data. The lift rule uses the measured wrist descent and subsequent ascent. Neither version receives grasp or force information. **The trigger changes when prediction begins. It does not buy an extra reading.**

We tested all five variants in 1,000 trials on a new common set of 100 layouts and 100 randomized phases. Relative to hold, the lift rule gained 52 points [42, 62] on the original and 53 [43, 63] on its engineered descendant. Both primary paired tests gave Holm-adjusted p below 10⁻¹⁴. Every official success had a loaded downward face strike with at least two finger groups holding the tool, checked at 500 Hz. Full readings, fixed timing and measured lift each scored 100/100 per motor. Always moving the estimate scored 0/100 on both. Measured lift occurred at commands 74–75 or 98–99. The matched clock can reproduce the score on these starts. The observed tie does not demonstrate equivalence under altered timing.

## Accounting and scientific review

The three transfer tests used 900 trajectories, 528,380 commands and 6,885.3 measured CPU seconds including loaded strike replays. Verification added 81.3 CPU seconds. The 72 development probes used 37,059 commands and 265.4 worker CPU seconds. The second hammer panel used 1,000 trials, 444,137 commands and 3,808.6 worker CPU seconds, plus 1,383.9 CPU seconds for verification including replays. The matched clock and lift versions requested 2.44 measurements per trial on the original motor and 3.25 on the revised one. Stale hold averaged 6.85 and 8.72 because failures often ran longer. There was no separate paid service or GPU use. Historical motor development is separate. Token counts and inference cost are unknown.

All episodes used the original limits. No runtime language model or learned policy was used. We verified pose packets from the recorded histories and replayed successful hammer strikes. The original transfer log stored a sparse clock even for the full-input condition. For that condition the packet audit confirms live state at every action. This table counts every such action as a measurement. No sparse result uses that correction.

The next question is whether a source-only observer can infer when to change its assumptions without a target-specific timing table. A deliberate shift in timing would distinguish a causal switch from predictable motion. Reviewers should consider which physical checks are essential for a transfer claim, and whether sensor schedules should be matched by realized count or by opportunity to request.

[Transfer totals](../tables/dex11_observer_transfer.csv) · [Paired contrasts](../tables/dex11_observer_contrasts.csv) · [Development failures](../tables/dex11_hammer_tracker_dev.csv) · [Hammer totals](../tables/dex11_hammer_tracker.csv) · [Hammer contrasts](../tables/dex11_hammer_tracker_pairs.csv) · [New investigation](dex11_world.md)
