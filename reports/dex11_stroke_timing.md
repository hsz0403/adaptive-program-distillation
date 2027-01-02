# More accurate estimates can leave the first strike unfinished

Heuristic Learning · RQ2 and RQ3 · January 2, 2027 UTC · Prospective field interventions followed by an exploratory replay

Updating only orientation yielded 2/64 loaded hammer strikes. Updating horizontal position yielded 26/64. Updating height alone gave 64/64. The disadvantage of orientation disappeared when height was also current.

![First-stroke and final completions for a normal and an interrupted lift](../figures/dex11_stroke_timing.png)

## Which part of the new reading matters?

An earlier test suggested that a partial refresh could hurt. We used one independently discovered hammer motor, E12, with a 50 Hz robot state, a reset observation and random-phase 0.5 Hz external measurements. For each of 64 new native starts we refreshed different subsets of hammer pose at a single decision, step 102. All other external channels kept the last measurement and the intervention never updated the cache. Offline replay checked the exact packets, common initial movement, proposed versus executed commands, and positive load during a held downward strike. All 896 runs completed without execution errors.

During normal lifting we crossed horizontal position, height and rotation in all eight combinations. The first registered comparison gave a loss of 37.5 percentage points for updating rotation alone relative to updating horizontal position alone (paired 97.5% interval −50 to −25, exact two-sided discordance probability 0.000000119). There were 24 losses, no gains and 40 ties. Holding everything achieved 26/64. All four combinations including current height reached 64/64. Horizontal position alone changed no paired final outcomes. We used 20,000 paired layout draws and a two-comparison Bonferroni adjustment. Only the rotation comparison cleared its 15-point directional margin and significance rule.

## Does the program need the measured lift?

We tried two ways of supplying a height estimate without an extra observation. One uses measured motion and the other uses the mean motion from two earlier development lifts. The reference point is the later of step 90 and the last measurement. During a second condition, the evaluator repeated the previous wrist target starting at step 91 for a randomly assigned three to twelve commands. Finger commands and simulation time continued. This is an artificial control interruption, hidden from both estimators.

With a brief wrist-command interruption, the measured and the mean lift predictors both finished 64/64. The measured predictor was more accurate but finished by the first stroke on 10 starts versus 28 for mean motion. The second registered comparison was measured minus mean motion on the final loaded strike under interruption. There was no discordance, a degenerate paired interval at zero and an exact probability of one. Both methods also passed the sampled 5 mm hand screen on all interrupted layouts. A ceiling cannot exclude differences on harder cases.

| Interrupted lift | Median planning displacement | Complete by 173 commands | Final loaded strike | Mean commands |
|---|---:|---:|---:|---:|
| Hold | 40.0 mm | 5/64 | 43/64 | 558.8 |
| One current pose | 0.0 mm | 32/64 | 64/64 | 210.6 |
| Measured wrist | 10.9 mm | 10/64 | 64/64 | 240.2 |
| Mean wrist motion | 24.9 mm | 28/64 | 64/64 | 222.0 |

The displacement is the difference in the planned wrist endpoint implied by the two poses at the same decision. The reference uses contemporaneous geometry. Small displacement need not maximize success in a nonlinear impact.

## Early completion was hidden by retries

After opening the final scores, we replayed all 896 recorded motion traces. Reaching a nail displacement of at least 39.99 mm by the end of the first planned strike coincided with official completion and a verified loaded strike within 173 commands in every case. This threshold was a timing diagnostic. It did not replace the native goal.

Under interruption the mean-motion rule had 18 earlier completions gained and none lost at this cutoff. Across the complete episodes it saved 18.19 commands on average, finishing sooner on 29 layouts, later on eight and tying on 27. Median paired change was zero. In normal lifting both predictors reached only 9/64 first-strike completions. There the measured rule used 2,079 fewer commands in total. Each of these secondary diagnostics describes this cohort. No hypothesis test was added after inspection.

A possible explanation is a small systematic bias in planned height. An error in the opposite direction can advance contact while worsening a pose metric. Relative timing of the next scheduled observation or the interaction of orientation and height could also matter. Neither motion propagation nor the fixed schedule establishes persistent learning.

## What could refute this explanation?

The first-stroke comparison is exploratory. The primary final-score comparison showed no advantage for measured motion. Both rules were engineered after the motor was frozen. A new protocol tests the mean-motion contrast on independent starts, adds signed height changes to both estimated and freshly measured height and requires the contact screen at the early endpoint. The reviewer question is whether one can defend a shorter completion deadline without increasing simulated overlap or final failure. This motor and decision time differ from the [sampling phase study](dex11_phase.md).

The 896 main trials used 395,425 commands, 4,999 scheduled packets and 512 additional reads. Including the timing reference, pilot, verification and archived replay, the study used 4,775.586 CPU seconds and 4,987 allocated core seconds. No additional model search, paid API use or GPU allocation. Historical inference costs are unknown.

[Fourteen conditions](../tables/dex11_stroke_timing_arms.csv) · [Registered and secondary contrasts](../tables/dex11_stroke_timing_contrasts.csv) · [First approach and stroke](../tables/dex11_stroke_timing_early.csv) · [Paired diagnostics](../tables/dex11_stroke_timing_early_pairs.csv) · [Resource ledger](../tables/dex11_stroke_timing_costs.csv)
