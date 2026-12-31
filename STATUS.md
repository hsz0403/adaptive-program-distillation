# Advisor briefing

## [Adaptive HL research campaign](reports/campaign_24h.md) · December 31, 2026

**New operational result.** Six independent clean-task programs all beat swapped memory while losing to reset under both drift and switching. Their states stopped changing after one episode. See [paired controls, costs and limitations](reports/continual_adaptation.md) and [individual results](tables/x24_online_summary.csv).

**Prospective replication passed.** On 256 unseen devices, one support episode added 16.76 rewarded Spin actions in the first 100 [15.86, 17.66]. Both co-primary tests passed. Early actions accounted for 84.3% of the net gain. One of five programs lost reward by the final deadline. A second implementation verified the estimates. [Protocol and outcomes](reports/startup_memory.md) · [Decisions](tables/x24_startup_primary.csv)

![Paired startup benefit and work rates including setup](figures/x24_startup.png)

**Why the qualification matters.** This is a result about initial calibration. The first three new adaptive Spin policies stopped updating after one support. A tongs module scored 11/12 at reset and 11/12 with correct memory. A new probe diagnosis found 29 large errors on 512 nominal starts and none for two alternatives. [Motor evidence](reports/modular_adaptation.md) · [Calibration failures](reports/continual_adaptation.md)

**Now running.** Three independent hour-budget searches began on Spin and tongs. [Discovery accounting](reports/hl_scaling.md) distinguishes available budget from completed work. Next are hidden change schedules, a stronger classical comparison and independent replications. [Scientific review](reports/scientific_review.md) · [Literature](reports/literature_review.md) · [Costs](reports/economic_analysis.md)

**Two new mechanism checks.** Under gradual drift a classical tracker scored .901 versus .517 with a frozen first estimate. On return to a previous regime the tracker briefly lost nearly all reward. The calibration probes themselves earned almost no useful work. [All change controls](reports/continual_adaptation.md)

The one Spin program with a net loss remained worse even with perfect sensor correction. Restoring part of its initial motion removed the loss in a movement grid. A prospective 256-device test now attributes 46.96 steps of benefit to preparation relative to equal waiting, but only 12.48 versus immediate warm operation. It recovered cold performance. [Mechanism and protocol](reports/startup_memory.md)

**Renewal follow-up.** Periodic recalibration recovered much of the lost work. Its advantage over reset was small and sensitive to the discovery sampled. [Inspect the change and return](reports/continual_adaptation.md). A separate changing-environment development simulator passed parity checks. Tongs work now tests whether tiny state changes merely flip contact outcomes.

**Locked next questions.** See the [paired timing intervention](reports/continual_adaptation.md) and [stationary discovery comparison](reports/modular_adaptation.md). These protocols precede independent draws. The three long searches have crossed their 30-minute checkpoints. Final duration, availability and competence remain to be evaluated separately.

**Tongs counterexample.** In [a new development study](reports/modular_adaptation.md), one program more than halved its calibration error but dropped from 28/48 to 22/48 successes. Both programs were sensitive to a one-microradian memory change. A separate precision audit is underway. The 128-device prospective switch test has been submitted. The first four [numerical branches](tables/x24_numeric.csv) have been independently reconstructed.

**Reproduction and search.** All 384 tongs replays matched. Rounding changed outcomes on its own. [Precision evidence](reports/modular_adaptation.md) · [First compute comparison](reports/hl_scaling.md). The one-path pilots favored unrestricted standalone continuation, but the tongs success advantage persisted after swapping memory. No scaling law or independent adaptation conclusion is warranted.


## [Adaptive heuristic learning](reports/adaptive_hl.md)

**Spin shows a small one-time benefit.** Relative to reset, reward rose by 0.019 after one episode and stayed there. The robust fixed comparison is inconclusive. Swapping states is highly damaging, which explains most of the much larger matched-versus-swapped difference. The effect-size gate for Turn was missed. An exploratory [timing analysis](figures/ahl_timing.png) locates most of the benefit in the first 100 actions.

**Tongs remains unresolved.** Success rose from 15.9% with reset to 19.4% with correct memory. The paired interval includes no benefit. Classical calibration with a stronger historical controller achieved 75.0%. The newly generated controllers also struggled without offsets. Neither task qualified for a transfer test. [Main adaptation curves](figures/ahl_full.png).

**New primary study.** All 17 earlier controllers remain frozen. We screened 28 physical settings on development starts. On 16 new development devices, mean Spin reward fell from 0.937 to 0.132 with encoder shifts and returned to 0.937 with informed correction. Tongs success fell from 87.5% to 15.6% with shifted joint targets and recovered to 84.4%. These are feasibility checks. [Full screen](tables/ahl_shifts.csv).

**Main Spin** (5 × 64). Correct memory scored 0.900 after ten episodes. Gains over reset, swapped and robust were 0.019 [0.001, 0.038], 0.766 [0.672, 0.856], 0.015 [-0.004, 0.036], respectively.

**Main Tongs** (5 × 64). Correct memory scored 0.194 after ten episodes. Gains over reset, swapped and robust were 0.034 [-0.031, 0.097], 0.113 [0.022, 0.234], 0.025 [0.000, 0.066], respectively.

**Discovery complete.** Five independent Codex sessions per task produced ten adaptive and ten robust programs. Both device banks were drawn after the respective program locks. [Discovery costs](tables/ahl_discovery.csv).


## [From-scratch heuristic learning](reports/from_scratch_hl.md)

First study, 15 programs tested. Follow-up, 2 additional programs tested. [Development curves](tables/hl_learning.csv). The original calibration track remains separate.

Three fresh contexts per task produced 15 executable policies. On shared unseen starts, Spin averaged **0.876** reward and Turn Easy **0.918**. The native DexJoCo checks passed **26/48** times for tongs and **47/48** for mouse. These are nominal control results. They leave cross-device adaptation open.

**The pen metric warrants review.** One program passed the published numerical rule on 100 of 1,024 releases. None of those trajectories completed a full horizontal turn of the pen axis at the sampled rate. An additional 5 ms replay found the same discrepancy and substantial variation in which releases passed. [See the aggregate diagnostic](figures/pen_winding.png) and [test intervals](tables/hl_test.csv).

**Additional replication.** Spin A4 achieved 0.932 mean score and passed 64/64. Its paired gain over exchanging actions was 0.931 [0.922, 0.939]. Tongs D4 achieved 0.906 mean score and passed 58/64. Its paired gain over exchanging actions was 0.469 [0.297, 0.625]. [Comparison figure](figures/hl_playback.png). On the published CPU check the three frozen pen programs passed 0, 12 and 0 of 128 releases. None of the 12 passing trajectories spanned a complete horizontal turn at 5 ms resolution. The extra runs stay separate from the first blind tests.


## What survives program distillation?

**30 December 2026 · Independent follow-ups · Draft due 8 January 2027**

The primary endpoint is reward with the correct device’s state minus reward with another device’s state. All student updates run locally without model calls. Two follow-ups used separate samples of 60 new devices each. The original test remains closed.

![Matched versus swapped memory across programs and donor distances](figures/matching.png)

| Advisor question | Current evidence | Decision |
|---|---|---|
| Does fidelity help? | [Source selection](reports/study-0003.md) reproduced all 12 archived winners. On [new devices](reports/study-0006.md) fidelity-only versus reward-only in fresh pools changed spin by −0.0040 and turn by +0.0125. The change in the turn matching effect was +0.0073 [−0.0063, +0.0203]. | Higher average target reward is plausible. Improved device specificity is unresolved. |
| Did the model need a teacher? | The [no-label Codex writer](reports/study-0007.md) recovered the clean dynamics. Its turn matching effect was +0.0461 [+0.0095, +0.0783]. Aligned, shuffled and corrupted conditions were similar. [Sensor noise](reports/study-0009.md) changed estimator rankings. | Keep numerical judgments separate from model-authored estimators. One writer per arm cannot isolate label effects. |
| Is DexJoCo a better test? | [Official replay and offset screen](reports/study-0004.md) passed eight replay checks. [Delay on restored scenes](reports/study-0005.md) and [delay on fresh starts](reports/study-0008.md) gave different answers. Correct lag hurt mouse clicks on the first new scenes. | [Independent replication](reports/study-0010.md) on 64 fresh devices found −7.81 percentage points on mouse and −1.56 on glasses versus swaps. Both intervals include zero. Pause scaling. |

**Read next** · [Literature and novelty assessment](FINDINGS.md) · [Revised roadmap](ROADMAP.md) · [Costs](COSTS.md) · [All results](RESULTS.md) · [DexJoCo table](tables/dexjoco.csv)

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

- 2026-12-30 · [DexJoCo · Independent replication on mouse and glasses](reports/study-0010.md) · The glasses advantage did not replicate. Matching changed success by −1.56 percentage points on glasses and −7.81 points on mouse. Both intervals include zero.
- 2026-12-30 · [How much depends on exact sensor readings?](reports/study-0009.md) · The no-label winner’s gain MAE rose to 0.0239 at the highest noise level. The corrupted-label winner had the lowest error there.
- 2026-12-30 · [DexJoCo · Finger delay on unseen starts across six tasks](reports/study-0008.md) · Correct lag lost 18.75 percentage points against swapped lag on mouse. Folding glasses gained 31.25 points in a secondary screen.
- 2026-12-30 · [Can a source-only model discover calibration without labels?](reports/study-0007.md) · The no-label program transferred with match effect +0.0461 [+0.0095, +0.0783]. Correct labels added no clear benefit.
- 2026-12-30 · [What survives selection on independent devices?](reports/study-0006.md) · In fresh pools, fidelity-only minus reward-only increased turn reward by +0.0125 [+0.0068, +0.0186] and changed the matching effect by +0.0073 [-0.0063, +0.0203].
- 2026-12-30 · [DexJoCo · Can lag be calibrated across tasks?](reports/study-0005.md) · Matched versus swapped preview recovered 0.375 on tongs and 0.125 on mouse. The mouse interval included zero.
- 2026-12-30 · [DexJoCo 1 v1.1 · From tongs to mouse clicks](reports/study-0004.md) · On 16 new mouse starts, matched memory scored 12/16 and swapped memory 13/16. Known calibration did not improve on reset.
- 2026-12-30 · [What does reward-only selection discard?](reports/study-0003.md) · Fidelity-only selection reduced teacher error in both pools. Source reward also fell in both.
- 2026-12-30 · [How often does reuse hurt a device?](reports/study-0002.md) · The student lost over 0.05 target reward against direct calibration on 27.1% [17.7%, 36.5%] of devices.
- 2026-12-30 · [What survives a memory swap?](reports/study-0001.md) · On the primary turn task, the difference in matching effects between classical identification and the student was +0.0286 [+0.0148, +0.0437].
