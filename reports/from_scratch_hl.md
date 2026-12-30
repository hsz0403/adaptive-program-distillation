# From-scratch heuristic learning

[Advisor briefing](../STATUS.md) · [Development curves as CSV](../tables/hl_learning.csv) · 30 December 2026

## Question and motivation

Can an independent coding model discover the entire high-level policy by interacting with a simulator, starting with no candidate controller, reward implementation, demonstrations or reference solutions? The earlier calibration work supplied both skills in advance.

**Hypothesis.** An agent can discover useful behavior in a bounded session. Complex manipulation may reach contact well before functional success. The five tasks have different observations, per-step costs and pass definitions.

## Results and uncertainty

Three sessions on each of five tasks produced 15 frozen controllers. They completed 3,552 blind test episodes. The two Finger tasks and mouse showed high nominal utility. Tongs exposed large differences between sessions. **On the pen task, numerical success did not establish continuous spinning.**

| Task | Frozen | Per-run cap, time / commands | Dev commands | Selected dev score | Test score [95%] | Held-out pass rate [95%] | Run range | Main failure mode |
|---|---|---|---|---|---|---|---|---|
| Finger Spin | 3/3 | 240 s / 2M | 5,496,475 | 0.881 | 0.876 [0.857, 0.893] | 0.990 [0.974, 1.000] | 0.969–1.000 | Missed contact or a slow launch |
| Finger Turn Easy | 3/3 | 240 s / 2M | 5,306,021 | 0.923 | 0.918 [0.903, 0.932] | 1.000 [1.000, 1.000] | 1.000–1.000 | Jamming or late target entry |
| Dex5-S pen | 3/3 | 330 s / 15M | 32,655,360 | 0.010 | 0.033 [0.027, 0.039] | 0.033 [0.027, 0.039] | 0.000–0.098 | Floor contact or wobble without full turns |
| DexJoCo tongs | 3/3 | 240 s / 100k | 205,916 | 0.701 | 0.542 [0.417, 0.667] | 0.542 [0.417, 0.667] | 0.250–0.812 | Too few closures or loss of lift |
| DexJoCo mouse | 3/3 | 240 s / 100k | 58,291 | 1.000 | 0.979 [0.938, 1.000] | 0.979 [0.938, 1.000] | 0.938–1.000 | Displacement without a qualifying click |

Failure descriptions cover development and testing. A and B are Finger Spin and Turn Easy. C is the pen. D and E are tongs and mouse. The development column averages selected versions with reported measurements. For pen development, the selected version may have been picked from a larger trial bank. Held-out averages give each run equal weight. Paired 95% intervals resample common unseen starts 5,000 times with all programs together. Run ranges show variability across contexts. The intervals condition on the frozen programs. If every outcome is identical, the bootstrap interval collapses. Consult the per-run Wilson intervals below for uncertainty near zero or one.

## Design and comparison groups

Each independent Codex context in the GPT-6 family receives only one task, a physical model, unscored simulation access and a bounded budget. Its own trajectory measurements guide search. No neural learning, gradient updates, outside solutions or model calls in deployment. Each budget combines a wall-time target with an interaction cap. A command advances 20 ms. Workloads use solver logs, excluding initialization and compiler warm-ups. Solvers tracked their own time limits. Earlier programs and numerical revisions form within-run comparisons. This track has no supplied task controller. Compare independent runs and retain unsuccessful attempts.

**Isolation limits.** The simulator subprocesses run with isolated mounts and networking. Editing tools share an account and are limited by instructions to separate directories. This is a bounded protocol-aligned pilot. There is no claim of fully enforced separation or of reproducing a published score. The [original Unitree protocol](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-unitree) supplied the environment and rules. Budgets here were far shorter. The follow-up comparison of alternative programs on common new releases was incomplete. C2 froze near the deadline and C3 retracted two provisional successes after discovering floor contact. B3 explored controlled simulation start poses during development. Standard resets were used in every blind trial. Four score-free development interfaces matched the corresponding benchmark observations and dynamics to within 6 × 10⁻¹⁷ on 303 checked states each.

**Sample and metrics.** The design uses three fresh contexts per task. Once all three programs for a task are frozen, the independent evaluator creates unseen starts. Finger uses 64 starts per run, mean official reward over 1,000 commands, and an added pilot pass threshold of 0.20. The suite has no native episode pass bit. DexJoCo uses 16 starts and native binary task success. The pen uses 1,024 releases, 100 solver iterations and a 60-second horizon. Its policy gets a single noisy release observation. The pen must touch the hand, avoid the floor and complete ten effective net turns. Pen and DexJoCo scores denote success fractions.

**Sensitivity to the pass threshold.** The 0.20 threshold saturates. At a post-hoc 0.90 cutoff, Spin passes 116/192 episodes, 60.4% [55.2%, 65.6%], and Turn Easy 144/192, 75.0% [67.2%, 82.3%]. The original threshold and reward means remain primary.

## Discovery process

| Run | Stages / version files | Candidate evaluations | Rollouts | Commands | First pass, index / time | Bytes | Syntax nodes / branches |
|---|---|---|---|---|---|---|---|
| A1 | 5 / 5 | 1,404 | 9,955 | 1,544,620 | 1,692 / 60s | 490 | 244 / 1 |
| A2 | 8 / 8 | 3,215 | 10,080 | 1,965,805 | 6,151 / 54s | 904 | 378 / 13 |
| A3 | 8 / 8 | 1,631 | 6,504 | 1,986,050 | 2,410 / 62s | 651 | 289 / 5 |
| B1 | 7 / 7 | 10,937 | 21,945 | 1,974,830 | 2 / 34s | 10,517 | 5250 / 13 |
| B2 | 7 / 7 | 1,127 | 12,188 | 1,642,796 | 6 / 44s | 955 | 517 / 18 |
| B3 | 5 / 5 | 7,493 | 25,555 | 1,688,395 | 7 / 45s | 19,926 | 6768 / 9 |
| C1 | 32 / 32 | 11,536 | 39,680 | 8,841,216 | — | 806 | 405 / 0 |
| C2 | 8 / 7 | 15,329 | 44,032 | 11,206,656 | 43,582 / 313.64s | 1,079 | 501 / 0 |
| C3 | 6 / 5 | 36,400 | 75,776 | 12,607,488 | — | 1,614 | 71 / 0 |
| D1 | 11 / 11 | 11 | 115 | 39,147 | 17 / 90s | 694 | 424 / 3 |
| D2 | 8 / 8 | 38 | 294 | 85,371 | 70 / 120s | 851 | 490 / 4 |
| D3 | 7 / 6 | 63 | 294 | 81,398 | 3 / 115s | 846 | 536 / 9 |
| E1 | 4 / 4 | 6 | 53 | 19,108 | 6 / 68s | 385 | 178 / 1 |
| E2 | 3 / 3 | 3 | 30 | 9,662 | 2 / 67s | 711 | 291 / 4 |
| E3 | 3 / 3 | 3 | 35 | 12,111 | 9 / 75s | 555 | 262 / 5 |

The agents reported 122 stages, 119 numbered version files and 89,196 candidate evaluations, including repeated candidates. Stage totals cover 246,536 rollouts. E1 also ran a private check of 48 starts and 17,410 commands after choosing its program. Those are counted only in the task workload and the separate development workload columns. Across all sessions, development used 43,722,063 commands. The 48 extra checks have no role in the blind comparison. D3 remeasured its selected version, so its last stage repeats an earlier file. C1 reported about 316 seconds in total. C2 and C3 attributed 1/32 and 0/32 development passes respectively to the selected entries before equivalent repackaging.

Stages distinguish structural revisions from numerical tuning in the CSV. Counts include repeated parameter evaluations. First passes use the first recorded episode meeting the criterion, including any required hold, with approximate discovery time. Rollout order includes short probes and imposes an index order within concurrent batches. A dash means no verified value. Complexity counts syntax nodes and control-flow constructs. The program size includes the frozen submission. These measures complement behavior and do not establish interpretability.

[Discovery times and workload](../tables/hl_discovery.csv) give the first recorded stages averaging at least 0.20, 0.50 and 0.90 on the agent’s own development samples. Blank means unobserved. Times include agent work up to that stage, except that C1 reported allocated seconds per batch member and has no cumulative time estimates. Execution wall time sums all submitted processes including analysis. Stages and candidate evaluations differ because a single revision can test many parameter settings. The development logs use agent classifications and different sample sizes and horizons.

![Learning curves on matched starts](../figures/hl_learning.png)

[Matched version scores and changes](../tables/hl_versions.csv) come from 40 archived Finger policies replayed after freeze on 16 additional starts per task. No solver saw these measurements. Across 23 structural changes, 17 improved mean reward, with median change +0.1045. Across 11 tuning changes, eight improved it, with median change +0.0202. The biggest positive change was a tuning step. Some new structures lost nearly all prior reward. Search stages, starting scores and computation vary, so these are descriptive associations. Each change has a paired bootstrap interval in the table.

## Independent test

| Run | Pass | Wilson 95% | Mean score [95%] | Test commands | Execution errors | Latency µs |
|---|---|---|---|---|---|---|
| A1 | 64/64 | 1.000 [0.943, 1.000] | 0.957 [0.952, 0.961] | 64,000 | 0 | 3.77 |
| A2 | 64/64 | 1.000 [0.943, 1.000] | 0.896 [0.879, 0.913] | 64,000 | 0 | 4.14 |
| A3 | 62/64 | 0.969 [0.893, 0.991] | 0.776 [0.728, 0.817] | 64,000 | 0 | 3.72 |
| B1 | 64/64 | 1.000 [0.943, 1.000] | 0.883 [0.852, 0.911] | 64,000 | 0 | 1.71 |
| B2 | 64/64 | 1.000 [0.943, 1.000] | 0.943 [0.934, 0.951] | 64,000 | 0 | 1.02 |
| B3 | 64/64 | 1.000 [0.943, 1.000] | 0.929 [0.912, 0.945] | 64,000 | 0 | 1.67 |
| C1 | 0/1024 | 0.000 [0.000, 0.004] | 0.000 [0.000, 0.000] | 3,072,000 | 0 | 0.000411 |
| C2 | 100/1024 | 0.098 [0.081, 0.117] | 0.098 [0.080, 0.116] | 3,072,000 | 0 | 0.00999 |
| C3 | 0/1024 | 0.000 [0.000, 0.004] | 0.000 [0.000, 0.000] | 3,072,000 | 0 | 9.1e-05 |
| D1 | 13/16 | 0.812 [0.570, 0.934] | 0.812 [0.625, 1.000] | 7,194 | 0 | 14.1 |
| D2 | 4/16 | 0.250 [0.102, 0.495] | 0.250 [0.062, 0.500] | 12,998 | 0 | 32.8 |
| D3 | 9/16 | 0.562 [0.332, 0.769] | 0.562 [0.312, 0.812] | 9,294 | 0 | 14.6 |
| E1 | 16/16 | 1.000 [0.806, 1.000] | 1.000 [1.000, 1.000] | 5,636 | 0 | 25.8 |
| E2 | 15/16 | 0.938 [0.717, 0.989] | 0.938 [0.812, 1.000] | 6,101 | 0 | 24.4 |
| E3 | 16/16 | 1.000 [0.806, 1.000] | 1.000 [1.000, 1.000] | 6,250 | 0 | 12.7 |

[Aggregate test metrics](../tables/hl_test.csv) include the command counts and any excursions beyond declared action limits. Each line includes a Wilson interval on the pass fraction and a bootstrap interval on mean score. Latency is the median of episode median action times, excluding communication. Pen planning is amortized over all commands and all releases in a batch. For C1, C2 and C3, one call to plan the batch took 1.26, 30.69 and 0.28 ms respectively, excluding serialization. Two returned broadcast views. These small amortized times cannot be interpreted as independent closed-loop action latencies.

## DexJoCo milestones

| Run | Near | Contact | Grasp | Stable | Displaced | Functional | Success |
|---|---|---|---|---|---|---|---|
| D1 | 12 | 16 | 16 | 16 | 16 | 16 | 13 |
| D2 | 6 | 16 | 16 | 9 | 16 | 16 | 4 |
| D3 | 11 | 16 | 16 | 16 | 16 | 16 | 9 |
| E1 | 16 | 16 | 0 | 0 | 16 | 16 | 16 |
| E2 | 16 | 16 | 0 | 0 | 16 | 15 | 15 |
| E3 | 16 | 16 | 0 | 0 | 16 | 16 | 16 |

The native wrist and finger interface retains its built-in actuator servo. Controllers receive only the headless 23-element robot observation. No demonstration replay or object truth enters the policy. A hand geom center within 10 cm of the object counts as near. Grasp is a proxy requiring simultaneous contact by two digits and 2 cm of lift, with 25 consecutive frames for stability. Displacement uses 2 cm horizontally. Function is one tongs cycle or a latched click. Only the official criterion counts as full success. A task may skip milestones. Tongs require three squeeze cycles and 30 successive steps at or above the lift threshold. Mouse requires a button press on the pad and ten consecutive qualifying steps.

All 48 tongs episodes made hand contact and achieved a first squeeze. They differed most in completing the remaining cycles and keeping the tool raised. The stable-grasp proxy occurred in 41/48 episodes, while only 26/48 succeeded. The center-distance proxy missed 19 actual contacts with the extended tool. That is a limitation of this proxy. On two of 16 starts all three programs passed and on one all failed. The exploratory D1 minus D2 paired gap was 56.3 percentage points [31.3, 81.3]. Program pairs were examined after testing.

On mouse, all three programs succeeded on 15 of the 16 shared starts. All 48 trials displaced the object. One episode missed the on-pad click. No lifting was necessary. A second evaluation of the frozen mouse programs reproduced all 48 decisions. Across both tasks no submitted action exceeded declared bounds.

## Pen diagnostics

| Run | Hand contact | Off floor | Mean effective turns | Active late |
|---|---|---|---|---|
| C1 | 1024 | 0 | 0.281 | 0 |
| C2 | 1024 | 100 | 3.621 | 100 |
| C3 | 1024 | 0 | 0.138 | 0 |

Every 5 ms the evaluator adds the vertical component of the cross product of consecutive unit pen axes. The absolute signed sum divided by 2π gives effective turns. Failed drops stop accruing credit at floor contact. Late activity means at least half an effective turn in the final five seconds while still off the floor and free of physics errors. This diagnostic alone cannot establish continuous full revolutions.

### Did the pen make full turns?

The score is $|\sum_t (u_t \times u_{t+1})_z|/(2\pi)$ for the unit shaft direction $u$. For small steps the summand approximates $r^2 d\phi$, where $r$ is horizontal projection length and $\phi$ is azimuth. An oscillation can accumulate signed area when the outward and return motions occur at different tilts. Net winding can remain close to zero.

C2 supplied all 100 passes. In each of these primary trajectories, the full range of unwrapped azimuth was below 0.512 revolutions at the recorded 20 ms spacing. After the first five seconds, the shaft directions stayed within a single hemisphere in every passing trajectory. Both other programs lost every pen to the floor. All three generated identical actions across their own 1,024 camera readings. This independently recurring behavior provides no evidence of release-specific visual control.

![Effective turns versus azimuth change on the instrumented replay](../figures/pen_winding.png)

**Additional diagnostic.** With identical initial readings and saved commands, recording every 5 ms gave 114 passes. Only 30 releases passed both times. The 114 passing trajectories had 10.58–17.63 effective turns, median 16.85. None spanned a full horizontal turn. The maximum span was below 0.506 turns over the full minute and below 0.288 turns after five seconds. All 114 then remained within a single hemisphere. Minimum horizontal projection length exceeded 0.496, reducing concern about an undefined azimuth near vertical. This is a post-hoc kinematic check. It does not define a general test of spinning in arbitrary planes. The replay uses the same releases and contributes no new independent samples.

**Repeatability control.** Two more runs of C2 with the initial monitoring setup, pose sampling every 20 ms and scoring every 5 ms gave 115 and 116 passes. Only 24 and 38, respectively, were also passes on the original run. The aggregate rate changes of +1.46 and +1.56 percentage points had paired 95% intervals of [−0.98, 3.91] and [−0.68, 3.91] points. The two repeats changed 167 and 140 individual decisions. Neither produced a passing trajectory spanning a full horizontal turn. The discrepancy persists without additional recording. Its physical or numerical cause is unresolved. Treat paired claims about specific pen releases cautiously. The first evaluation remains the reported primary result.

The [repeatability table](../tables/hl_pen_repeats.csv) gives both rate uncertainty and decision agreement. The hemisphere check uses the minimum dot product between the sampled unit axis and its normalized mean after second five. Positive values throughout mean the axis stayed in one open hemisphere. The plot shows medians and central 90% bands across passing trajectories. These bands describe individual outcomes, not uncertainty in the mean.

## Compute and API costs

Completed jobs consumed 3,134.5 CPU seconds and 1,483 allocated GPU seconds. This includes interpreter and scheduling overhead where metered. Allocated GPU time includes idle time. The 18 jobs reserved 21,840 CPU core seconds in total, including 1 failed replay attempt. No incremental API or rented cloud spending. Exact model snapshots, token usage and upstream model charges are unavailable. Initial throughput probes yielded about 33,738 Finger commands per second on one worker, 158,562 on four, and 162–170 on the two DexJoCo tasks per worker. A GPU physics probe reached 102,749 commands per second across 1,024 worlds after compilation. The 9,647,473 primary test commands include no runtime model calls. The 5 ms recording check and two further pen repeats account for an additional 9,216,000 commands. The shared solver jobs do not provide defensible per-program CPU or GPU utilization. These probe rates exclude policy search and do not predict end-to-end cost.

## Interpretation and limitations

**Convergence across sessions.** Spin programs independently used recurring motion with feedback. Turn programs differed in the balance of stored routines and feedback. All six DexJoCo submissions varied their commands across starts and relied on robot measurements, with no object pose input at execution. This is a qualitative comparison. Variation alone cannot establish that the feedback caused better performance.

**Negative results.** Early spin attempts missed the rotor or stalled. Early turn attempts jammed. Two local diagnostics failed during development, one on a missing file and one on an unavailable simulator attribute. A replay submission failed before simulation because of a working-directory error and was rerun. No deployment errors occurred in the primary trials. The original GPU model emitted a minimum-friction warning. No overflow or nonfinite-state flags were observed during the primary pen trials. Small session counts and unequal simulation costs preclude a universal difficulty ranking. No hardware generalization or economic advantage is established.

## Next experiment and scientific review

Investigate the GPU variability with controlled numerical settings and validate an additional orientation criterion against visible revolutions. Keep the original rule as a separate endpoint. Repeat under equal compute and compare numerical optimization of a fixed structure with unrestricted structural search. Should comparisons match elapsed discovery time, total simulated interaction, or both? What minimum nominal competence is necessary before introducing hardware variation?

## Independent follow-up starting 30 December

**Question.** Can a fresh solver reproduce nominal competence, and how much does a controller need observations specific to the current start? A high score could arise from a reusable motion that works on many starts.

**Design recorded before the new submissions.** One new Spin session and one new tongs session, each with a fresh context and assignment files matching the first study. Neither receives hints, demonstrations, existing code for the task, earlier results or a scoring routine. Interaction caps remain 2 million and 100,000 commands respectively, with a 240 second time target. Freeze before drawing 64 new starts per task. Pair starts by random draw order. Compare normal execution, replay of its own actions on the identical start and playback of its partner’s actions. Hold the last command if the partner finished earlier. All replay happens after freeze, outside of discovery. Bootstrap 32 pairs to estimate the benefit of matching actions to starts. The comparison includes the influence of both initial and later observations.

**Unitree feasibility.** The unmodified published CPU evaluator uses 128 public nominal releases. Its check is separate from the original blind GPU sample. Only the three previously frozen programs enter the check. Verify the command arrays before adapting the output interface. Neither the outcomes nor the test inputs are available to new solvers. The public releases cannot establish generalization to hidden starts.

**Review questions.** Does exact replay reproduce the same decisions? If it does, can exchanging commands distinguish useful observation dependence from a broadly successful fixed motion? Does the pen scoring discrepancy persist in CPU physics?

### First follow-up result, published CPU evaluator

The check used the original 16 mm model, 100 solver iterations, all 128 published starts and the official CPU scoring function. The three frozen programs produced the same 3,000 commands as in their respective GPU trials. We checked the full arrays before changing the output format for the CPU interface. No candidate was reselected. The observer saved the axes used by the evaluator without changing its returned values.

| Program | Rule passes | Wilson 95% interval | Mean effective turns [95%] | Passes spanning a full horizontal turn |
|---|---:|---:|---:|---:|
| C1 | 0/128 | 0–2.91% | 0.254 [0.203, 0.317] | — |
| C2 | 12/128 | 5.44–15.67% | 3.369 [2.427, 4.345] | 0/12 |
| C3 | 0/128 | 0–2.91% | 0.134 [0.112, 0.156] | — |

Across the 12 numerical passes, the largest unwrapped horizontal azimuth span was 0.469 turns or less, sampled at 5 ms. The numerical score and this rotation diagnostic also disagree under the original CPU evaluator. This is evidence against attributing the discrepancy solely to GPU execution. It leaves out-of-plane rotation and contact sensitivity open. No physics errors were recorded. Mean intervals resample starts 5,000 times. Uncertainty assumes these public cases represent the release distribution. Neither comparison with the different GPU starts nor repeat use of the public sample identifies a backend effect.

The run took 45 seconds on 16 allocated cores and consumed 510.6 CPU seconds. Incremental API and rented cloud spending was zero. A next test should pair backend-specific rollouts using identical initial physics states and compare changes in contact timing before making claims about simulator differences. Which independent measure of full rotations should qualify a physical success?

### Fresh submissions and the value of matching observations

Scores use 64 starts per task. The last column subtracts exchanged playback from normal execution. Intervals on differences use 32 paired clusters and 5,000 bootstrap resamples. Rates use Wilson intervals. Mean score intervals resample the 64 original starts.

| New session | Normal score [95%] | Passes | Pass rate [95%] | Same playback | Exchanged playback | Paired gain [95%] |
|---|---|---|---|---|---|---|
| Spin A4 | 0.932 [0.922, 0.942] | 64/64 | 1.000 [0.943, 1.000] | 0.932 | 0.002 | 0.931 [0.922, 0.939] |
| Tongs D4 | 0.906 [0.828, 0.969] | 58/64 | 0.906 [0.810, 0.956] | 0.906 | 0.438 | 0.469 [0.297, 0.625] |

**Spin A4.** 8 version files, 4,318 candidate evaluations, 7,851 development rollouts and 1,938,347 commands. The last recorded stage ended around 152 s. The frozen program used 990 bytes and median execution took 1.93 µs per action. Exact playback changed 0 scores and 0 episode lengths. Normal execution beat exchanged playback on 64 starts and lost on 0. There were 0 commands outside declared limits across the three conditions. At a mean reward threshold of 0.90, 58/64 episodes passed.

**Tongs D4.** 6 version files, 20 candidate evaluations, 168 development rollouts and 43,049 commands. The last recorded stage ended around 147 s. The frozen program used 1,292 bytes and median execution took 18.45 µs per action. Exact playback changed 0 scores and 0 episode lengths. Normal execution beat exchanged playback on 31 starts and lost on 1. There were 0 commands outside declared limits across the three conditions. Across 64 normal trials, 64 made contact, 62 met the grasp proxy, 61 retained it for 25 steps, 64 displaced the tool and 64 achieved a first squeeze.

The follow-up has 5 closed CPU jobs, 1,171.5 CPU seconds, 3,108 allocated core seconds and 0 failed jobs. This includes the CPU pen check. Additional GPU, paid API and cloud spending were zero. Exact token counts are unavailable.

[Paired results](../tables/hl_followup.csv) · [Stage measurements](../tables/hl_followup_learning.csv)

Matching can matter even for a program that never stores experience between episodes. Differences can reflect initial observations, feedback later in the motion or differences in how long a trace ran. The comparison does not isolate these mechanisms. The next ablation should independently withhold initial and subsequent observations. One additional context per task does not identify variability across model families.

![Matched and exchanged playback](../figures/hl_playback.png)

### Observed difficulty and failure audit

Spin’s first two versions scored below 0.004 on their development samples. The first full qualifying episode was recorded by 67 seconds at rollout 4,013, including truncated search runs. The first reported stage mean above 0.90 arrived at 152 seconds. The final development mean was 0.928 on 54 starts. A4 passed 64/64 under normal execution and 0/64 on exchanged commands. Its first action already varied across starts, leaving initial and later feedback confounded.

Tongs failed to meet the full criterion in its first three versions. Its first qualifying trial occurred at rollout 31, within a batch completed around 104 seconds. The last version succeeded on 39 of 40 development starts. Timing is approximate, and both solvers stopped early. Development trials used varying sample counts and included short exploratory trajectories.

A post-hoc state-machine audit repeated all 64 tongs starts under normal command playback and exchanged playback. All 128 scores and episode lengths were reproduced. Normal execution failed four times before three pinches and twice because the required lift never followed. On exchanged playback these counts were 30 and six. No case failed solely because an adequate lift was too short. Exchanged playback held the final command past the donor’s termination in 48 trials. This limits a causal interpretation of the difference.

All 64 initial robot observations for tongs were identical. The commands differed only after execution had begun. Therefore the matching effect here involves information acquired during the episode. The program starts with fresh state each time. These results do not demonstrate persistent learning or cross-task transfer. A useful next comparison is a frozen policy with the same initial observation and controlled availability of later sensor readings.
