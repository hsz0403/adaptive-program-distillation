# What survives program distillation?

## [Adaptive heuristic learning](reports/adaptive_hl.md)

**New primary study.** All 17 earlier controllers remain frozen. We screened 28 physical settings on development starts. On 16 new development devices, mean Spin reward fell from 0.937 to 0.132 with encoder shifts and returned to 0.937 with informed correction. Tongs success fell from 87.5% to 15.6% with shifted joint targets and recovered to 84.4%. These are feasibility checks. [Full screen](tables/ahl_shifts.csv).

**Pilot Tongs** (1 × 4). Correct memory scored 0.000 after ten episodes. Gains over reset, swapped and robust were 0.000 [0.000, 0.000], 0.000 [0.000, 0.000], 0.000 [0.000, 0.000], respectively.

**Pilot Spin** (1 × 4). Correct memory scored 0.742 after ten episodes. Gains over reset, swapped and robust were 0.055 [0.043, 0.066], 0.710 [0.604, 0.817], 0.055 [0.043, 0.066], respectively.


[Advisor briefing](STATUS.md) · [Initial results](RESULTS.md) · [Scientific review](FINDINGS.md)

**Revised 30 December 2026 · Draft deadline 8 January 2027**

The original Finger evaluation is closed. Its weak target sensitivity and failed screens remain part of the record. Evaluate new programs on independent simulated devices. No paid inference or cloud rental is authorized.

| Window | Work and decision |
|---|---|
| First 24 hours | Screen DexJoCo 1 v1.1 on MuJoCo. Start with tongs and mouse, check four alternative tasks. Distinguish replay, recovery with known calibration and performance on new starts. Stop the initial investigation within one day. |
| 30–31 December | Re-score existing pools under six fixed rules. Repeat on fresh pools with identical budgets within each comparison. Freeze before independent evaluation. |
| 30 December–1 January | Run a source-only Codex pilot. Separate direct numerical judgments, an authored estimator and independent program writers with no labels, aligned, shuffled or corrupted labels. Record unavailable usage as unknown. |
| 1–3 January | Estimate same-device minus random-device reward as the primary endpoint. Include nearest, middle and farthest devices, population mean, reset, tuned fixed and classical identification. Report losses as well as gains. |
| 4–6 January | Assess novelty against program extraction, system identification, latent adaptation and policy transfer. Revisit cost at comparable quality. Allocate larger studies only if the target has credible recoverable loss. |
| 7–8 January | Audit experiments, uncertainty and resource ledgers. Assemble a private manuscript with complete ablations, including failed screens. |

## Decisions after the first screens

- The [64-device replication](reports/study-0010.md) did not support scaling mouse or glasses with current image retrieval and command preview. The initial DexJoCo window is closed. Any new control work starts on development scenes.
- [Six-rule evaluation](reports/study-0006.md) found a difference in target reward with an uncertain change in the matching advantage. The original Finger benchmark stays exploratory. No further large Finger run is scheduled.
- The [Codex pilot](reports/study-0007.md) motivates multiple independent writers per arm and a common estimator family. [Sensor sensitivity](reports/study-0009.md) and observability are next. The [literature assessment](FINDINGS.md) narrows the claim to evaluation of retained information.
- Preserve 8 January for a private draft. Include the original negative findings, the failed replication, a quality-matched cost analysis and explicit uncertainty about model usage.

## Questions for review

- Does the correct state improve on a population estimate, or does an incompatible state merely cause damage?
- Can a source reward tie hide information loss? Compare fidelity alone, simple and complexity-penalized mixtures, a fidelity constraint and a Pareto rule with reward alone.
- Is at least 0.05 normalized target reward recoverable? A replay effect alone cannot justify an autonomous policy claim.

## Parallel study of controller discovery

The [from-scratch pilot](reports/from_scratch_hl.md) is separate from the closed calibration experiments. All 15 submissions remain frozen. Before 3 January, prioritize pen evaluation repeatability and agreement between the official score and visible revolutions. Retain the original score. Predeclare any additional physical criterion before a new discovery round. For tongs, measure whether failures come from loss of contact, insufficient cycles or maintaining lift. Compare new independent sessions at matched interaction and time limits before claiming a task is easier to learn. The manuscript deadline remains 8 January 2027.
