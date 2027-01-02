# What did the early measurement miss?

January 2, 2027 UTC · Heuristic Learning · RQ2 · Development replay of the original assembly disturbance study

On four development layouts with four push directions each, the median assembly position error was 9.04 mm after an immediate measurement and 0.66 mm after a late one. The comparison holds the motion fixed. The original closed-loop result favored a fixed late measurement. An earlier event can signal that the robot should look again without specifying the best time to look.

![Error on identical paths alongside earlier closed-loop insertions](../figures/dex11_settle.png)

## Three explanations

The [original contact-response study](dex11_trigger.md) found a finger signal on all 16 pushes. A robot acting on that signal immediately still failed on 13. The tool may continue moving inside the hand after the measurement. The fixture may move. Or the controller may react in a way that changes the trajectory and the next measurement.

We replayed the same archived path under each sensor rule. A given path came from the two-measurement arm, with complete external packets at reset and step 138. The replay provided only live robot measurements between requests. At a request it also provided the permitted scene state. The evaluator kept the complete scene to measure errors. The state estimator and the motor were already frozen. There was no additional policy selection.

The tested pushes lasted two commands at five times peg weight, along either sign of either horizontal axis. There were four layouts and one onset per layout. Each includes all four pushes and a sham. Six sensor schedules on 20 recorded motions yield 120 replay histories. The outcomes in the final column come from the corresponding original closed-loop trials, where motor commands could actually change.

## The precision approach

For commands 280 through 299 we expressed the peg in the tray coordinate frame. We computed the root mean square of its position error over those 20 steps, then the median across 16 pushed paths. For rotation we averaged the magnitude of the relative rotation over the same steps. No path ended before this window.

| Third reading | Relative position, mm | Relative angle, degrees | Hand-relative peg motion, mm | Median steps to first changed action | Original physical insertions |
| --- | ---: | ---: | ---: | ---: | ---: |
| None | 8.14 | 2.40 | 14.40 | — | 3/16 |
| At detection | 9.04 | 2.63 | 10.33 | 46.5 | 3/16 |
| Eight steps later | 5.26 | 1.67 | 6.69 | 38.5 | 4/16 |
| Twenty steps later | 3.36 | 1.12 | 4.11 | 26.5 | 5/16 |
| Fixed step 223 | 2.41 | 0.84 | 2.41 | 6 | 6/16 |
| Fixed step 265 | 0.66 | 0.21 | 0.64 | 0 | 16/16 |

The hand-relative measure is the change from the last observation to the approach window in the flange frame. It can include settling, elastic deformation and slip. The tray had zero measured position error here. Across the four layouts, mean position error ranged from 5.80 to 8.72 mm for immediate measurement and from 0.48 to 0.68 mm for late measurement. Each of the six original schedules inserted on all four sham cases. Event times and operation counts are repeated observations within a small development set. The ranges describe the layouts. They are not confidence intervals.

We independently reconstructed the finger trigger, query times, unaltered action prefixes and the complete baseline prediction stream. The first replay attempt failed because the reader omitted the table field from a granted packet. We preserved the failure, restored only that permitted field on queried frames and repeated the full check. No motor, query or estimator behavior changed.

## Interpretation

The peg continued moving relative to the hand. With the earlier reading, many steps elapsed before the first different action. The later reading arrived when the motor could immediately act on it. These explanations can coexist. The joint movement of angular and translational errors prevents attributing a success difference to position alone. Nothing in the replay establishes that lower estimation error alone caused the extra insertions. The four layouts also confound onset with scene.

A separate controlled simulation now compares corrections to position, orientation and both on matched starts. A separate [decision study](dex11_decision.md) asks whether a late measurement can be skipped. The earlier unsuccessful test of event timing remains closed. Should observation value be evaluated at the decision where the motor actually changes, alongside trajectory-wide error?

The replay processed 117,624 control steps from archived trajectories, with no new simulator commands. It used 44.53 CPU seconds and 50 allocated core seconds, including the failed first attempt. Combined eligible queue time was 1,706 seconds. Original trajectory costs are separate. No new GPU allocation or paid API use. Inference costs are unknown.

[Schedule results](../tables/dex11_settle_error.csv) · [Layout averages over directions](../tables/dex11_settle_groups.csv) · [Ranges](../tables/dex11_settle_ranges.csv) · [Costs](../tables/dex11_settle_fees.csv)

Now, short and long denote immediate, eight-step and twenty-step delay. Early and late are fixed readings at 223 and 265. The cluster index distinguishes aggregate groups of four directions. Lag starts at the additional measurement. Angular errors are degrees and distances millimeters.
