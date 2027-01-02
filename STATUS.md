# Advisor briefing

## [Heuristic Learning research briefing](reports/dex11_overview.md)

January 2, 2027 at 08:53 UTC. **Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation**

**History pilot.** In four new tablet layouts, averaging three finger readings yielded 7/8 strict passes under 0.25 milliradian noise. The original controller passed 2/8 and a fixed schedule passed 5/8.

**Failure boundary.** Doubling the simulated noise left only 1/8 passes with averaging. At this level the fixed schedule still passed 5/8.

**Scope.** These 120 development trials selected the filter. A separate 50-layout test is locked. Changing the controller during engineering and using a fixed history at deployment are distinct from persistent learning.

**In progress.** A fresh assembly test pairs three frozen source estimators with ten other independently discovered motors. Both camera searches and the last independent hammer observer search have fixed deadlines. Scheduler waits limit development.

[History pilot](reports/dex11_smooth.md) · [Eleven tasks](reports/dex11_channel.md) · [HL questions](reports/dex11_hl.md) · [Costs](COSTS.md)

[Research questions](reports/dex11_hl.md) | [Task matrix](tables/dex11_main_results.csv) | [Earlier briefings](reports/dex11_dashboard_history.md)
