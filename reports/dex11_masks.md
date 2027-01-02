# Does the hammer need a live measurement or a predictable lift?

January 2, 2027 UTC · Heuristic Learning · RQ2 · Development and mechanism checks

In a four-layout hammer pilot, updating height alone at the planning step gave four loaded strikes. Updating orientation alone gave none. Horizontal position alone preserved the single stale-pose success. A prediction based on an average of two previous lifts matched the measured wrist predictor on every outcome, even during wrist interruptions. The experiment has not established an advantage for live wrist feedback over this fixed control.

![One-step measurement combinations and the effect of a wrist interruption](../figures/dex11_interruption.png)

## Which comparison is new?

The [earlier 64-layout experiment](dex11_selective_feedback.md) already showed that temporarily interrupting the lift could help a stale estimate. It also showed a loss when refreshing everything except height. Which of the other fields caused that loss? And can an average motion history substitute for live wrist feedback? This new pilot tests the separate contributions of horizontal position, height and rotation in all eight combinations. Two other methods predict height from a measured or a previously averaged wrist displacement. The latter uses two development lifts. All arms use the same frozen hammer motor and continue to receive robot measurements at 50 Hz.

Use native physics, one initial external measurement and a periodic 0.5 Hz packet with a randomized phase. Change only the hammer estimate for the plan at command 102. Normal and interrupted lifts share each layout and phase. During an interruption the wrist command from step 90 is repeated for a hidden duration sampled uniformly from 3 to 12 steps. Finger motion remains under program control. The four sampled durations happened to fall between 9 and 12 steps. Only stale, full pose, measured wrist and mean motion are tested during interruptions.

## Results

| Information at planning | Normal loaded | Interrupted loaded | Median plan displacement, normal | Median plan displacement, interrupted |
| --- | ---: | ---: | ---: | ---: |
| Stale | 1/4 | 4/4 | 53.8 mm | 27.3 mm |
| Horizontal alone | 1/4 | — | 52.7 mm | — |
| Orientation alone | 0/4 | — | 53.5 mm | — |
| Height alone | 4/4 | — | 22.6 mm | — |
| Full pose | 4/4 | 4/4 | 0.0 mm | 0.0 mm |
| Measured wrist | 4/4 | 4/4 | 24.9 mm | 22.3 mm |
| Mean motion | 4/4 | 4/4 | 26.2 mm | 35.7 mm |

The full factorial table includes the other three combinations. Every combination containing current height passed every start. The orientation-only difference from horizontal-only comes from a single layout. The median absolute stale height error fell from 52.8 to 13.2 mm during interruptions. It fell on every layout. Slowing the wrist kept the physical tool closer to the previous measurement. A changing lift can also change the actual strike, so the four cases cannot isolate a causal mediation effect.

The evaluator independently calculated the displacement of a wrist-to-tool vector expressed in the tool frame relative to the plan with an exact pose. Its magnitude is invariant to rotation into the fixed goal frame. The measured wrist predictor had less median displacement than the historical predictor under interruption, but this difference never separated successes. It is a planning diagnostic. It is insufficient evidence of better control. Neither predictor requested an extra external measurement.

All 56 native outcomes agreed with the substep check for a loaded strike and the additional 5 mm sampled hand-overlap screen. The evaluator checked the descending held tool, loaded face contact and nail displacement, along with the input stream and common motion prefix. We preserved every run. For orientation alone versus a complete pose, marginal 95% Wilson intervals are 0 to 49% for 0/4 and 51 to 100% for 4/4. The many conditions share four layouts.

## Scientific decision

These four layouts serve as development evidence. A separate 64-layout test was locked on audit integrity before pilot success counts were opened. Two comparisons were registered. First, does a rotation update cost more successes than refreshing horizontal position? Second, does measuring wrist motion improve on a fixed estimate during a randomized interruption? Each test requires at least a 15-point difference in the specified direction, a paired 97.5% interval excluding zero and a two-sided exact discordance probability below 0.025. The pilot does not answer either question. If the calendar performs well, should a larger variation in lift speed be tested only after demonstrating that it remains physically feasible? Any such stress test would be a separate study.

The pilot used 56 episodes and 24,664 commands. Computing a mean from archived paths, simulation and verification cost 382.03 CPU seconds and 404 allocated core seconds. Six allocations accrued 365 seconds of eligible queue time in total. No additional GPU or paid model use. Earlier motor and example collection costs are excluded. Model usage remains unknown.

[All conditions](../tables/dex11_mask_pilot.csv) · [Matched differences](../tables/dex11_mask_pair.csv) · [Cost](../tables/dex11_mask_compute.csv)

The table labels xy, z and q refer to horizontal position, height and rotation. Infer and clock identify measured wrist and mean motion. Packets counts the periodic stream and extra counts an additional measurement at the planning step. The suffix med denotes a median across layouts. Signed height error is estimated minus current height.
