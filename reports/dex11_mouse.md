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

## Could an informed choice rescue the carry?

Choosing a mouse controller with true mass gained 2.8 points over the best pooled fixed alternative [−5.6, 11.1]. The heavy setting defeated every attempted carry, even with parameter information.

We tested the optional airborne carry followed by a new supported click. The ordinary task can also be solved by sliding the mouse. A carry requires at least 100 mm of horizontal travel while continuously elevated by 20 mm for 25 or more commands, no table contact during that interval and opposing digits touching for at least 90% of it. This development study used physical evidence alone in a bounded window. Official test rates are separate.

We varied grip, hand height, transport and timing on the same inherited controller. Across the search and validation data, **none of 308 heavy attempts** met the carry witness at 1.25 times the mouse body mass. These are repeated configurations, several with shorter development windows. They cannot be treated as 308 independent devices. Other bodies and inertia were unchanged. Changes to a single simulated body do not emulate a density change.

We ranked four candidates on eight new development layouts at each of three masses. The fixed choice maximized pooled completion. A privileged selector ranked the same candidates separately for each mass. Ties preferred fewer deep contacts and unintended button motions, then fewer commands and a deterministic identifier. We froze these choices before measuring them on the same 12 additional layouts, at each mass, for up to 590 commands per episode. Shared choices used the same measurement. We counted timeouts as failures. The 96 distinct validation rollouts are included in the cost below.

| Body mass | Parent | Fixed choice | Informed choice |
|---|---:|---:|---:|
| 0.75× | 4/12 | 9/12 | 10/12 |
| 1× | 12/12 | 12/12 | 12/12 |
| 1.25× | 0/12 | 0/12 | 0/12 |

The informed alternative gained 16.7 points [8.3, 25.0] over the parent, equally weighting the three masses. The fixed revision alone gained 13.9 points [5.6, 22.2]. At the light endpoint the informed choice gained two paired cases and lost one against fixed. The other endpoints contributed no difference. The limits come from 10,000 whole-layout resamples. The 95% Wilson intervals for 9/12 and 10/12 are 46.8–91.1% and 55.2–95.3%. With just 12 layouts we cannot establish equivalence.

We closed this development branch before testing persistent memory. There is no demonstrated remedy here for the heavy endpoint. Identifying a parameter would be insufficient without a motor that handles it. Alternative grasp mechanics remain open. A research question is whether the extra handling requirement justifies this cost when sliding is permitted.

The mouse screen used 229 distinct program files in 464 development rollouts, 211,290 commands and 1,679.4 measured CPU seconds. These files include numerical variants of one lineage. The original discovery cost is additional. [All rates](../tables/dex11_mouse_screen.csv) · [Paired changes](../tables/dex11_mouse_screen_pairs.csv) · [Search effort](../tables/dex11_mouse_screen_costs.csv)
