# Does carrying a mouse improve manipulation?

A revised mouse controller carried the device and then clicked it in 97/100 native starts, falling to 57/100 with randomized dynamics. The original sliding strategy kept 100/100 official successes in both conditions. The official task permits sliding. Lifting the mouse is an extra objective that tests a different skill. We asked whether an inherited controller could gain that skill while preserving the ability to operate the mouse. The registered target was a gain of 50 percentage points on the combined outcome and a loss of at most five points on the native score. It was met on the primary nominal panel. It failed under randomized dynamics.

## Paired trials

After a separate engineering search we froze the revised controller (E33) and the inherited first-pass controller (E34, same program as E11). The two programs acted on identical fresh poses, without scoring feedback. Each cell uses 100 starts. The dynamics panel reuses those poses. The primary combined event requires official success, a continuous airborne span of at least 25 control ticks at least 20 mm above settled height, 100 mm of horizontal transport during the span, opposing thumb and finger contacts during at least 90% of it and a new supported hand-driven left click in the pad after release.

| Setting and outcome | Inherited | Revised | Paired change in points, 95% interval |
|---|---:|---:|---:|
| Nominal official score | 100 | 99 | −1 [−3, 0] |
| Nominal with carry and click | 0 | 97 | +97 [93, 100] |
| Also settled and at most 5 mm hand overlap | 0 | 77 | +77 [69, 85] |
| Random dynamics official score | 100 | 73 | −27 [−36, −19] |
| Random dynamics with carry and click | 0 | 57 | +57 [47, 67] |
| Also settled and at most 5 mm hand overlap | 0 | 54 | +54 [44, 64] |

Intervals resample paired starts 10,000 times. Marginal Wilson intervals for the revised combined event are 91.5–99.0% and 47.2–66.3%. All 27 official regressions in the dynamics condition occurred without a qualifying carry. Of those 27, 26 had early button travel, 25 registered right-button motion and 24 had both. Every one exceeded 5 mm of sampled hand overlap. These are associated symptoms. Their causal ordering remains open.

## Did the hand bear the load?

In the first 20 nominal pairs we replayed all physics steps at 500 Hz. All poses and native outcomes matched. All 20 revised trajectories had a qualifying carry with simultaneous pressure from opposing digits throughout, no external support and average upward support from the hand of 96.6% of device weight. The 20/20 Wilson interval is 83.9–100%. None of the slide trials had an eligible airborne span. That leaves their airborne forces undefined.

Landing was imperfect. In all 97 nominal combined successes, first touchdown exceeded five degrees of tilt, with a median of 13.1 degrees. All then settled upright within five degrees, without hand contact for at least ten consecutive samples before clicking. The maximum sampled hand overlap anywhere in the trial ruled out 20 of these 97 on the stricter screen. The threshold is a simulator diagnostic with no hardware safety interpretation. Across all nominal trials the mean final planar offset increased from 2.0 to 46.3 mm. The revision saved 89.7 commands on average on nominal starts but took 66.2 more with randomized dynamics.

## What failed?

In equal-width bins of the official mass multiplier from 0.75 to 1.25 the combined counts were 21/27, 33/33, 3/24 and 0/16. This is a post hoc description. The initial table height and mass used the same first random draw. The highest bin also had the largest height changes. A separate study will decouple these factors and intervene on mass at fixed geometry. The first diagnostic reader requested a sample beyond an early end. A corrected reader treats unavailable samples as missing and checks the original trajectories without changing any outcomes.

Mouse development used 160 distinct files, 117,202 executed commands and 118,983 charged against the cap, including 140 supplementary search trials and three passive probes. We measured 981.5 worker CPU seconds outside the passive probes. The force check used 23,109 commands and 217.6 CPU seconds. The inherited discovery used 13 distinct files in 21 submissions, 128 development episodes, 79,427 commands and 570.2 worker CPU seconds. Inference usage and price are unknown. No GPU or additional paid API was used. This is one guided revision. It does not measure autonomous rediscovery or establish that a difficult grasp is preferable to sliding. Should robustness under the easier legal strategy be the primary engineering objective, with the harder task reported separately?

[Paired outcomes and Wilson intervals](../tables/dex11_mouse_carry.csv) · [Mechanical checks](../tables/dex11_mouse_load.csv) · [Exploratory strata](../tables/dex11_mouse_strata.csv)
