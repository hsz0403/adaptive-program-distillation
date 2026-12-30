# Advisor briefing

## Current review cycle · 30 December 2026

**Primary endpoint** is now matched memory minus a random other device’s memory. The [revised roadmap](ROADMAP.md) retains the 8 January deadline. The original test remains closed.

**[DexJoCo feasibility](reports/study-0004.md).** Official replay succeeded on all eight checks for the two priority tasks. On fresh starts with image retrieval, the mouse scored 12/16 with matched calibration, 13/16 with swapped calibration and 13/16 with reset. Known compensation did not improve on reset. This is a weak transfer target under the tested flexion offset.

**[Source selection](reports/study-0003.md).** Reward-only selection reproduced all 12 archived winners. In fresh pools, minimizing teacher error reduced mean error from 0.01654 to 0.00099 and source reward from 0.28827 to 0.28075. A source-only Codex pilot separates numerical judgments from authored estimators.

### Original study, retained for comparison

**30 December 2026 · Initial simulation study complete · Exploratory evidence**

The main scientific question is whether a frozen program carries **device-specific experience** across goals. The source controller spins a mechanism. The target controller aligns it to a position. Both skills exist before calibration. Only a two-number calibration state crosses the task boundary.

## What the evidence supports

| Decision | Result on independent devices | Interpretation |
|---|---|---|
| Source adaptation | +0.1044 over reset, +0.0093 over swapped memory | Large cold-start gain. Small device-specific gain. |
| Target transfer | +0.0012 over cold start, −0.0018 over swapped memory | No clear benefit from knowing which device produced the history. |
| Teacher contribution | All three matched-label fits trailed their shuffled controls on the target by less than 0.002 | No evidence that correct labels improved transfer. |
| Equal interaction | −0.0240 relative to direct target calibration | The student missed the 0.02 noninferiority margin. |
| Deployment cost | No break-even for the student against direct calibration at the modeled scales | No demonstrated cost advantage at comparable quality. |

**Why exploratory?** The target task recovered only 0.0253 reward with privileged compensation in development. The feasibility requirement was 0.05. The source hypothesis later missed its necessary practical margins as well. We retained difficult devices, all three synthesis batches and the failed screens.

## Review in five minutes

1. [Examine the paired contrasts](RESULTS.md) and [the held-out study](reports/finger.md). There were 48 independent pairs in the main distribution and 16 in extrapolation. The 110,592 test episodes are repeated measurements.
2. [Check the teacher ablation](reports/labels.md). A highly accurate analytic teacher lost most of its estimation precision during compression.
3. [Inspect the cost assumptions](reports/economics.md). The observed incremental API and rented compute charge was $0. The economic curves use hypothetical CPU prices.
4. [Compare the controls](EXPERIMENTS.md). Puck timing mattered, pen-specific search lost to a fixed setting, and a small language model repeated the formatting example.

## Decisions for scientific review

- Should the next primary endpoint be the gain over swapped memory, with cold start as a secondary diagnostic?
- Should candidate selection require fidelity as well as source reward? What minimum useful improvement should a target controller allow before another held-out test?
- Does direct calibration need a matched estimator family in addition to the strongest available target baseline?

[Proposed experiments](ROADMAP.md) · [Methods and limits](FINDINGS.md) · [Milestones](RESEARCH_LOG.md) · [Compute ledger](COSTS.md)

## Subsequent evidence

- 2026-12-30 · [How much depends on exact sensor readings?](reports/study-0009.md) · The no-label winner’s gain MAE rose to 0.0239 at the highest noise level. The corrupted-label winner had the lowest error there.
- 2026-12-30 · [DexJoCo · Finger delay on unseen starts across six tasks](reports/study-0008.md) · Correct lag lost 18.75 percentage points against swapped lag on mouse. Folding glasses gained 31.25 points in a secondary screen.
- 2026-12-30 · [Can a source-only model discover calibration without labels?](reports/study-0007.md) · The no-label program transferred with match effect +0.0461 [+0.0095, +0.0783]. Correct labels added no clear benefit.
- 2026-12-30 · [What survives selection on independent devices?](reports/study-0006.md) · In fresh pools, fidelity-only minus reward-only increased turn reward by +0.0125 [+0.0068, +0.0186] and changed the matching effect by +0.0073 [-0.0063, +0.0203].
- 2026-12-30 · [DexJoCo · Can lag be calibrated across tasks?](reports/study-0005.md) · Matched versus swapped preview recovered 0.375 on tongs and 0.125 on mouse. The mouse interval included zero.
- 2026-12-30 · [DexJoCo 1 v1.1 · From tongs to mouse clicks](reports/study-0004.md) · On 16 new mouse starts, matched memory scored 12/16 and swapped memory 13/16. Known calibration did not improve on reset.
- 2026-12-30 · [What does reward-only selection discard?](reports/study-0003.md) · Fidelity-only selection reduced teacher error in both pools. Source reward also fell in both.
- 2026-12-30 · [How often does reuse hurt a device?](reports/study-0002.md) · The student lost over 0.05 target reward against direct calibration on 27.1% [17.7%, 36.5%] of devices.
- 2026-12-30 · [What survives a memory swap?](reports/study-0001.md) · On the primary turn task, the difference in matching effects between classical identification and the student was +0.0286 [+0.0148, +0.0437].
