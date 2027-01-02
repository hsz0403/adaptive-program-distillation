# Heuristic Learning for dexterous manipulation

## Specifying the camera goal

In a randomized comparison of 16 independent photography discoveries, 8/8 programs reached at least 95 official passes in 100 starts with an explicit geometric goal. With standard wording, 3/8 did. Five pairs improved and three tied. The observed gain was 62.5 percentage points. The two-sided exact randomization probability was 0.0625, above the registered 0.05 threshold. The primary test did not pass. [Discovery and optical evidence](dex11_marker.md)

## How much does another discovery buy?

Among three independent Heuristic Learning searches per task, every task had a program with at least 90 official passes in 100 trials. Nine tasks met the same threshold for intended hand roles and six also met the sampled depth screen. [Cost scenarios](dex11_effort.md) · [Prior work on physical verification and efficiency](dex11_world_review.md)

## Can HL discover a reusable physical estimator?

Three independent HL searches produced frozen assembly estimators. At steps between 2 Hz measurements, the mean peg position errors were 0.313, 0.764 and 0.311 mm on six development trajectories per search. Holding the last pose gave 61.5 to 63.0 mm on those same movements. This is a replay of selected development programs. All 157 recorded development episodes reproduced their estimates exactly with unrequested poses removed. This was a development diagnostic. In the [subsequent blind comparison](dex11_reverse.md), all three estimators supported 50/50 witnessed insertions. Only one reached 49/50 when transferred to hammering. The other two reached 13/50 each. [Development audit](dex11_source_observers.md)

Concurrent studies already test informative probes, memory, the cost of calibration and successive program revisions. The sharper question is whether one frozen estimator improves physical performance across multiple existing task controllers. [Concurrent studies](dex11_world_review.md)

January 2, 2027. This page records the scientific framing of *Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation*. The three research questions organize prior and ongoing studies. They do not change the experiments or convert exploratory findings into advance hypotheses.

## What the 365 bytes refer to

Jiayi Weng describes Heuristic Learning (HL) in [Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/). His Unitree example reports a 365-byte Python program that catches and spins a falling pen in simulation. Weng describes a coding agent developing its own feedback from rollouts, and a controller using the starting state to select how to execute a short motion sequence. This suggests a testable alternative to interpreting repeated success as continuous state tracking. An informative first reading can suffice on some starts.

Weng's [first public post](https://x.com/Trinkle23897/status/2137789994047852852) and [related post](https://x.com/Trinkle23897/status/2138731170716414161) are provided as pointers. We could verify the blog and its Unitree appendix. Direct access to both posts was unavailable during this check. We attribute the byte count and demonstration to the blog. Its success rate is not a baseline on our tasks. Our [earlier pen diagnostics](from_scratch_hl.md) keep rotation scoring distinct from physical behavior. The original follow-up already raised oscillatory scoring.

## What is being learned, and when?

| Phase | What changes | Test that can distinguish the mechanism |
| --- | --- | --- |
| HL discovery | A coding agent revises executable code and parameters after development experiments | Repeat discovery from independent contexts under the same ceilings |
| Fixed feedback | Actions respond to current measurements under a fixed rule | Withhold or delay readings on matched starts |
| Within-episode estimation | An internal state predicts what is no longer observed | Compare prediction with holding the last sample under identical timing |
| Persistent adaptation | Information survives a reset on the same device | Test new starts against reset, swapped, one-shot and strong fixed controls |
| Transfer | A frozen component learned on a source reaches a distinct target | Keep the target motor fixed and compare against generic alternatives without target tuning |
| Rediscovery | A coding agent changes the executable after a shift | Charge new development, selection and testing separately |

These mechanisms can coexist. A changing state variable alone establishes none of the proposed benefits. Engineering that inherits a motor, timing schedule or earlier failure analysis has a separate label. All executable policies are frozen for their independent test.

## Three questions and competing explanations

**RQ1. Capability and reproducibility.** If competence is reproducible, new independent searches should often meet both the benchmark and physical requirements. A competing explanation is that the benchmark omits important actions. We retain all runs, compare official success with hand roles, and separately test how task wording affects physical behavior. A development-selected engineering solution does not estimate typical search reliability.

**RQ2. Generalization and adaptation.** If the programs track relevant physical state, withholding observations should matter most when unobserved motion changes the required action. Initial alignment, passive contact and timing are alternatives. We use matched starts, altered dynamics, delayed measurements, unannounced forces, action playback, memory interventions and frozen module transfer. Testing a source estimator inside a task-specific motor cannot establish zero-shot solution of a new task. RGB and privileged poses require separate evidence.

**RQ3. Efficiency and economics.** We ask when repeated trials justify investing in a more general policy. Compare direct reuse, robust fixed control, onboard calibration and fresh HL search at comparable physical completion and sensor access. For each alternative, the cost over a deployment includes initial discovery, all sensing and execution, failures and recovery, and any later agent revisions. When the incremental upfront cost is positive, a finite crossover requires a positive saving per task at comparable quality. Missing inference charges prevent an observed dollar crossover here.

## How this relates to other work

Weng's compact demonstration motivates controlled replication. Prior programmatic manipulation studies, including PyRUA-Dex, make an unqualified claim of novelty for discovering dexterous programs untenable. Their inputs and per-task evaluation protocols differ. Code as Policies established executable policy generation. Classical state estimation and adaptive control provide competing explanations for the behavior of generated code. Our proposed contribution is a joint empirical evaluation of independent discovery, physical validity, observation interventions and measured reuse costs. It remains conditional on the evidence. See the [comparison by observation, training and runtime access](dex11_world_review.md) and [earlier literature review](literature_review.md).

No experiment here establishes universal generalization, an advantage over neural policies or deployment on physical hardware. A comparison against a learned policy would need comparable state access, demonstrations, development resources, starts and evaluation criteria. We make no claim to priority.

## How often must a frozen program see the world?

At 10 Hz, frozen HL programs retained all 1,000 task events seen at 50 Hz and used 79.9% fewer external packets. Both schedules scored 1,100/1,100 officially. Adding the hand-role and 5 mm overlap checks reduced the 50 Hz count to 453. At 10 Hz only 400 passed. All 53 lost cases came from the mouse task. [Observation budgets across eleven tasks](dex11_frequency_study.md)

## How do the three questions interact?

Three independent [Hanoi discoveries](dex11_puzzle.md) met their reliability criteria on new disk arrangements. A modest change in board orientation defeated every one on those arrangements. For the [mouse program](dex11_depth_clock.md), fewer measurements preserved success but increased the time in deep simulated contact. These cases motivate reporting the cost of a completed task jointly with its observation contract, tested changes and physical verification. A revision made by a coding agent remains part of discovery even if it makes subsequent deployment more robust.
