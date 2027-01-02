# Advisor briefing

## [Heuristic Learning research briefing](reports/dex11_overview.md)

January 2, 2027 at 07:44 UTC. **Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation**

**Hammer height.** With external state at 0.5 Hz, the frozen hammer program achieved 29/64 loaded strikes. Correcting height alone at one decision gave 64/64. Updating every hammer field except height gave 4/64. A wrist-based height estimate also gave 64/64 and needed no extra external reading.

**Camera support.** Across 50 paired layouts, removing information about a push from the camera pose increased residual error by 0.331 mm (95% interval 0.316 to 0.347). Every two-handed trial still passed the physical screen.

**Scope.** These are state-based causal tests on two different frozen Heuristic Learning programs. Both expose feedback effects within an episode. Neither demonstrates persistent learning.

**In progress.** Pilots are testing delayed RGB delivery and whether a single visual calibration can replace repeated camera measurements. Independent discovery continues. Transfer scores remain closed.

[State interventions](reports/dex11_selective_feedback.md) · [Hammer RGB](reports/dex11_strike_images.md) · [HL questions](reports/dex11_hl.md) · [Costs](COSTS.md)

[Research questions](reports/dex11_hl.md) | [Task matrix](tables/dex11_main_results.csv) | [Earlier briefings](reports/dex11_dashboard_history.md)
