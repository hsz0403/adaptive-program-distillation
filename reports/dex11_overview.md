# How far can heuristic learning go in dexterous manipulation?

All 11 first discoveries scored 100/100 on native nominal starts. With native dynamics randomization ten scored 100/100 and tongs scored 99/100. The benchmark covers precise simulator state and a narrow family of resets. Four of the 11 tasks showed hand contact depths exceeding 5 mm. Two of five two-arm tasks were completed using fixture support and only one active hand.

![Official successes, two sensor conditions and peak nominal overlap by task](../figures/dex11_frontier.png)

[Figure data](../tables/dex11_frontier.csv) · [Task matrix](../tables/dex11_main_results.csv) · [Confidence intervals](../tables/dex11_evaluations.csv) · [Paired changes](../tables/dex11_paired_changes.csv)

## What does 100 out of 100 tell us?

We asked whether an independent coding agent could discover an executable controller for every task without demonstrations. We expected precise state to help alignment. We also expected the geometry of contact to make some successes sensitive to small errors. The table counts tasks meeting each **point-estimate** threshold. Each condition uses 100 starts per evaluated task. A task mean gives each task equal weight.

| Condition | Tasks evaluated of 11 | Total successes | Task mean | Any | ≥10% | ≥50% | ≥80% | ≥90% | ≥95% |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Nominal | 11 | 1100/1100 | 100.00% | 11 | 11 | 11 | 11 | 11 | 11 |
| Native dynamics | 11 | 1099/1100 | 99.91% | 11 | 11 | 11 | 11 | 11 | 11 |
| Fixed bias | 11 | 1012/1100 | 92.00% | 11 | 11 | 10 | 10 | 10 | 10 |
| Framewise noise | 11 | 1018/1100 | 92.55% | 11 | 11 | 10 | 10 | 10 | 10 |

For each controller, 100/100 has a 95% Wilson interval of 96.3% to 100% and 99/100 has an interval of 94.6% to 99.8%. The 100 matched starts per task are reused across conditions. Since every nominal start succeeded, percentile intervals for each paired change follow directly from the binomial bootstrap distribution of the perturbed score. An observed zero change in all pairs gives a point interval and cannot establish equivalence. No family-wide confirmatory claims are made for the secondary comparisons.

## Scope and mechanisms

* **Sensing.** Both error conditions perturb the reported non-table poses by 1 mm and 1 degree. [Tablet entry](dex11_tablet.md) fell to 12/100 with persistent error and 18/100 with fresh errors per step. Repeated key presses accounted for 77 of 82 failures in the latter condition.
* **Reset diversity.** All 100 initial configurations per task were distinct. Across these starts, tablet, Hanoi, photography, watering and tongs showed no change in initial object orientations. Only two to seven principal components per task explained 99% of the standardized variation in nonrobot state. We used Cartesian positions, rotation vectors relative to the first orientation and articulation readings. We excluded near-constant channels before standardization. This descriptive measure depends on representation. [Task summaries](../tables/dex11_geometry.csv) and [pose ranges](../tables/dex11_pose_spread.csv) show the measured support.
* **Physics.** [Shared random streams](dex11_generalization.md) can make visible geometry a proxy for some hidden parameters. A separate experiment breaks the coupling. A single tongs failure involved a drop before closure three.
* **Manipulation quality.** The engineered hammer preserved 100/100 successes while removing deep finger self-contact on 100 new paired starts. It took 53 extra commands per success. See the [paired hammer comparison](dex11_hammer.md) and [audit of all 11 tasks](dex11_failure_analysis.md). Neither native success nor these physical checks establish feasibility on real hardware.

The [wording audit](dex11_wording.md) documents missing hand roles in the abbreviated goals. A second independent tablet solution also scored 100/100 nominally with zero left-hand tablet contacts. The first-pass table excludes this replication.

Track A used one independent first attempt per task with up to one hour and 80,000 commands. Solvers received no demonstrations, prior task solutions or success flags. Native stopping time could provide an indirect cue. Isolation was procedural on a shared filesystem. We froze each selection before drawing its blind starts. The near-ceiling scores estimate execution reliability given these programs. New independent attempts measure rediscovery. The matrix counts attempts including ongoing replications and retains the first selection in its Track A column. Track B has different budgets and inherited components. There is no matched comparison with vision-only models.

The 44 verified first-pass batches used 2,311,494 commands and 22,389.0 CPU seconds. These measurements exclude discovery and separate audits. We used no GPU or additional paid API service. Inference usage and cost remain unknown.

Which physical checks should accompany official benchmark scores? Do additional independent attempts reproduce the same competence? Next we test the contribution of each arm, object feedback, stronger pose errors and independent physics streams. Persistent learning remains conditional on finding recoverable losses after strong fixed controls.

[Protocol](dex11_protocol.md) · [Task registry](dex11_task_registry.md) · [Early snapshot](dex11_capability_frontier.md) · [Costs](dex11_costs.md)

## Mechanism tests after the initial evaluations

Three of five two-arm command sequences lost all 20 successes when either arm was held still. The assembly and tablet motions kept all 20 successes with the left arm held still. Heavier tongs dropped after two pinches. Doubling density left 0/20 tongs successes and 20/20 bucket successes. Independent geometry and physics draws yielded 1,098 successes in 1,100 trials. Two paired starts worsened and one improved relative to native randomization.

[Arm replay and object measurements](dex11_feedback.md) · [Density stress](dex11_density.md) · [Paired physics](dex11_generalization.md) · [Angular error](dex11_tablet.md)

## When the score hides a change in manipulation

The engineering revision and its inherited parent each completed 100/100 paired assemblies. Only the revision carried the tray above the table during insertion, in all 100 cases. Mean final alignment error increased by 0.39 mm. Independent second discoveries for assembly and tablet each achieved 100/100 nominally, again without using the left hand on the tray or tablet. At 1 mm and 1° of fixed measurement error the second tablet program achieved 28/100.

A custom Hanoi program passed physical checks in 24/24 development trials, including eight seven-move towers. Independent tests on previously unseen layouts are pending. The official benchmark score is unchanged. We are testing the limits of fixed control under changed tool weight before investigating persistent memory.

[Assembly and supported insertion](dex11_assembly.md) · [Seven moves](dex11_hanoi.md) · [Independent tablet discovery](dex11_tablet.md) · [Tongs recovery](dex11_density.md)

## Strong fixed baselines narrow the case for memory

With twice the nominal tongs density, a fixed revision recovered 49 of 50 starts from 0 of 50 for the parent. The gain was 98 percentage points [94, 100]. The informed selector chose the very same program. A separate fixed tablet revision gained 87.5 points [82, 92.5] across two measurement-error conditions without losing nominal success.

In 20 paired assembly replays the revised left hand bore essentially the full weight of the tray before insertion. The parent left the tray on the table. Both succeeded every time. These physical checks test the role of a hand separately from whether the simulator accepted the action sequence. The nominal results for the first controlled attempts remain 100/100 on every task. In a separate native check, the engineering Hanoi variant reached the physical goal on 100/100 new starts. Its shared carry did not pass the stricter check for designated individual grasps. Performance on held-out puzzle layouts is a separate question. The engineering experiments used different budgets. The matrix gives their own nominal sample sizes and Wilson intervals. The earlier observation, error, latency and size columns refer to the first controlled program.

Do the two fixed revisions survive simultaneous physical change and pose error? A paired 576-trial test is registered. Independent discovery replications, a suspended-tablet engineering study and harder Hanoi layouts remain separate.

[Two load conditions that separated the controllers](dex11_density.md) · [A point of reference for pose errors](dex11_tablet.md) · [Assembly forces](dex11_assembly.md) · [When to pursue memory](dex11_adaptation.md)

## Timing, feedback and independent rediscovery

The first discovery on each of 11 tasks yielded a combined score of 43/176 on the five-minute submissions and 176/176 at minute 15. Each task had 16 paired, previously unseen starts. The two later cuts were also perfect, but by minute 60 every search had already stopped. Holding all nonrobot readings at their initial values reduced native completion from 220/220 to 75/220. Delaying them by five commands preserved 220/220 even though actions changed on 200 starts. Second solvers for Hanoi, hammer and bucket each scored 100/100 on nominal starts and 100/100 under official dynamics. The new Hanoi controller used only the right hand on the disks. All 100 hammer trials had a held strike but failed the 5 mm hand self-contact screen.

[Time checkpoints](dex11_scaling.md) · [Which observations mattered](dex11_feedback.md) · [Independent replication](dex11_discovery.md)

Independent discoveries, comparisons of assigned hand roles, feedback frequency, combined stress and harder layouts are under study. We are comparing fixed-structure tuning with continued code discovery on new prefixes. The first scientific review is due at 22:01 UTC. The matrix counts launched controlled short-instruction attempts. The role comparison has separate instructions and is excluded from this count. Main success rates still refer to first discoveries.
