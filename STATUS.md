# Advisor briefing

## Current review cycle · 30 December 2026

**Primary endpoint** is now matched memory minus a random other device’s memory. The [revised roadmap](ROADMAP.md) retains the 8 January deadline. The original test remains closed.

**DexJoCo feasibility.** A separate MuJoCo 3.4 environment is installed for DexJoCo 1 v1.1. We retrieved action data and replay initialization for 100 demonstrations in each of six tasks. Tongs and mouse share a 23-component command with 16 finger positions. The first official demonstration succeeded without rendering on both tasks. A single replay says little about robustness or autonomous control. A paired recovery screen is underway.

**Selection and generation.** Reward-only re-scoring reproduced all 12 archived winners. A source-only Codex pilot separates numerical judgments from authored estimators.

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

- 2026-12-30 · [What does reward-only selection discard?](reports/study-0003.md) · Fidelity-only selection reduced teacher error in both pools. Source reward also fell in both.
- 2026-12-30 · [How often does reuse hurt a device?](reports/study-0002.md) · The student lost over 0.05 target reward against direct calibration on 27.1% [17.7%, 36.5%] of devices.
- 2026-12-30 · [What survives a memory swap?](reports/study-0001.md) · On the primary turn task, the difference in matching effects between classical identification and the student was +0.0286 [+0.0148, +0.0437].
