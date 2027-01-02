# Advisor briefing

## [Heuristic Learning research briefing](reports/dex11_overview.md)

January 2, 2027 at 06:14 UTC. **Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation**

**Verified engineering results.** Two changes to a frozen tablet controller increased audited completion from 29/160 to 118/160 under pose errors. The paired gain was 55.6 percentage points (95% interval 47.5 to 63.1). All 160 revised runs passed the official test, but 42 failed continuous left-hand support.

On a custom Hanoi test, the same program passed all 156 legal manipulation checks with mass changes alone or sensor bias alone. With both changes together it passed 151/156. The 3.2-point drop fell short of the registered ten-point threshold.

**Scope.** These are engineering follow-ups to previously discovered Heuristic Learning programs. The intervals cover new starts conditional on one controller family per task. No deployment-time code revision or persistent learning occurred.

**In progress.** Work continues on independent observer discovery, sparse sensing, visual hammer control and a tablet timing control. A renderer check reproduced all 12 original images on the original processor. Exact cross-processor pixel reproduction remains unresolved. The next test will ask whether a frozen assembly observer transfers to other motors.

[Bimanual tests](reports/dex11_contact.md) · [Delayed lift](reports/dex11_lift.md) · [Discovery](reports/dex11_continuation.md) · [HL questions](reports/dex11_hl.md) · [Costs](COSTS.md)

[Research questions](reports/dex11_hl.md) | [Task matrix](tables/dex11_main_results.csv) | [Earlier briefings](reports/dex11_dashboard_history.md)
