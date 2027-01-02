# When does keypress timing need current feedback?

January 2, 2027 · RQ2 · A prospective test of timing in an engineered Heuristic Learning controller

With tablet pose errors, current finger-based timing passed 109/160 strict checks versus 67/160 with timing borrowed from another run. The paired gain was 26.25 percentage points (95% interval 18.75 to 33.13). The advantage was concentrated under persistent bias. Under framewise noise the strict gain was 5 points with an interval spanning zero. All three schedules passed 80/80 clean layouts.

![Tablet entry and hand support under three sensing conditions](../figures/dex11_tapping_summary.png)

## Does a fixed rhythm suffice?

The previous program could use changes in measured finger configuration to decide when to advance to the next digit. Its success might instead reflect a predictable sequence. We froze the controller and its pose filter, travel and two-hand motion feedback. We changed only the rule that advances the sequence.

* **Live** uses the current episode's measured finger movement with a geometric and time guard. There is no tactile oracle.
* **Fixed** uses a schedule chosen on four separate development layouts from six candidates with different initial times and intervals.
* **Exchanged** uses the three times from another episode with the same error type. Each member of a pair supplies the other's schedule. No donor is selected by success. This is a counterfactual intervention on timing.

The scoring cohort comprised 80 new native layouts in 40 independent donor pairs. Each layout was tested under clean measurements, framewise error and persistent bias, for each of the three methods. Pose perturbations used the registered 1 mm and 1° scales. We kept the other sensor inputs, original horizon and official score. All 720 trials executed. A strict pass adds clean sequential entry, continuous left grasp and at most 5 mm sampled overlap.

| Sensor condition | Live native | Fixed native | Exchanged native | Live strict | Fixed strict | Exchanged strict |
|---|---:|---:|---:|---:|---:|---:|
| Clean | 80 | 80 | 80 | 80 | 80 | 80 |
| Framewise noise | 80 | 69 | 69 | 52 | 49 | 48 |
| Persistent bias | 80 | 48 | 48 | 57 | 22 | 19 |
| Both perturbed conditions, out of 160 | 160 | 117 | 117 | 109 | 71 | 67 |

Rows above the pooled total each have 80 trials per controller. Identical totals mask different failures. In the noise condition, eight starts passed only under the fixed schedule and eight only under the exchanged schedule when comparing those two native scores. For bias those counts were seven each. This comparison is descriptive.

## How reliable is the contrast?

The primary outcome averages the strict difference between live and exchanged timing over the two perturbed streams and both directions of each donor pair. The live rule gained on 28 pairs, lost on one and tied on 11. A 20,000-draw paired bootstrap cleared the registered positive lower bound and ten-point effect threshold. An independent calculation enumerated the empirical bootstrap distribution by convolving the 40 pair scores. It gave 19.38 to 33.13 points. The small change at the lower limit reflects finite resampling of a discrete statistic. We retain the registered interval above.

The strict difference versus the fixed schedule was 23.75 points (16.88 to 30.63). For the exchange comparison alone, bias gave 47.5 points (36.25 to 58.75) and framewise noise gave 5.0 points (−2.5 to 12.5). These are secondary, descriptive comparisons without simultaneous coverage. In the clean condition no pair differed on strict success. For 40 pairs, zero observed differences still permits a 7.2% upper one-sided 95% limit on a nonzero pair effect.

## What changed physically?

Exchanging timing changed actions in 158/160 perturbed cases. Native success improved by 43 cases with the live rule. However, the live controller still lost 51 of its 160 native passes on the stricter endpoint. Every one of these lacked continuous left-hand support. On these runs, better advancement of the tapping hand did not resolve the other hand's failure. The role and contact screen should remain visible alongside the native result.

We verified the matched initial states, sensor draws, action limits, native termination, scheduled interventions and event times. The verifier performed 276 action reconstructions, including every live trial replayed with its own recorded event times. In the development check, an array indexing mistake stopped the verifier before scoring. A correction to the two-hand quaternion check recovered all 96 original development records. We froze the selected comparison before drawing the main cohort. No preflight failure was replaced with a new episode.

This is online feedback from one engineered extension of an HL program. The robot retains motion feedback even when we replace the keypress schedule. The result does not establish autonomous learning across episodes. A finger signal can change during ordinary motion as well as under load. A useful next test compares event times with actual key contact, then perturbs the joint measurement or response lag. Would another independent controller exploit the same signal? Does timing help when calibrated sensor precision is limited?

The timing experiment used 5,063.74 CPU seconds and 5,242 allocated core seconds, including 45,967 pilot and 269,484 main-study commands. It includes the failed preflight verifier and its repair. Inherited program discovery and earlier engineering are separate. No additional paid API or GPU was used. Model inference cost is unknown.

[Outcome counts](../tables/dex11_tapping_summary.csv) · [Paired effects](../tables/dex11_tapping_contrasts.csv) · [Development schedules](../tables/dex11_tapping_clocks.csv) · [Event times](../tables/dex11_tapping_events.csv) · [Alternative outcomes](../tables/dex11_tapping_coincidence.csv) · [Costs](../tables/dex11_tapping_cost.csv)
