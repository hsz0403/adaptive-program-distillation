# Advisor briefing

## [Heuristic Learning research briefing](reports/dex11_overview.md)

January 2, 2027 at 06:02 UTC. **Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation**

**New verified evidence.** On 50 fresh hammer layouts, triggering pose prediction from measured motion and starting it on a fixed clock both gave 150/150 loaded strikes across three wrist delays. No layout favored either rule. A trigger changed many actions without improving completion.

With stale poses alone, the primary motor improved from 23/50 without delay to 50/50 at each delay. Slowing the lift reduced the median error in the estimated striking face from 53.2 to 11.8 mm at the two longest delays. This is an exploratory explanation.

**Development only.** One calibrated RGB frame gave 0/12 loaded strikes with each of two estimators. Adding one exact hammer pose during lift gave 12/12. This diagnostic used privileged information. All trials failed a separate hand-overlap screen.

**In progress.** Independent searches, held-out assembly channel tests and cross-task calibration costs are in progress. We are checking a renderer mismatch and a floating-point accounting failure in the early stopping study. Neither is counted as an experimental failure by the robot.

[Lift and sensing](reports/dex11_lift.md) · [Discovery comparison](reports/dex11_continuation.md) · [HL questions](reports/dex11_hl.md) · [Costs](COSTS.md)

[Research questions](reports/dex11_hl.md) | [Task matrix](tables/dex11_main_results.csv) | [Earlier briefings](reports/dex11_dashboard_history.md)
