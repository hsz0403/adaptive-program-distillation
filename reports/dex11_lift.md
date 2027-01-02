# When can old measurements suffice?

January 2, 2027 · RQ2 and RQ3 · Heuristic Learning motors with engineered sensing rules. One registered hammer test and two separate development investigations.

On 50 fresh hammer layouts, triggering pose prediction from measured motion and starting it on a fixed clock both gave 150/150 loaded strikes across three wrist delays. No layout favored either rule. A trigger changed many actions without improving completion.

![Loaded strike rates and median face error in the two motors](../figures/dex11_lift.png)

## Would detecting the start of motion help after an unexpected delay?

Earlier tests suggested that an estimate should start moving with the hand only after pickup. A fixed calendar already worked well. We hypothesized that a hidden delay would reward detecting the lift. Both prediction rules use subsequent wrist motion. Only their activation differs. The frozen motors ran at 50 Hz. Control code, sensing rules and the primary comparison were locked before drawing 50 new layouts. Native dynamics were unchanged. For 8, 12 or 16 commands around lift, the wrist received a stale command while fingers continued. The controller did not receive the timing. This custom communication fault has no measured hardware prevalence.

All sparse variants received the initial external state and then a reading every 100 steps with a random phase shared across arms. The continuous comparator received every state. We crossed two related motors, four schedules including no delay and four sensing methods. All 1,600 trajectories counted. We verified delivered packets and commands, then replayed official successes at 500 Hz. A loaded strike required a downward, force-bearing impact, contact with at least two finger groups and at least 39.99 mm of nail depth.

| Primary motor E12 | Undisturbed | 160 ms | 240 ms | 320 ms |
|---|---:|---:|---:|---:|
| Continuous | 50 | 50 | 50 | 50 |
| Hold last pose | 23 | 50 | 50 | 50 |
| Predict from fixed time | 50 | 50 | 50 | 50 |
| Predict from measured motion | 50 | 50 | 50 | 50 |

Each cell counts loaded successes out of 50. The primary effect averaged the three delays within each layout before 20,000 paired layout resamples. The difference was zero points, with a degenerate interval. The exact one-sided 95% upper limit on the probability of **any** disagreement in the three delays on a new layout is 5.82%. No pair improved or worsened. The registered ten-point improvement criterion failed. This does not establish equivalence across disturbances or across programs. Separate self-contact screening at 5 mm removed one of the 150 delayed successes for each prediction rule. In the earlier E04 motor every loaded strike failed this extra screen.

The intervention changed the movement. Under the longest delay, the motion trigger fired 10.58 commands later on average and the tool diverged from its clean path by a mean peak of 108.1 mm. In 47/50 cases the wrist returned within 3 mm of its clean trajectory for five consecutive ticks during the observation window. Both prediction rules averaged 3.26 object readings in those trials. Their actions diverged on all 50 layouts at each of the two longer delays. Action dependence alone would overstate adaptive value.

## Why did holding improve?

With stale poses alone, the primary motor improved from 23/50 without delay to 50/50 at each delay. Slowing the lift reduced the median error in the estimated striking face from 53.2 to 11.8 mm at the two longest delays. This is an exploratory explanation. At the 160 ms interruption the median was 21.8 mm. The pre-planning measurement count and age were identical within each pair. Among the 27 initial failures, the median lateral aiming discrepancy projected into the intended strike orientation fell from 17.2 to 3.9 mm at the shortest delay. We reconstructed estimates and packet hashes after observing outcomes. The reconstruction controls for sensor age. The delay also changes how the hand loads the hammer. A fresh test should change a single planning input while holding the preceding physical trajectory fixed.

[All cells with Wilson intervals](../tables/dex11_lift_scores.csv) · [Paired effects](../tables/dex11_lift_pairs.csv) · [Exploratory reconstruction](../tables/dex11_lift_geometry.csv)

## Can initial RGB estimates replace state throughout the strike?

One calibrated RGB frame gave 0/12 loaded strikes with each of two estimators. Adding one exact hammer pose during lift gave 12/12. This diagnostic used privileged information. All trials failed a separate hand-overlap screen. This is a different motor, E04, on the same twelve fixed-camera **development** scenes as the [initial localization study](dex11_sparse_pose.md). A nominal camera calibration, known geometry and 50 Hz proprioception were allowed. All visual estimates came from the initial official ego image. The nail estimate in the mixed condition also came from that frame. We used no wrist camera, neural model or runtime agent.

| Measurements | Loaded out of 12 | Median face error at planning |
|---|---:|---:|
| RGB at reset, hold | 0 | 57.0 mm |
| RGB at reset, switching predictor | 0 | 710.9 mm |
| Exact reset, switching predictor | 0 | 713.6 mm |
| Exact reset and early hammer refresh | 0 | 202.4 mm |
| RGB at reset and exact hammer at planning | 12 | 0 mm |
| Exact reset and both refreshes | 12 | 0 mm |
| Continuous state | 12 | 0 mm |

The early and planning instants were commands 29 and 78. The reference and the refreshed conditions are diagnostic controls. All official and loaded counts agreed. The marginal Wilson limits are 0–24.2% at zero successes and 75.8–100% at twelve. The data identify a useful time to measure this specific motor. They leave open whether a second **image** can recover that information. Even the full reference reached 13.15–16.76 mm peak hand-involved overlap. An independent attempt to reproduce the archived images on other compute nodes failed exact byte comparison. This remains a cached-image experiment. A separate renderer diagnostic is underway.

[Vision conditions, errors and costs](../tables/dex11_hammer_camera.csv)

## Does a burst of observations help when food slides?

On ten disturbed microwave development scenes, four late fixed readings of the food matched dense sensing at 8/10 audited completions. A motion-triggered burst achieved 6/10. Other scene channels remained live. The layout set included an additional two clean scenes. The frozen microwave controller received a hidden three-tick horizontal pulse on the food of twice its weight in magnitude on ten scenes. Measurements against ten matched clean trajectories confirmed 16.3–17.2 mm displacement at the end of the pulse. We metered only the food pose through its last use. The dense schedule used 151 readings, including reset. Holding just the initial pose achieved 0/10 under disturbance. We required native completion with the registered doorway and hand roles and at most 5 mm of task overlap.

At four readings with holding, the earlier fixed schedule gave 6/10 and the donor schedule 4/10. Adding a short velocity forecast to the triggered schedule yielded 7/10. At eight readings with holding, both fixed calendars, triggered timing and timing from another episode yielded 8/10. Checks withheld all unrequested food packets before replaying the actor. These are six donor pairs and reused comparisons. Marginal intervals are descriptive and ignore pairing across schedules. No independent evidence yet favors adaptive timing. A follow-up will test retaining a late reading after a burst.

[Timing and forecast combinations](../tables/dex11_food_timing.csv) · [Batch resources](../tables/dex11_lift_cost.csv)

## Interpretation and review questions

The delay test cost 359,559 commands, 2,754.70 worker CPU seconds and 1,976.25 checking CPU seconds including impact replay. The geometric reanalysis used 17.38 additional CPU seconds. The camera diagnosis used 53,260 commands and 579.05 plus 118.79 checking CPU seconds. Its first images came from the earlier cache. Microwave timing used 194,936 commands and 2,074.66 plus 89.13 checking CPU seconds. These are measured batch components. Historical discovery, image acquisition, queuing and unobserved reasoning costs are separate. No added API charge or GPU allocation. We cannot infer monetary savings from simulated query counts.

These experiments test within-episode prediction and sensing. The controller source stayed fixed and no state carried across episodes. Should the main analysis treat wrist recovery and final completion as separate outcomes even when they disagree? How much can a knowing designer exploit a controller's schedule before the correct comparison becomes a task-specific engineering baseline? A second coding-agent discovery panel will test source module reuse under separate blind evaluation.

## The first stroke and the final score

Updating only orientation yielded 2/64 loaded hammer strikes. Updating horizontal position yielded 26/64. Updating height alone gave 64/64. The disadvantage of orientation disappeared when height was also current. With a brief wrist-command interruption, the measured and the mean lift predictors both finished 64/64. The measured predictor was more accurate but finished by the first stroke on 10 starts versus 28 for mean motion. [Physical and timing verification](dex11_stroke_timing.md)
