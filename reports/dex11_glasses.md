# A faster fold and a harder landing

## Updated measurement and load tests

The faster glasses program completed all 100 layouts. With a 5 mm overlap screen it qualified on 99 at the usual 50 Hz check and 81 at 500 Hz. In the 80 pairs reserved for the follow-up measurement, the revision had 14 more missed violations than the parent (+17.5 points, paired 95% interval 10.0 to 26.3). [Evidence and limitations](dex11_contact_sampling.md)

## Previous results

The faster glasses controller used 42.6% fewer commands per qualifying nominal delivery [41.4%, 43.2%]. Under official dynamics changes it lost nine qualifying deliveries per hundred. All trials still passed official scoring.

## What counts as a time saving?

Two independent programs had both placed folded glasses into the case. The faster one showed more overlap and less clearance. A new engineering effort inherited only the slower E02. We asked if a shorter motion could preserve completion and clearance. The original and revised controllers were frozen before sampling 100 new paired layouts. The revision used no human examples or scoring during development. E55 is the revision and E56 is the parent evaluated on these same layouts.

The native evaluator checks sustained fold and placement. Our additional qualification requires the geometric placement and release witness, at least 10 mm lateral clearance and at most 5 mm peak sampled overlap including self-contact. Define the cost per qualifying delivery as C = total episode commands / qualifying deliveries. This charges for unsuccessful attempts too. We targeted a revision-to-parent ratio at most 0.75 with no more than five percentage points of marginal loss on either completion measure. These were empirical gates. They do not prove noninferiority.

| Paired condition | Official, both | Qualified, parent | Qualified, revised | Revised / parent cost, 95% interval |
|---|---:|---:|---:|---:|
| Nominal | 100/100 | 100/100 | 99/100 | 0.574 [0.568, 0.586] |
| Native dynamics variation | 100/100 | 100/100 | 91/100 | 0.625 [0.592, 0.669] |
| 1 mm and 1° persistent error | 100/100 | 100/100 | 95/100 | 0.598 [0.574, 0.632] |
| 1 mm and 1° temporal noise | 100/100 | 100/100 | 97/100 | 0.586 [0.568, 0.611] |

The nominal parent used 115,167 commands and the revision 65,465. At 50 Hz this is 23.03 versus 13.23 seconds per qualifying delivery. Nominal qualification fell one point [−3, 0]. With native dynamics variation the difference was −9 points [−15, −4], outside our prespecified guard. Six exceeded the overlap limit and three missed the lateral clearance target. The two other changes were −5 [−10, −1] and −3 [−7, 0] points. These are descriptive secondary comparisons on the same layout bank. We resampled entire paired layouts 10,000 times. All denominators remained positive. Tables include Wilson intervals and directional counts. The unit of inference here is a layout for one inherited pair.

## How much came from timing?

A separate 32-layout comparison kept four development-selected versions of the same family. All four completed all official trials. The parent used 36,848 commands. Changing timing alone used 22,464 with 31 qualified deliveries. A revised path used 21,440 with 31. Advancing on observed hinge motion used 20,952 with 32.

Timing accounted for 90.5% of the reduction in raw commands between parent and final revision. The last change cut another 15.25 commands per start. The first hinge crossed its target at the same mean step. The second crossed about 6.3 commands earlier. The final cost ratio against the preceding path was 0.947 [0.886, 0.977]. It passed the targeted 2% saving. Part of that cost change comes from one additional qualified scene. These are dependent versions from one search, so they provide no evidence about independent agent reliability.

## Did the controller miss the hardest impacts?

For the first 20 nominal pairs the 50 Hz screen flagged no trial. At the 500 Hz integration rate four revised deliveries exceeded 5 mm (20%, Wilson 8.1–41.6%), versus zero for the parent (0–16.1%). The largest peak was 6.02 mm. The four had 28 ms above threshold in total. All 40 had a clear hand and bottom contact throughout the last 100 ms. The mean vertical support supplied by the case bottom over that interval ranged between 99.2% and 101.2% of the weight.

This is a sampling concern, even when the glasses end up resting in the case. The remaining 80 pairs were reserved for a separately registered full-rate measurement check. They were already scored at the original rate, so the follow-up is exploratory. Would the engineering speed decision survive measurement of every contact peak? Which measure of impact matters mechanically?

Extra engineering used 109,574 commands over 156 trials and 919.6 measured worker CPU seconds, in addition to E02. The main and component tests used 824,266 commands over 928 trials, plus 36,123 commands in 40 replays. Simulation, replays and the accompanying checks used 7,028.2 CPU seconds. Model inference costs are unknown. These timing results compare simulated execution. They do not price physical wear, damage or safety.

[Aggregate outcomes](../tables/dex11_glasses_delivery.csv) · [Cost ratios](../tables/dex11_glasses_ratios.csv) · [Paired differences](../tables/dex11_glasses_contrasts.csv) · [Physics check](../tables/dex11_glasses_peak.csv)

## Touching, pressing and supporting

On the third glasses program, all 100 trials ended with case-bottom contact. Only 59 had no hand contact throughout the last 100 ms at full physics resolution. The controller still pressed down in 34.

The native score accepts a folded pair in the case. Our original five-reading release test identified 64 trials with no sampled hand contact. Replaying the original actions at the 2 ms physics step found contact between readings in five of those 64 and no changes in the opposite direction. The paired reduction of 5/100 has a Wilson interval of 2.2–11.2% for the fraction missed. The clear fraction at full resolution was 59% [49.2, 68.1].

We separately averaged vertical hand force over the final 100 ms. A magnitude exceeding 10% of the weight counted as pressing when downward or supporting when upward. Of the 41 trials with some contact, 34 met the pressing criterion and none met the supporting criterion. Seven had contact without that much net load. This check distinguishes a tap from net load only approximately. We have no post-termination release data. How much extra time and motion would a verified release require? The 100 additional physics replays and checks for the third glasses program took 1,140.5 CPU seconds.

[Counts and Wilson intervals](../tables/dex11_glasses_terminal.csv)
