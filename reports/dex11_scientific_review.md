# Eighteen-hour scientific review

January 2, 2027 UTC · **Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation**

Jiayi Weng's [Heuristic Learning work and the 365-byte example](dex11_hl.md) motivate the investigation. We ask whether independent searches succeed, what a frozen program needs when conditions change and how much work a usable solution costs. The main study uses privileged simulator poses. RGB and engineering studies have different information and development budgets.

## RQ1. What does reliable discovery establish?

The 33 original selections remain frozen. Thirty-one passed all 100 nominal starts. Two failed every start. Of 3,300 nominal trials, 3,100 passed the benchmark, 2,864 met the physical event check, 2,264 also met the hand roles and 1,146 passed the additional 5 mm sampled overlap screen. The physical screens are sensitive to sampling and tolerance. They are neither official labels nor safety certification. [Independent repetitions](dex11_replication.md)

An instruction experiment isolated a way to change behavior while the official score stays saturated. In ten randomized pairs on assembly and tablet, explicitly requesting a grasp increased hand-role compliance from zero to eight programs out of ten, with a paired exact probability of 0.0078. All 20 passed every official start. Downward force in 94 of 100 selected replays cautions against describing the second hand as carrying the load. Testing its contribution during a sideways push is more informative than counting touches. [Grasp roles and forces](dex11_instruction.md)

Changing the photographic goal gave a less decisive result. Eight of eight agents with the marker relation specified reached at least 95 official passes, compared with three of eight without it. The registered two-sided test missed its threshold at 0.0625. All 500 failures missed the axial bound. Every first exposure contained the logo in the full view. These are two related observations about goal specification. We cannot pool their randomization tests or claim that detailed instructions always solve the problem. [Photography](dex11_marker.md) · [Reference-point audit](dex11_projection.md)

## RQ2. What does a frozen program still need?

For the first discovery on each task, withholding position updates lost 350 of 550 official passes, and withholding orientation updates lost 200. Across the tested interventions 600 of 1,150 material command changes preserved success. The 22 additional discoveries remain essential for assessing whether the findings characterize the tasks or just the first controllers. Sensor withdrawal changes what a program receives after initialization. It does not establish what an agent could discover with restricted sensors from the start. [Channel study](dex11_channel.md)

In a new test, the tablet timing filter gained 48 percentage points over raw timing under independent finger noise, with a paired interval of 32 to 64. Two clean-signal grip losses left the exact one-sided upper bound at 12.06%, missing the joint requirement. A lag control tests a competing explanation. In microwave recovery, selective timing passed 59 of 64 physical screens versus 60 for its fixed parent. The four-layout assembly replay suggests that predicting the consequences of a push immediately can be less useful than measuring close to insertion. A late fixed measurement remains an important baseline. [Tablet](dex11_signal.md) · [Microwave](dex11_calendar.md) · [Assembly timing](dex11_settle.md)

Changing code between development rollouts, reacting within one episode and retaining useful state across episodes answer different questions. None of the timing findings demonstrates persistent learning. The assembly observers are frozen for transfer to other task-specific motors. We withhold a transfer claim pending complete independent verification, including harmful changes and all selected programs. A fixed controller that already succeeds limits the practical value of another update.

## RQ3. Does less search reduce cost at comparable performance?

A prospective check of early checkpoints on fresh starts, conditional on existing search histories, fell short of the required 20% savings. Charging validation gave 17.7% fewer commands, ten lost official passes and 65 lost strict passes. Requiring more convincing evidence of physical behavior preserved the observed totals but increased simulation effort by 7.8%. A solver instructed to stop early could behave differently. [Stopping comparison](dex11_routing.md)

In nine independent estimator searches with identical ceilings, one session saw valid results covering 46,212 commands while another saw only 3,065. The shared queue and order of access limit attribution to model reasoning. No model bill or reliable measure of active reasoning is available. The CPU cost of refining an existing source is an incremental figure. Starting from scratch also incurs the source cost. The available data do not support a monetary break-even. [Search accounting](dex11_availability.md) · [Overall costs](dex11_costs.md)

## Decisions for the final six hours

Prioritize the independent puzzle arrangements, the physical role of the second hand and replication of sensor sensitivity. Keep altered puzzle configurations apart from native results. Continue the integrated transfer and camera studies on their original schedule. Confirm masked sensor streams, matched geometry, action bounds and failure counts before opening scores. Maintain the same physical endpoints through analysis. Any prospective study that misses its gate remains negative under its original rule.

The paper's strongest case is a controlled measurement of how task instructions, sensory precision and the success definition change the apparent capability and cost of HL. Which physical requirements should count as task completion, and which are useful diagnostics only? Should the main cost comparison charge reuse from the first source discovery or from an already deployed source? We will show both denominators. Current [competing work](dex11_world_review.md) rules out a priority claim for agent-generated manipulation or for inferring contact from robot motion.

---

# Twelve-hour scientific review

January 2, 2027. The strongest result concerns the gap between benchmark completion and how a program completes the task. The most informative new question is how much external information the same motor requires during execution.

## What repeated discovery established

Across three separate coding sessions on each of 11 tasks, 31 of 33 frozen selections achieved 100/100 native passes. The other two failed on every start. Both were photography programs. All ten remaining tasks repeated the nominal result across three sessions. The equal-task mean of 93.94% has a descriptive 95% interval of 90.91% to 100% under the recorded resampling scheme. Official dynamics randomization gave 3,093 successes in 3,300 trials. Privileged object and fixture state and shared simulator conventions make comparisons to RGB-only programs inappropriate.

The contact audit changes the interpretation. Of 3,300 nominal executions, 2,864 met the physical task event check, 2,264 also met assigned hand roles and 1,146 survived a 5 mm sampled hand-overlap screen. The last figure ranges from 591 to 1,957 as the threshold varies from 3 to 10 mm. Contact depth is sensitive to simulation and sampling. The separate figures are essential. None alone measures safe hardware performance. [Replication and intervals](dex11_replication.md) · [Physical audits](dex11_failure_analysis.md)

## Which explanations survived?

* **More computation.** On the first pass, the five-minute selections achieved 43/176 on a small separate evaluation bank, rising to 176/176 at 15 minutes. Checkpoints share search histories, and late cuts often carry the same policy. A selected first cohort cannot establish a general scaling law. [Time and action budgets](dex11_scaling.md)
* **Bimanual competence.** An inherited puzzle controller now handles all tested rotated arrangements after a local clearance change. Its 208/208 coverage trials span only 104 independent layouts with paired signs. Earlier successes included a one-handed strategy. Repeated autonomous discovery of coordinated long sequences is still open. [Puzzle](dex11_hanoi.md)
* **Calibration.** A single grasp gave a 28.1-point improvement over simple correction on a prespecified nominal-mass comparison. One failure under a randomized load could be reproduced by applying the residual only late. This result concerns an engineered in-episode correction. It leaves little room for a success-rate benefit from persistent memory in this condition. [Matched experiment](dex11_calibration.md)
* **Transfer.** Always following the wrist helped watering and assembly but damaged hammering. Delaying the update helped hammering, yet a fixed clock did just as well. The alternative that timing alone explains the result is still viable. Reuse of an estimator with known target motors is a narrower claim than reuse of an entire policy. [Transfer](dex11_observer.md)
* **Costs and sensing.** Image formation can dominate simulated control cost. Initial RGB localization on nominal geometry looked promising on assembly and deteriorated under visual randomization. With state inputs, the first switching pilot gained three official passes over holding, with no improvement under the strictest reported pilot screen. These pilots cannot identify minimum rates or establish active sensing. [RGB](dex11_ego.md) · [Pilots](dex11_sensor_pilots.md) · [Resources](dex11_costs.md)

## Decisions for the next six hours

Keep the randomized role and goal-description panels blind through their planned checks. Preserve the dedicated independent puzzle attempts. The 20 role assignments have launched. Give the integrated sensing study the next free discovery slot. Freeze every source estimator, including failures, before any new target comparison. Test sensor timing against an independent schedule, account for actual packet counts and measure whether disturbances decouple motion from timing. The largest single weakness of the program discovery claim is the small number of sessions per task. The largest weakness of the physical claim is the gap between events, intended roles and acceptable contact.

A skeptical reviewer should ask which role constraints the task description requires, whether geometry predicts the proposed hidden physical variable, and whether estimation survives variation in the visual channel. Keep official and physical outcomes parallel. Require an appropriate fixed and fresh-calibration gap before investing in persistent memory. Public evidence for competing approaches already covers coding-agent control, pose estimation and active viewpoints. The current paper case is strongest for a controlled measurement of these distinctions. [Related work](dex11_world_review.md)

---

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


## January 2 at 10:46 UTC. Independent review of three HL comparisons

An independent check reproduced the primary comparisons for photography, peg insertion and second-arm stabilization. It identified a denominator mismatch in the secondary 500 ms summaries. The reviewer checked aggregate data without accessing raw trajectories. We then reconstructed the two arm means from the private verified records. We retained every original table. [Aligned means, contrasts and denominators](../tables/dex11_brace_denominators.csv) accompany the original estimates.

* **Second arm.** After 66 early exits, the residual displacement difference is −22.66 mm across the 434 complete pairs and −20.25 mm with equal task weights. Both estimates exclude early failures. Physical success still counts every trial. The second hand reduced displacement by 10.19 mm at 60 ms across all 500 pairs. The intervention allowed repositioning before the push. It cannot isolate active correction. Exact enumeration of the two programs with discordant outcomes recovered the physical completion intervals of −15.0 to +4.5 points across programs and layouts, and −4.0 to −2.7 for these fixed programs. [Paired populations and sensitivity](dex11_stabilization.md)
* **Peg.** Three late position readings won 62 of 64 comparisons against late angle readings, with two ties. The estimate was +96.9 points after the same full early update, with a paired interval from +92.2 to +100. The separate evidence that an earlier orientation update matters is inconclusive. The report heading now states only the supported claim. [Assembly](dex11_peg_fields.md)
* **Camera.** A fresh view and the fixed correction each gave 64/64 audited photographs. The one-sided exact 95% upper bound for disagreement on comparable starts is 4.57%. Small improvements in median position error accompanied worse median angle error. The result leaves open whether a fresh image helps when the camera moves differently. [Photography](dex11_second_view.md)

The review checks arithmetic and interpretation. Archived replay and contact verification remain separate. The reviewer did not independently reproduce the displacement bootstrap. The next intervention replays the same commands with and without a force. How much stabilization can the mechanical interaction alone explain?

This review reuses the original evidence. It added no simulation, GPU allocation or paid API calls. Reviewer inference cost and local analysis CPU time are unmetered.

## January 2. Coverage and denominators

An independent reviewer matched all 33 discovery IDs, task names and trial counts. Two different checks account for the gap between 3,100 official and 2,264 role passes. The task-event check removes 236 trials. Additional hand roles remove 600. All three HL searches produced a program reaching 90/100 official passes on ten of eleven tasks. The corresponding counts were eight tasks for task events, six for assigned roles and one for the additional 5 mm screen. Three searches per task give only a small sample of program discovery. Even a perfect 100/100 score gives a 92.42% simultaneous lower bound under the conservative four-endpoint analysis, below a 95% reliability target. [Review](dex11_replication.md)
