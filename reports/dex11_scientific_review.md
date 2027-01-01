# Six-hour scientific review

January 1, 2027. The first six hours of the 24-hour campaign cover the full task set twice under short instructions. These are interim findings. Every result concerns privileged object and robot state. The deployed programs receive neither ground-truth dynamics nor scoring feedback.

## What the evidence establishes

**How often did discovery work?** Twenty-one of 22 independently selected programs achieved 100/100 nominal successes. The other achieved zero. Both passes reached at least 95% on all six single-arm tasks. The counts for bimanual tasks were five of five and four of five. The estimated mean score over the eleven tasks fell from 100% to 90.9% between passes, entirely because of photography. This is a small fixed task set and two solver sessions per task. The [campaign matrix](../tables/dex11_main_results.csv) keeps the first selection as its reference. The [replication table](../tables/dex11_rediscovery.csv) shows both passes, including failure.

**How repeatable are successful behaviors?** Very different actions sometimes earned the same score. The first Hanoi controller used joint carry. The second moved disks with one hand. The short tablet description yielded stand-assisted entry on three independent attempts. Failed and weak physical witnesses matter even when nominal rates saturate.

**Does role-specific engineering work?** A handheld tablet revision preserved 100/100 nominal unlocks and achieved 99/100 clean unsupported-by-fixture entries versus zero for its parent. The paired change was +99 points [97, 100]. Native dynamics reduced strict performance to 88/100. The new controller used about 2.47 times as many commands per nominal execution. [Load checks](dex11_tablet.md) and the [airborne tray experiment](dex11_assembly.md) support physical interaction for these particular revisions. They do not estimate how frequently fresh coding agents would discover them.

**What happened on longer sequences?** The [extended Hanoi study](dex11_hanoi.md) covered every unsolved three-disk arrangement. One engineered program completed all 160 trials on withheld layouts with a legal coordinated sequence, up from zero strict passes for its parent. This result tests a known puzzle topology and a single inherited manipulation system. It motivates a harder geometry and physical load audit.

## Rival explanations and unresolved claims

**Does official success capture intent?** Sometimes the scoring convention is stricter than a reasonable proxy. The second [photography controller](dex11_photography.md) achieved correct framing at first contact on every nominal start, while consistently missing the required position of the forward viewing point. In the other direction, the original assembly and tablet controllers passed without a necessary contribution from the left arm. We keep the official result and the additional physical audit side by side.

**Is object feedback necessary?** On 20 matched starts per first controller, supplying only the initial non-robot readings while retaining live robot observations reduced the combined count from 220 to 75 successes. Different policies need different channels. Holding an input constant can create contradictory observations and does not establish what a new controller could achieve without that input. The next intervention varies how frequently the readings are updated. See the [observation tests](dex11_feedback.md).

**Does additional discovery compute help?** The first pass rose from 43/176 completions at five minutes to 176/176 at fifteen on separate checkpoint banks. Some earlier files were probes and a later score can come from the same file. Every first search had stopped by the one-hour mark. The [time study](dex11_scaling.md) cannot estimate a benefit of a full hour of active reasoning. Compare independently repeated trajectories, file selection and numerical continuation under matched simulation allowances.

**Are the comparisons fair?** State access, short goal descriptions and simulator diagnostics give an advantage over image-only approaches. Hand-role wording, initial pose regularity, different discovery costs and partial dependence between geometry and dynamics limit broader comparisons. The controlled repetitions did not inherit policies. Engineering comparisons explicitly inherit a parent. Fresh contexts share computing infrastructure. Isolation is procedural and distinct from a hardware sandbox.

**Is persistent adaptation needed?** The [combined stress experiment](dex11_generalization.md) did not show the prespecified extra loss at mild sensing error. A fixed density revision remained strong and the rotated stand-based tablet controller saturated. The [board study](dex11_hanoi.md) found zero primary gain at 3°, then a large advantage of a fixed correction at 6°. None of these establishes learning across episodes. Before spending on memory we require a development deficit, demonstrable recovery and room beyond a strong fixed alternative.

## Decisions for the next six hours

**Where should resources go?** Continue the third controlled pass and the paired instruction study. Give special attention to bimanual role compliance, the camera counterexample, layout changes, tool transport and tighter contact checks. The next robustness question is whether a carry remains effective across a new mass distribution when table height is independently assigned. Preserve every submitted failure. Avoid further identical nominal samples for controllers already at ceiling.

**What would most strengthen a paper?** Establish whether the first-to-second discovery gap survives an independent third pass and whether task wording changes physical behavior with no evaluator access. Run causal matched interventions on the best technical explanations and use multiple development-selected programs. A skeptical reader should ask whether a more physical benchmark would reorder the programs. What level of evidence should distinguish bracing from carrying, and which checks can be standardized without importing a single preferred strategy?

The most defensible current narrative is that state-based code discovery can repeatedly achieve high official scores in this simulator, while the reliability of the intended physical behaviors depends on task semantics and measurement conventions. No universal scaling, real-world safety, economic superiority or persistent adaptation claim follows. [Costs and resource accounting](dex11_costs.md) · [Campaign overview](dex11_overview.md)
