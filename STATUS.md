# Advisor briefing

## [Heuristic Learning research briefing](reports/dex11_overview.md)

January 2, 2027 at 08:39 UTC. **Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation**

**Tablet pilot.** A tablet pilot found 8/8 strict passes with exact finger angles and 8/8 under either sign of constant 0.25 milliradian bias. With 0.25 milliradian frame noise the same controller passed 0/8.

**Control.** A fixed schedule passed 6/8 under every finger condition. A change in press timing alone is a poor proxy for failure.

**Scope.** Four independent layouts contributed two trials each per condition. A larger test was locked before we read these pilot success counts.

**In progress.** The larger tablet replication and filter development use separate layouts. We are checking the effects of withholding one observation channel at a time across eleven tasks. Independent hammer and camera discovery are subject to queue delays.

[Closed-loop pilot](reports/dex11_precision.md) · [Assembly sensing](reports/dex11_trigger.md) · [HL questions](reports/dex11_hl.md) · [Costs](COSTS.md)

[Research questions](reports/dex11_hl.md) | [Task matrix](tables/dex11_main_results.csv) | [Earlier briefings](reports/dex11_dashboard_history.md)
