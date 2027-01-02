# Advisor briefing

## [Heuristic Learning research briefing](reports/dex11_overview.md)

January 2, 2027 at 10:15 UTC. **Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation**

**RQ1.** All four methods scored 64/64 on the official photography task. When the robot carried forward its initial pose estimate using wrist motion, the target touched the edge of the saved frame on all 64 starts. None passed the image and physical checks.

**RQ2 and RQ3.** A fixed correction estimated from 16 development images gave 64/64 audited passes using just the reset image at deployment. A second image after grasp also gave 64/64. The second view beat uncorrected prediction but showed no advantage over the fixed correction.

**Limits.** One inherited motor, standard calibrated view, nominal dynamics and 64 new paired layouts. The camera can settle predictably in the hand. This result gives no guarantee under changed grip geometry or visual conditions.

**In progress.** Testing hammer exposure timing and assembly pose channels on fresh starts. Independent RGB discovery is active. The next camera question is whether the shared correction survives different grasp dynamics.

[Photography](reports/dex11_second_view.md) · [Scientific review](reports/dex11_scientific_review.md) · [Research questions](reports/dex11_hl.md) · [Costs](COSTS.md)

[Research questions](reports/dex11_hl.md) | [Task matrix](tables/dex11_main_results.csv) | [Earlier briefings](reports/dex11_dashboard_history.md)
