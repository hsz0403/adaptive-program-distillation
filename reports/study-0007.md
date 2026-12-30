# Can a source-only model discover calibration without labels?

[Advisor briefing](../STATUS.md) · Exploratory evidence

## Question and motivation

Can an offline coding model infer a device calibration from source experience? Does a numerical teacher improve this ability?

**Hypothesis.** A writer given aligned teacher predictions should preserve more useful device information than writers given no labels, shuffled predictions or noisy predictions.

## Design and comparison groups

Five independent Codex contexts, identified as based on GPT-6. Exact snapshot, model-side token counts, compute and internal charges were unavailable. The teacher inspected descriptive motion summaries and manually supplied 32 numerical pairs before writing a separate analytic estimator. Four writers each received the same ten nominal episodes and 16 anonymous devices with five spin histories each, with 96 public samples per history. They received no reference solution, target information, hidden physics or prior results. All designed three open-ended programs. They used local tools and nominal data fitting. Selection used the highest mean spin reward on eight source validation devices with six matched starts each. There were no post-test revisions.

The four treatments were no labels, aligned direct judgments, a cyclic shift by seven devices and independent signed errors of 0.12 per coordinate clipped to the output range. The authored estimator is a separate control. SI is the original classical identification baseline. Compare reset, tuned fixed, training mean, swapped states, true gains and five episodes of direct target calibration.

**Sample and metrics.** 12 of 12 proposals and one separate authored estimator passed isolated validation. Freeze preceded an independent draw of 60 devices in ten groups of six. Four paired starts per task and device. The primary contrast is matched versus random other in the same group. The other grades use donor ranks 1, 3 and 5 of five. Report mean per-step rewards and paired percentile intervals from 5,000 group resamples.

## Results and uncertainty

### Separating the numerical teacher from the programs

On eight source devices withheld from the writers, direct numerical judgments had physical gain MAE +0.0288 [+0.0211, +0.0357]. A constant 0.85 had +0.0780 [+0.0554, +0.1027]. The separately authored analytic estimator had MAE below 1e−12. Intervals here resample eight devices 5,000 times. The teacher saw their anonymous histories when making the 32 judgments. The simulator values were unavailable. This is a source diagnostic.

| Method | Validation spin per proposal | MAE to direct judgments on source | Gain MAE on new devices | Bytes | Median / p95 update µs |
|---|---|---:|---:|---:|---:|
| unlabeled | 0.27538 · 0.27538 · 0.27610 | +0.0288 [+0.0211, +0.0357] | 1.33e-16 | 3492 | 6182 / 8878 |
| aligned | 0.27608 · 0.27633 · 0.27619 | +0.0288 [+0.0211, +0.0357] | 3.17e-16 | 2448 | 2354 / 2692 |
| shuffled | 0.27617 · 0.27542 · 0.27823 | +0.0288 [+0.0211, +0.0357] | 6.66e-08 | 14378 | 14625 / 16908 |
| corrupted | 0.27613 · 0.27587 · 0.28013 | +0.0288 [+0.0211, +0.0357] | 3.29e-06 | 15230 | 10848 / 14759 |
| authored | 0.27610 | +0.0288 [+0.0211, +0.0357] | 2.11e-16 | 1783 | 469 / 543 |
| si | Existing control | +0.0282 [+0.0204, +0.0350] | 0.00122 | 1096 | 822 / 920 |

### Independent device evaluation

| Method | Spin | Turn | Turn match − random [95%] | Turn match − training mean | Turn match − direct target | Loss vs reset > 0.05 |
|---|---:|---:|---:|---:|---:|---:|
| unlabeled | 0.2863 | 0.3665 | +0.0461 [+0.0095, +0.0783] | +0.0593 [+0.0338, +0.0837] | -0.0041 [-0.0131, +0.0010] | +0.0500 [+0.0000, +0.1000] |
| aligned | 0.2863 | 0.3665 | +0.0461 [+0.0095, +0.0783] | +0.0593 [+0.0338, +0.0837] | -0.0041 [-0.0131, +0.0010] | +0.0500 [+0.0000, +0.1000] |
| shuffled | 0.2864 | 0.3671 | +0.0469 [+0.0104, +0.0790] | +0.0602 [+0.0347, +0.0847] | -0.0036 [-0.0121, +0.0014] | +0.0500 [+0.0000, +0.1000] |
| corrupted | 0.2865 | 0.3664 | +0.0464 [+0.0097, +0.0788] | +0.0586 [+0.0333, +0.0825] | -0.0043 [-0.0131, +0.0011] | +0.0500 [+0.0000, +0.1000] |
| authored | 0.2863 | 0.3665 | +0.0461 [+0.0095, +0.0783] | +0.0593 [+0.0338, +0.0837] | -0.0041 [-0.0131, +0.0010] | +0.0500 [+0.0000, +0.1000] |
| si | 0.2850 | 0.3667 | +0.0475 [+0.0117, +0.0798] | +0.0597 [+0.0349, +0.0826] | -0.0040 [-0.0130, +0.0017] | +0.0333 [+0.0000, +0.0833] |

Spin mean reward was reset +0.1225 [+0.0980, +0.1457], fixed +0.2414 [+0.2296, +0.2538], truth +0.2863 [+0.2850, +0.2875].

Turn mean reward was reset +0.2994 [+0.2641, +0.3366], fixed +0.2994 [+0.2641, +0.3366], truth +0.3665 [+0.3269, +0.4217], direct +0.3707 [+0.3295, +0.4244].

The change in the turn match effect from adding aligned labels to direct synthesis was -0.0000 [-0.0000, +0.0000]. The shifted-label writer slightly exceeded the unlabeled writer in mean turn reward by +0.0005 [+0.0001, +0.0011]. This difference is tiny and confounded with the writer.

[All graded swaps, risks and paired differences](../tables/model_transfer.csv). In the CSV, d is own minus comparator, risk is the fraction losing over 0.05, pop denotes a fixed training mean, and paired change uses the unlabeled winner as reference. SI error is relative to the legacy analytical identifier. Timings exclude interpreter startup.

## Compute and API costs

17,416 distinct simulated episodes including support, each 20 simulated seconds. Measured 213.31 simulation CPU seconds, 6.50 isolated extraction CPU seconds and 0.14 analysis CPU seconds. No fallback, deployment inference or incremental paid API and cloud charges. Setup and scheduling overhead are excluded. Validation and the separate source audit added 12.80 instrumented CPU seconds including 624 validation episodes. Codex used the existing session. No separately billed API calls were made.

## Interpretation and limitations

The no-label program transferred with match effect +0.0461 [+0.0095, +0.0783]. Correct labels added no clear benefit. The writers independently recovered a two-step motion relationship. Their programs relied on measured dynamics, often restricting teacher influence to initialization or fallback. This is evidence of algorithm discovery under clean observations. The very small errors are consistent with numerical inversion of a deterministic simulator.

**Negative results and caveats.** The direct numerical teacher was much less accurate than the authored estimator. Providing a label does not force its use. One independent writer per condition confounds writer and label treatment. Near-identical gain estimates can yield different trajectories through contact. No robustness or physical robot claim follows. Token parity and economic break-even are unknown.

## Next experiment

Stress the frozen programs with sensor noise, then replicate with multiple writers per arm and an explicit intervention on use of labels.

**For scientific review.** Which accuracy regime requires supervision? Should a benefit from numerical guidance be required for the term distillation?
