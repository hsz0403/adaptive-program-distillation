# Advisor briefing

## [Heuristic Learning research briefing](reports/dex11_overview.md)

January 2, 2027 at 06:25 UTC. **Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation**

**Development result.** Three independent HL searches produced frozen assembly estimators. At steps between 2 Hz measurements, the mean peg position errors were 0.313, 0.764 and 0.311 mm on six development trajectories per search. Holding the last pose gave 61.5 to 63.0 mm on those same movements.

**Verification.** This is a replay of selected development programs. All 157 recorded development episodes reproduced their estimates exactly with unrequested poses removed. We have no blind estimate of task benefit from these results.

**Open question.** Concurrent studies already test informative probes, memory, the cost of calibration and successive program revisions. The sharper question is whether one frozen estimator improves physical performance across multiple existing task controllers.

**In progress.** The registered transfer evaluation is running. Its outcomes stay closed until six separate target discovery and refinement choices are frozen. Parallel work covers blinded photography discovery, observation rates, sensing schedules and an ego-camera hammer pilot.

[Source replay](reports/dex11_source_observers.md) · [Related work](reports/dex11_world_review.md) · [Bimanual tests](reports/dex11_contact.md) · [HL questions](reports/dex11_hl.md) · [Costs](COSTS.md)

[Research questions](reports/dex11_hl.md) | [Task matrix](tables/dex11_main_results.csv) | [Earlier briefings](reports/dex11_dashboard_history.md)
