# What Survives Program Distillation?

## [Dexterous manipulation frontier](reports/dex11_overview.md)

A new state-based benchmark study covers six single-arm and five bimanual tasks. The earlier adaptation results remain frozen.


**Latest campaign**  [Can frozen programs continue learning?](reports/campaign_24h.md) · [Current advisor briefing](STATUS.md)


**Current study**  [Adaptive heuristic learning](reports/adaptive_hl.md)  ·  [Paired evidence](STATUS.md)

### Measuring adaptation and cross-task transfer in executable robot policies

**[From-scratch heuristic learning](reports/from_scratch_hl.md)**

**[Advisor briefing](STATUS.md)** · [Experiment index](EXPERIMENTS.md) · [Results](RESULTS.md) · [Costs](COSTS.md) · [Roadmap](ROADMAP.md)

A robot learns about its actuators while spinning a mechanism. Can the same calibration help it reach a different goal? We freeze the program, change the task and swap its memory with another device’s. The difference reveals how much the identity of the device matters.

![Turn reward gained by matching the device, with grouped confidence intervals](figures/matching.png)

- **[Source selection](reports/study-0006.md)** improved target reward in one program family. The extra benefit of matching a particular device is uncertain.
- **[Independent Codex writers](reports/study-0007.md)** discovered accurate estimators even without teacher labels. The first numerical teacher was less accurate than the programs.
- **[DexJoCo](reports/study-0010.md)** gave different answers on restored demonstrations and new scenes. Several controls failed to improve on reset.

This public dashboard contains simulation evidence and [scientific limitations](FINDINGS.md). The original study, *Compile Once, Adapt Many?*, remains available in the [initial evaluation](reports/finger.md). This project has no physical deployment evidence or demonstrated economic break-even.

## [Adaptive heuristic learning](reports/adaptive_hl.md)

[Screened shifts](tables/ahl_shifts.csv) · [Current assessment](STATUS.md)
