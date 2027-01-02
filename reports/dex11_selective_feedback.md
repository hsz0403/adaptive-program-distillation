# Which measurements matter to a frozen program?

## Hammer measurement groups

In a four-layout hammer pilot, updating height alone at the planning step gave four loaded strikes. Updating orientation alone gave none. Horizontal position alone preserved the single stale-pose success. A prediction based on an average of two previous lifts matched the measured wrist predictor on every outcome, even during wrist interruptions. The experiment has not established an advantage for live wrist feedback over this fixed control. [Decision analysis](dex11_masks.md)

January 2, 2027 · RQ2 and RQ3 · Two prospective sensor interventions

With external state at 0.5 Hz, the frozen hammer program achieved 29/64 loaded strikes. Correcting height alone at one decision gave 64/64. Updating every hammer field except height gave 4/64. A wrist-based height estimate also gave 64/64 and needed no extra external reading.

![Loaded impact rates by information and wrist intervention](../figures/dex11_planning_state.png)

## A wrist interruption can help a controller with stale measurements

An earlier exploratory analysis suggested that briefly interrupting the lift could make an old reading more accurate. We therefore crossed two lift conditions and five observation conditions on 64 new matched layouts. Each used the original hammer motor, measured robot state at 50 Hz, and a reset observation followed by external state every 100 actions with random phase. Only the hammer state at step 102 changed. The next command returned to the usual stream. The intervention held wrist commands at their previous value over 12 steps during lift. Fingers and physical time continued normally.

| One-step estimate | Loaded strikes, normal | Loaded strikes, interruption | After hand screen, interruption | Median absolute height error, normal |
|---|---:|---:|---:|---:|
| Stale pose | 29/64 | 64/64 | 61/64 | 52.72 mm |
| Full current pose | 64/64 | 64/64 | 62/64 | 0 |
| Current height | 64/64 | 64/64 | 62/64 | 0 |
| Current except height | 4/64 | 64/64 | 63/64 | 52.72 mm |
| Height from wrist motion | 64/64 | 64/64 | 61/64 | 6.05 mm |

The primary comparison subtracts the benefit of refreshing the hammer during interruption from its benefit during ordinary lift. The estimate was **54.7 percentage points** (paired 95% interval 42.2 to 67.2), above the registered 15-point threshold. There were 35 positive differences and no reversals. With a full refresh there were no discordant strike outcomes between lift conditions. The one-sided 95% upper bound on discordance is 4.57%, so exact equivalence remains unproven. During interrupted lifting, median absolute height error under stale sensing fell to 6.66 mm. Slower motion is a plausible reason for the apparent benefit of interruption. The intervention also changes grasp mechanics.

A current height reading required an extra request on 62/64 layouts. The wrist estimate required none. Updating all fields except height gave two wins and 27 losses versus holding the stale pose under ordinary lifting, a change of −39.1 points (descriptive paired interval −53.1 to −25.0). This suggests that an inconsistent mixture of new and old coordinates may be worse than coherent stale geometry. A factorial test separating rotation and horizontal position could distinguish the causes.

Official and loaded counts agreed in all ten cells. We checked impact at native physics substeps using the loaded descending hammer and grasp criteria. The separate hand screen checks 5 mm overlap at command boundaries. It removed no ordinary-lift passes. We replayed the masked inputs and checked the common pre-decision commands and state. The study used 640 trials and 224,109 commands. These are 64 independent layouts under a single discovery.

## A changed trajectory can leave the task score unchanged

Across 50 paired layouts, removing information about a push from the camera pose increased residual error by 0.331 mm (95% interval 0.316 to 0.347). Every two-handed trial still passed the physical screen. Here the camera is the **object the robot holds**. The input was its simulated pose. This experiment measures state feedback separately from the RGB studies.

We applied a lateral force of 1.5 times the camera weight for 60 ms in both directions. During the response, the program received actual measurements or values from the matched unforced trajectory at the same time. We replaced the object pose, robot state, or both, keeping a live control. The primary outcome is displacement from the unforced path at 660 ms after onset. Average the signs within a layout before resampling. We also parked the left hand to study the mechanical contribution of support.

| Hands | Force direction | Live error | Object pose replaced | Stable returns with pose replaced |
|---|---|---:|---:|---:|
| Both | Negative | 0.206 mm | 0.385 mm | 50/50 |
| Both | Positive | 0.321 mm | 0.804 mm | 50/50 |
| Left parked | Negative | 0.227 mm | 0.887 mm | 40/50 |
| Left parked | Positive | 0.514 mm | 2.022 mm | 0/50 |

All 50 layout averages favored the live object channel with both hands. The lower paired bound exceeded the 0.25 mm practical threshold. Replacing the robot channel alone reduced average residual error by 0.091 mm, an exploratory effect in the opposite direction. Joint substitution raised it by 0.099 mm. The sensor effects therefore depend on which other signals the controller receives. With the left hand parked, replacing the object pose increased the residual by 1.084 mm (1.052 to 1.114). Stable return required a prior excursion and five successive samples within 1 mm and 1°. Official success was 50/50 in each of the 20 cells, including parked-hand cases. All parked-hand cases failed the strict handling check, which includes a supported photograph with correct shutter use and unobstructed framing. These neutralized controls cannot demonstrate intended bimanual manipulation.

The camera comparison used 1,000 episodes and 696,698 commands. The earlier attempt had 800 zero-command errors when an evaluation hook was reused across layouts. That attempt has no valid primary estimate. We retained all of it and ran the replacement on 50 disjoint layouts with process isolation. The 200 earlier executed episodes were excluded from this estimate.

## Limits and review

Both primary comparisons used 20,000 paired bootstrap resamples at the layout level and separate prospectively declared thresholds. All component comparisons and physical interpretations are descriptive. The two studies test distinct endpoints. No omnibus claim or simultaneous confidence coverage is intended. These are state-based causal tests on two different frozen Heuristic Learning programs. Both expose feedback effects within an episode. Neither demonstrates persistent learning.

The two completed studies and the hammer integration check used 11,262.33 CPU seconds and 11,597 allocated core seconds. The invalid first camera study separately used 1,993.13 CPU seconds and 2,080 core seconds, already recorded. There were no GPUs or additional paid API calls. Historical program discovery and unknown model costs are separate.

Would changing grasp geometry invalidate the height forecast? Can another controller exploit the same scalar measurement? Should practical recovery be judged by final success, transient contact or both?

[Hammer cells](../tables/dex11_planning_state.csv) · [Hammer contrasts](../tables/dex11_planning_effect.csv) · [Camera cells](../tables/dex11_braced_stream.csv) · [Camera contrasts](../tables/dex11_braced_pair.csv) · [Costs](../tables/dex11_mask_cost.csv)

## Independent assembly comparison

After one full peg update, three position readings gave 64/64 physical insertions. Three rotation readings at the same times gave 2/64. The paired advantage was 96.9 percentage points, with a 95% interval from 92.2 to 100. No condition passed the additional two-hand requirement, including continuous state feedback. This separates successful insertion from the specified division of labor. [Measurement components](dex11_peg_fields.md)
