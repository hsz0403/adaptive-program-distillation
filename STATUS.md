# Advisor briefing

## [Adaptive HL campaign](reports/campaign_24h.md) · December 31, 2026

**Latest mechanism test.** A matched experiment on 48 development devices found that a job can end before two selected controllers replace a stale record. In a separate one-path comparison, tuning a later program structure helped but did little better than keeping it unchanged. [Next-job figure](figures/x24_interrupted.png) · [Short-deadline protocol](reports/startup_memory.md) · [Numerical branches](reports/hl_scaling.md)

**Latest development result.** Shorter jobs increased the mean benefit of memory over reset on 24 new devices. Clearing memory every five jobs performed similarly to keeping all history. Two programs sometimes stayed below 20% reward for ten jobs after a change. [Chart](figures/x24_depth.png) · [Evidence and new handoff protocol](reports/continual_adaptation.md) · [Updated novelty review](reports/literature_review.md)

**Latest discovery audit.** The first-minute audit covers 40 independent searches. In 13, most simulator commands completed after the selected submission. The continual comparison has been submitted and the two new history checks are separate diagnostics. [Timing figure](figures/x24_first_minute.png) · [Evidence and caveats](reports/hl_scaling.md)

**Continual adaptation.** The 128-device evaluation was submitted after public verification of the protocol. The first review of independent support-length checks passed. [Sample size, resource estimates and commitments](reports/continual_adaptation.md)

**New independent result.** On 256 unseen Spin devices, every one of 15 adaptive programs wrote a record after the first support. None changed that record over 34,560 further update opportunities. From-scratch programs gained .026 over reset but .715 over exchange. Wrong-device records account for most of that gap. None of the three method groups cleared the preset transfer threshold. [Results and limitations](reports/modular_adaptation.md) · [All comparisons](tables/x24_main_a_contrasts.csv) · [Economics](reports/economic_analysis.md)

![Reward gain and mismatch cost](figures/x24_stationary_spin.png)

**When conditions change.** On 128 different devices, six stationary discoveries beat swapped memory by .359 [.315, .401] yet lost .290 [.269, .312] to reset after remount and return. [Independent test](reports/continual_adaptation.md) · [Time course](figures/x24_memory_timing.png)

**New sensor test.** A correction that gained 35.5 and 34.3 percentage points under an abrupt angle shift gained just 0.8 and approximately 0 when speed readings shared the error. Both new drift corrections harmed unchanging devices. [Results and caveats](reports/continual_adaptation.md) · [Figure](figures/x24_sensor_coupling.png)

**Where memory helps.** On stationary devices a separate prospective replication found +16.76 rewarded actions in the first 100 [15.86, 17.66]. Early actions explained 84.3% of the net gain. Restoring the initial movement helped one program. Direction mattered even at matched command magnitude. [Startup replication](reports/startup_memory.md)

**Where motor control fails.** The same tongs program succeeded on 17 of 24 middle-height starts and none at either extreme. The two extremes produced different failures. All 384 earlier precision replays agreed, but small changes in numerical precision flipped outcomes. [Tongs diagnosis](reports/modular_adaptation.md)

**In progress.** The 128-device tongs experiment is running. All 15 changing-device searches have submitted programs. We will compare their online work with reset and freezing after one episode. An informed two-motor choice helped more at 50 actions than at 1,000 in a new development study. The cost of identifying a motor remains open. [Prospective tests](reports/continual_adaptation.md) · [Search budgets](reports/hl_scaling.md) · [Transfer decision](reports/transfer_followup.md)

**Budget correction.** A replay found that one five-minute fixed Spin search exceeded its command limit. Earlier averages containing that program have unequal search budgets. The four main remount contrasts exclude it. On 64 new devices the eligible version was slightly stronger on average. Replay checks now cover all 988 successful requests across both tasks. Both corrections were on Spin. [Reconciliation and limitations](reports/economic_analysis.md) · [Counts](tables/x24_counter_corrections.csv)

**Tongs mechanism.** [Observation interventions](reports/modular_adaptation.md) show that early readings let one program replace its prior calibration. At a sustained 40 ms packet delay this program succeeded on 7 of 16 starts both with and without memory. The startup hold yielded a larger difference with substantial uncertainty.

**For review.** Does a memory method need to beat both per-episode reset and a strong fixed feedback controller to justify deployment? How representative is a sudden remount? [Scientific review](reports/scientific_review.md) · [Literature](reports/literature_review.md) · [Costs](reports/economic_analysis.md)


**Latest stress test.** A memory-based motor selector helped when devices could be exactly nominal. With continuously varying gain it lost to a single fixed motor. In a separate 32-device check, a gain shift of ten parts per million reduced the number of devices with an estimate after 50 actions from 32 to zero for one frozen program. A follow-up on 64 devices located the jump between actions 65 and 66. We have specified a separate study of five new searches per contract. [Diagnostic figure](figures/x24_gain_resolution.png) · [Controls](reports/startup_memory.md)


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
