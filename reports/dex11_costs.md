# Discovery and execution costs

## Does competence require long deployment inference?

The deployed programs act without model calls. These are simulated, privileged state tasks with no direct comparison to models operating on images. We measure elapsed discovery, CPU and control time separately.

Across the 11 first frozen discoveries, agents submitted 250 batches covering 157 distinct source artifacts within tasks, 1,365 development episodes and 627,069 control steps. The workers recorded 6,424.5 CPU seconds. Time between request and worker start summed to 8,346.5 seconds, including scheduling and startup. Times sum across agents. The median observed interval through selection or last worker return was 33.6 minutes. These endpoints omit unrecorded reasoning outside the window.

The 44 verified first-pass batches used 2,311,494 commands and 22,389.0 CPU seconds. These measurements exclude discovery and separate audits. We used no GPU or additional paid API service. Inference usage and cost remain unknown.

Through 19:41 UTC on January 1, the scheduler recorded 705 finished worker allocations. They used 15.86 allocated core hours and 15.33 measured CPU hours across experimental stages. These totals overlap with the detailed study costs. Twelve allocations stopped during initial loading or data validation before a usable rollout. We retained all twelve. Running workers and model inference are outside this snapshot.

For the first 11 controllers, median action times ranged from 51.2 to 657.8 microseconds and the largest task-level 95th percentile was 1404.9 microseconds. The native control period is 20,000 microseconds. Action timing excludes communication and physics. Worst-case timing remains unknown.

The [discovery table](../tables/dex11_discovery_runs.csv) reports each independent first attempt. Distinct sources are counted by content. Normalized syntax trees ignore numerical constants. Neither count measures conceptual novelty. Candidate evaluation includes runs that failed physically. A simulator or execution error is separate from a missed goal. The table excludes unsubmitted drafts, incomplete sessions, engineering follow-ups and offline validation. Queue and setup time can absorb a substantial part of an agent's elapsed budget.

The [evaluation table](../tables/dex11_evaluations.csv) sums CPU and elapsed episode time by condition. It excludes queueing, later audits and analysis. A worker CPU second is a resource measure, not a monetary price. No performance-matched alternative or known model bill is available for a break-even estimate. We will compare paired candidate checkpoints and quantify how much discovery was spent after the first viable submission. Should future budgets separate solver time from waiting for a simulation slot?

## Follow-up workloads

The first five object-feedback tests used 689,239 control steps and 7,552.7 CPU seconds. Arm interventions used 255,407 control steps and 2,628.6 CPU seconds, independent physics 569,883 control steps and 6,855.9 CPU seconds, density tests 124,937 control steps and 879.9 CPU seconds and sensing components 134,493 control steps and 1,752.5 CPU seconds. These episode totals exclude additional audit workers. We used no GPU or separately billed API service. Inference costs remain unknown. As of January 1 at 20:04 UTC, 839 settled allocations had used 73,856 allocated core seconds and 71,371.8 measured CPU seconds across the campaign. These totals overlap the episode counts. Fourteen allocations ended unsuccessfully, including the two interrupted sham-control checks. Those failed before any commands and were retained. We completed the missing control on all four starts after correcting the environment selection error. Pending and active work is excluded.

## Additional engineering and rediscovery

The engineering assembly study used 30,366 additional discovery commands after 52,484 inherited commands. Its two matched nominal evaluations used 79,248 commands and 997.3 CPU seconds. The longer Hanoi puzzle added 29,843 discovery commands including qualification. The tongs engineering screen used 58,992 commands. No GPU or separate paid model service was used. Model usage and economic cost remain unknown. The [discovery table](../tables/dex11_discovery_runs.csv) includes both search and additional fixed validation time through the last activity. The selection file write time can include retrospective bookkeeping. Elapsed time alone does not measure reasoning. Paired parent replays incur evaluation cost only.

## Fixed alternatives to calibration

The 550 validation trials added 238,378 commands and 1,892.9 measured CPU seconds. The 20 diagnostic replays added 8,295 commands and 28.2 CPU seconds. Worker times exclude scheduling, verification outside replay and inference. The physical assembly audit replayed 15,852 commands in 96.1 CPU seconds. The paired tablet study, its fixture rotation check and four additional error interventions together used 366,725 commands and 5,615.4 CPU seconds. The engineering revision added 20 distinct files in 24 submissions, 185 development episodes, 36,380 commands and 567.9 worker CPU seconds.

At 20:51 UTC on January 1, completed or otherwise settled campaign allocations totaled 113,588 allocated core seconds and 109,889.9 measured CPU seconds, including 14 unsuccessful workers across preflight and instrumentation. This cumulative figure includes science and verification jobs. It overlaps the worker measurements above. No GPU was allocated and no separately paid API was used. Model calls, tokens and inference cost are unknown.

## Timing and feedback tests

Checkpoint testing used 40 distinct files on 640 starts, 519,710 control steps and 5,619.2 worker CPU seconds. Feedback testing used 1,980 replays, 1,481,852 steps and 15,730.7 worker CPU seconds. Each count is incremental to the original discovery and release tests.

The new replication checks cover three nominal and dynamics pairs, plus three pairs of measurement conditions. These 1,200 additional episodes consumed 589,464 commands and 6,621.6 worker CPU seconds, excluding diagnostic replay. The hammer contact verification added 192.9 CPU seconds.

At 21:20 UTC on January 1, settled campaign allocations totaled 140,882 allocated core seconds and 136,331.2 measured CPU seconds across 1,343 allocations, including 14 unsuccessful workers. These cumulative totals overlap the component counts above. No GPU or additional paid API was used. Model use and inference costs are unknown.

## Two passes, physical verification and combined shifts

Across the first two controlled passes, 22 discovery sessions used 1,355,933 development commands and 14,329.2 worker CPU seconds. The 2,600 newly reported follow-up trials used 1,344,512 commands and 14,366.6 CPU seconds. These totals include the 400 matched tablet evaluations.

Handheld engineering added 16 distinct files in 25 submissions, 124 development episodes, 60,177 commands and 691.6 worker CPU seconds. Its inherited controller used 12 distinct files in 21 submissions, 119 development episodes, 25,103 commands and 356.8 worker CPU seconds. The matched tablet comparisons used 136,605 commands and 1,982.3 worker CPU seconds. The 40 tablet force replays added 13,460 commands and 191.3 CPU seconds.

The post hoc audit of 400 traces included 8,880 replay commands and used 110.4 worker CPU seconds. An initial check halted before replay because the object mask omitted child bodies. We retained the failure, included the whole camera and checked it against the simulator.

The board experiment ran 360 trials, 181,432 commands and 3,018.2 worker CPU seconds. The revision added 5 distinct files in 8 submissions, 34 development episodes, 15,714 commands and 248.7 worker CPU seconds to the inherited 15 distinct files in 23 submissions, 126 development episodes, 69,986 commands and 1,185.2 worker CPU seconds.

Layout engineering added 8 distinct files in 15 submissions, 38 development episodes, 29,843 commands and 594.9 worker CPU seconds to the original 15 distinct files in 23 submissions, 126 development episodes, 69,986 commands and 1,185.2 worker CPU seconds. The 416 custom trials used 277,091 commands and 4,581.8 CPU seconds.

The 576 combined stress evaluations used 155,927 commands and 1,780.5 worker CPU seconds.

At 22:00 UTC on January 1, settled campaign allocations totaled 174,172 allocated core seconds and 168,565.6 measured CPU seconds across 1,642 allocations, including 15 unsuccessful workers. The cumulative allocation totals overlap the component counts. No GPU or separately paid API was used. Model token counts and inference costs are unknown.

## Additional manipulation objectives and complete search histories

Mouse development used 160 distinct files, 117,202 executed commands and 118,983 charged against the cap, including 140 supplementary search trials and three passive probes. We measured 981.5 worker CPU seconds outside the passive probes. The force check used 23,109 commands and 217.6 CPU seconds.

Watering used nine distinct programs across 18 development batches, 424 episodes, 107,681 commands and 1,000.9 CPU seconds. The physics check used 9,801 replay commands and 76.7 CPU seconds.

The 20 newly listed engineering and matched baseline cells used 875,717 commands and 8,484.3 worker CPU seconds on 2,000 episodes.

Scoring 157 distinct files on eight starts each required 961,836 commands and 9,631.6 worker CPU seconds. These are independent scoring costs outside discovery.

Mechanical verification used 22,008 replay commands and 571.4 worker CPU seconds.

At 22:28 UTC on January 1, cumulative settled allocations totaled 195,946 allocated core seconds and 189,712.1 measured CPU seconds over 1,830 scheduler records, including 17 unsuccessful records. These totals overlap the component counts. Model inference costs and tokens are unknown. No GPU or separately paid API was used.

## Sensing and instruction studies

Sensing interventions used 900 runs, 693,023 commands and 8,500.1 worker CPU seconds. The two independent signal audits used 8.3 additional CPU seconds.

These four discovery sessions used 262,871 commands and 3,921.3 CPU seconds. Their nominal and randomized tests used 323,546 commands and 4,641.2 CPU seconds. The 40 force replays used 16,019 additional commands and 154.9 CPU seconds.

The [discovery ledger](../tables/dex11_discovery_runs.csv) counts submissions through the standard interface. Three engineering sessions also used separate development probes. Their [combined costs](../tables/dex11_extra_search.csv) include both sources of work. Mouse discovery lacks a CPU measurement for three passive probes. The cost of the inherited program remains separate. Session elapsed times include waiting for simulation and do not measure model computation.

At 22:54 UTC on January 1, cumulative settled allocations totaled 220,112 allocated core seconds and 213,289.9 measured CPU seconds over 1,983 scheduler records, including 17 unsuccessful records. These totals overlap the component counts. Model inference costs and tokens are unknown. No GPU or separately paid API was used.

## Rotation, body mass and arm interventions

The mouse study used 640 trials, 454,015 commands and 3,249.0 worker CPU seconds. The watering study used 1,020 unique trials, 356,754 commands and 2,841.5 worker CPU seconds. Verification used 21.4 additional CPU seconds. Duplicate work during a repair is excluded from unique counts and included in scheduler accounting.

The 200 interventions and replay checks used 147,166 commands and 1,833.0 CPU seconds. Verifying the results and stall mechanism used 6.9 more CPU seconds.

Engineering discovery for glasses added 109,574 commands across 156 development trials and 919.6 measured CPU seconds, including the additional sensing cases in the [supplementary ledger](../tables/dex11_extra_search.csv). The original controller cost remains separate.

At 23:29 UTC on January 1, settled allocations totaled 251,707 allocated core seconds and 244,039.4 measured CPU seconds over 2,186 scheduler records. These include 17 unsuccessful records and overlap component counts. No GPU or paid API was used. Token usage and inference costs remain unknown.

## Loaded lifts, disturbances and microwave development

The January 1 snapshot at 23:51 UTC covers 2,362 settled allocations, including 17 unsuccessful records, with 276,136 allocated core seconds and 267,806.2 measured CPU seconds. These campaign totals already include the settled components below. GPU allocations and new paid API charges were zero. Token usage and model inference costs are unknown.

The bucket comparisons used 800 standard trials and 800 measurement trials, 1,019,835 commands and 8,362.0 worker CPU seconds. Trace checks used 29.7 CPU seconds and the 40 fine-grained replays used 449.7.

Paired disturbances used 400 trials, 135,179 commands and 1,602.9 worker CPU seconds. The hammer replays added 384.4 CPU seconds. Preflights and analysis are separate.

Microwave engineering used 106,052 commands over 139 development episodes, seven distinct files and 1,345.1 measured worker CPU seconds. This includes the auxiliary disturbance probes. Original discovery costs are additional.

## Additional physical, sensor and recovery checks

At 00:23 UTC on January 2, accounting covered 2,604 settled allocations, including 17 unsuccessful records. DEX11 had used 311,837 allocated core seconds and 302,639.7 measured CPU seconds. GPU use and additional paid API charges were zero. Model usage per session and inference costs are unknown. The settled experiments below are included in those totals.

The watering experiment used 576 trials, 289,053 commands and 2,382.9 measured worker CPU seconds. The trajectory checks used another 6.9 CPU seconds.

The fixed-angle comparison added 52,130 development commands and 531.1 worker CPU seconds, plus 3.0 for trajectory checks.

The four assembly conditions used 256 trials, 127,585 commands, 1,900.1 simulation CPU seconds and 4.6 analysis CPU seconds.

The mouse screen used 229 distinct program files in 464 development rollouts, 211,290 commands and 1,679.4 measured CPU seconds. These files include numerical variants of one lineage.

The four bimanual replications used 800 nominal and randomized trials, 669,925 commands and 8,647.6 measured worker CPU seconds. The added camera reconstruction used 17.5 CPU seconds. The earlier short-goal camera scores are included in these totals once.

The third watering discovery used 15 distinct files in 26 submissions, 131 development episodes, 73,816 commands and 642.2 worker CPU seconds. Its 200 nominal and dynamics tests used 116,864 commands and 1,002.8 CPU seconds. The contact audits reused 800 records and ran 28 replays with 15,979 commands. Analysis and replay used 197.4 CPU seconds.

The supervised camera revision used 94,059 commands over 118 development rollouts and 18 force replays. Across nine distinct files including the inherited motor, the workers used 1,420.3 CPU seconds. The original discovery effort is additional.

## Cost of sensor and movement tests

At 00:54 UTC on January 2, accounting covered 2,893 settled allocations, including 20 unsuccessful records. DEX11 used 358,247 allocated core seconds and 348,097.4 measured CPU seconds. No GPUs or additional paid API calls were used. Inference costs and token counts per discovery remain unknown. The costs below are components of the campaign total.

The eight paired interventions used 400 trials, 432,381 commands and 5,827.7 simulation CPU seconds. Motion reconstruction, witness checks and the shared paired analyses took 65.4 additional CPU seconds. We reused one frozen program.

The bucket comparison used 40 layouts in nine settings, 189,874 commands, 1,852.8 simulation CPU seconds and 9.0 verification CPU seconds.

Extra engineering used 109,574 commands over 156 trials and 919.6 measured worker CPU seconds, in addition to E02. The main and component tests used 824,266 commands over 928 trials, plus 36,123 commands in 40 replays. Simulation, replays and the accompanying checks used 7,028.2 CPU seconds.

The socket screen used 41,028 commands and 606.6 simulation CPU seconds. The four repeated layouts cannot support precise estimates of reliability. A failed diagnostic export was retained. A corrected calculation clipped rounding errors before converting angles and saved arrays correctly, without rerunning any trial.

Additional development of the fixed watering motion used 49,027 commands in 192 trials, with 514.5 simulation CPU seconds. The combined development budget used 101,157 of 200,000 commands.

Rechecking the four independent nominal trajectories across 400 episodes used 4.2 CPU seconds. No additional model calls were needed.

Two microwave workers stopped while constructing a native replay control before either issued an action in the affected trial. The two error records were retained. Recovery uses the same frozen actors, scene bank and intervention schedule. Claims await all eight matched reference replays.

## Primary controlled panel and audit costs

At 01:19 UTC on January 2 the scheduler accounted for 3,137 settled allocations, including 21 unsuccessful records. DEX11 used 390,910 allocated core seconds and 379,953.4 measured CPU seconds. No GPUs or additional paid API calls were used. Codex inference cost and token counts remain unknown. Individual experiment costs below overlap this total.

The 33 controlled searches used 23,386.8 worker CPU seconds. Their paired native and randomized tests used 3,568,329 commands and 38,034.3 CPU seconds. Rechecking the panel, including the alternative Hanoi readings, took 116.5 CPU seconds.

The two sensor conditions added 3,759,336 commands and 39,360.0 simulation CPU seconds for 6,600 trials. The independent packet and statistical checks consumed 85.4 CPU seconds.

The contact analysis used 0.96 CPU seconds on existing physics replays. Those replays took 556.1 CPU seconds in total. These charges overlap the earlier contact studies.

The 100 additional physics replays and checks for the third glasses program took 1,140.5 CPU seconds.

[Costs by independent discovery](../tables/dex11_controlled_cost.csv)

## Rotated puzzles, thumb compliance and tablet timing

At 01:40 UTC on January 2, DEX11 had 3,288 settled allocations, including 21 unsuccessful records. They used 417,019 allocated core seconds and 405,515.4 measured CPU seconds. No GPUs or additional paid API calls were used. Inference cost and token usage are unknown.

The combined controller occupies 5,188 source bytes. The three inherited discovery sessions used 115,543 development commands and 2,028.8 CPU seconds, counting the common parent once. Composition added no simulator search. Source assembly and checks took 0.011 CPU seconds, excluding design effort and model inference. The 1,560 trials used 1,251,606 commands and 18,869.6 worker CPU seconds. Audit and localization took 76.5 CPU seconds. The subsequent development probe used another 12,000 commands and 275.6 CPU seconds including checks.

The thumb intervention used 133,092 commands, 1,737.6 worker CPU seconds and 6.9 seconds of CPU analysis. These costs exclude discovery and the two-scene instrumentation pilot.

The 768 trials used 507,067 commands and 6,806.1 worker CPU seconds. Verification and reconstruction used 40.2 CPU seconds.

Study charges overlap scheduler accounting. Active jobs are excluded from the settled totals.

## Fixed-structure continuation and code discovery

At 02:05 UTC on January 2, DEX11 had 3,480 settled allocations, including 22 unsuccessful records. They used 441,627 allocated core seconds and 429,408.0 measured CPU seconds. No GPUs or additional paid API calls were used. Inference cost and token usage are unknown.

From minutes 5 to 15 the agents made 75 submissions with 55 new sources, 42 distinct new syntax patterns across tasks, 418 development episodes, 219,308 commands and 2,394.3 measured CPU seconds. Numerical search tested 59 programs including the ten seeds, with 109 episodes, 106,878 executed commands, 111,866 charged and 1,034.3 CPU seconds. Five failed episodes were charged full horizons. Two additional numerical restarts per single-arm task used 101 programs, 173 episodes including six failures, 151,931 executed commands, 157,218 charged and 1,246.8 CPU seconds. Evaluation used 46 distinct versions within tasks, 1,472 starts including repeats across programs, 1,212,194 commands and 11,064.3 CPU seconds. The audit and statistical analysis used 238.9 more CPU seconds, including 23,584 replay commands. These totals exclude common prefix discovery and overlap campaign accounting.

## Camera reference, grip and imaging

At 02:31 UTC on January 2, DEX11 had 3,642 settled allocations, including 24 unsuccessful records. They used 468,131 allocated core seconds and 455,230.8 measured CPU seconds. No GPUs or additional paid API calls were used. Inference cost and token usage are unknown.

The three parent discoveries used 239,760 development commands and 3,426.1 CPU seconds combined. The engineering search for a supporting grip added 94,059 commands and 1,420.3 CPU seconds including 18 development replays. The two additional reference corrections used no simulator search. Evaluation of 1,600 episodes used 1,266,289 commands and 17,739.2 CPU seconds. One hundred support replays used 77,667 commands and 1,175.7 CPU seconds. Scoring and load checks added 70.8 CPU seconds. Discovery reasoning cost and token totals are unavailable. The optical replay used 76,774 commands and 1,118.7 worker CPU seconds across 121 verified receipts including one extra feasibility trial. Verification added 1.7 CPU seconds. This excludes startup and partial work on two failed display workers, which remain in the separate allocation log.

Study charges overlap scheduler totals. The snapshot omits work still running at that time.

## Object displacement and height sensing

At 02:56 UTC on January 2, DEX11 had 3,842 settled allocations, including 24 unsuccessful records. They used 494,549 allocated core seconds and 480,875.3 measured CPU seconds. No GPUs or additional paid API calls were used. Inference cost and token usage are unknown.

The parent discovery used 9 distinct files in 12 submissions, 60 development episodes, 38,830 commands and 364.9 worker CPU seconds. The revision added 16 development batches with seven distinct programs, 139 episodes, 106,052 commands and 1,345.1 measured CPU seconds. The 800 standard evaluations used 592,000 commands and 7,544.7 CPU seconds. The 1,440 custom evaluations and eight replays used 1,218,760 commands and 14,095.6 CPU seconds. Physical verification added 89.5 CPU seconds. Two interrupted replay workers remain in scheduler accounts. No further model calls occurred during deployment. Offline reasoning cost and tokens are unknown. The timing alternatives consumed 129 development episodes, 101,608 commands and 1,224.6 measured worker CPU seconds, plus 2.7 seconds for verification.

The height screen used 330 development episodes, 168,664 commands and 1,810.6 simulation CPU seconds plus 5.8 seconds to check the physical outcomes. The controlled scene comparison added 176 episodes, 4,400 commands and 66.4 CPU seconds. These reuse existing motor programs or simple rest commands. The first 64 calibration probes used 12,848 commands and 207.6 worker CPU seconds, excluding wrapper and audit overhead.

Stage costs overlap campaign totals. The allocation snapshot omits work still running at that time.

## Estimator transfer and rendering

At 03:24 UTC on January 2 the earlier DEX11 study had 4,004 settled allocations, including 24 unsuccessful records, with 521,746 allocated core seconds and 507,271.4 measured CPU seconds. New sensor and vision preflights are separate. The three transfer tests used 900 trajectories, 528,380 commands and 6,885.3 measured CPU seconds including loaded strike replays. Verification added 81.3 CPU seconds. The 72 development probes used 37,059 commands and 265.4 worker CPU seconds. The second hammer panel used 1,000 trials, 444,137 commands and 3,808.6 worker CPU seconds, plus 1,383.9 CPU seconds for verification including replays. The matched clock and lift versions requested 2.44 measurements per trial on the original motor and 3.25 on the revised one. Stale hold averaged 6.85 and 8.72 because failures often ran longer. There was no separate paid service or GPU use. Historical motor development is separate. Token counts and inference cost are unknown. Rendering preflight used 115.1 worker CPU seconds across 24 short sequences. The 96 subsequent development images used 63.8 CPU seconds. The sensor broker pilot used 1,600 commands and 18.33 CPU seconds. Startup costs and per-step costs are distinct.

## Twelve-hour review

DEX11 through 04:01 UTC on January 2 had 4,181 settled allocations including 24 unsuccessful, 553,141 allocated core seconds and 537,903.9 measured CPU seconds. The integrated sensing study through 04:01 UTC separately recorded 9,580 settled core seconds and 9,152.5 measured CPU seconds. These totals include completed retries where accounted. GPU use and additional API payments remained zero. Model tokens and the cost of inference are unknown.

Assembly used 700,914 actions and 10,136.9 simulation CPU seconds. The single-layout diagnostic added 5,406 actions and 90.1 CPU seconds. Hanoi used 502,671 actions and 8,758.8 CPU seconds. The two observation pilots used 97,351 and 71,560 commands, with 1,085.5 and 651.8 rollout CPU seconds respectively. They include sensor communication where used. Image estimates used 2.54 CPU seconds including successful scoring, excluding rendering and the failed serialization pass. These selected costs are included in the ledger as allocations settle. Do not add them a second time. The visual preflight and outcome screens measure different parts of the pipeline. A cost advantage requires comparable physical performance.

## Camera, timing and grip studies

Accounting retrieved January 2 at 04:32 UTC records 4,255 settled dexterity allocations including 24 unsuccessful, 567,215 allocated core seconds and 551,645.2 measured CPU seconds. The integrated sensing study separately recorded 13,731 settled core seconds and 13,157.0 measured CPU seconds at 04:32 UTC. Accounting lags completed work. No GPU allocations or new paid API charges. Token use and model inference cost are unknown.

Across these six panels, 1,864 executions used 1,255,054 commands and 13,737.6 measured rollout CPU seconds. Audit, rendering and offline image fitting are separate. The panel totals overlap the scheduler ledger and should never be added to it. The first-frame RGB arm had zero audited completions. Its cost per physical completion cannot be estimated as finite. A causal timing advantage and a performance-matched economic comparison remain open. [Cost by study](../tables/dex11_physics_costs.csv)

## RQ3. What does a measurement save?

The 33 searches used 2,136,495 development commands. The median selected program contained 3,565 source bytes. The median of the 33 nominal per-program median action times was 173.4 microseconds. Accounting retrieved January 2 at 04:49 UTC records 4,390 settled dexterity allocations including 24 unsuccessful, 584,059 allocated core seconds and 567,924.1 measured CPU seconds. The integrated sensing study separately recorded 22,774 settled core seconds and 21,923.5 measured CPU seconds at 04:49 UTC. Accounting lags completed work. No GPU allocations or new paid API charges. Token use and model inference cost are unknown.

The two observation experiments used 2,610,495 commands and 26,609.8 rollout CPU seconds across 3,192 executions. These are components of the scheduler ledger. Offline discovery and audits are separate. The microwave intervention reduced the rate for one object while other channels stayed live. The observation interface emulates sparse delivery. It does not meter physical sensor power or demonstrate the same proportional reduction in total system cost. [Rollout ledger](../tables/dex11_timing_costs.csv)

## What did the extra grasp requirement cost?

The short and expanded goals used 524,862 and 636,916 development commands and 7,488.5 and 9,382.3 measured worker CPU seconds. Median time to last recorded activity was 1,853 and 2,407 seconds. These include queue exposure. Median source size rose from 3,534.5 to 4,623.5 bytes. Median controller action latency across program medians rose from 389 to 544 microseconds. [Randomized instruction comparison](dex11_instruction.md)

One source-only assembly observer is frozen. Its 45-minute session received 12,039 commands of development feedback before the deadline. Four distinct programs were tried. The sixth batch returned after selection and is charged separately. [Observer development costs](../tables/dex11_source_observer_budget.csv)

Accounting retrieved January 2 at 05:12 UTC records 4,453 settled dexterity allocations including 24 unsuccessful, 589,496 allocated core seconds and 573,169.6 measured CPU seconds. The integrated sensing study separately recorded 29,638 settled core seconds and 28,612.6 measured CPU seconds at 05:12 UTC. Accounting lags completed work. No GPU allocations or new paid API charges. Token use and model inference cost are unknown.

## Fresh calibration versus fixed control

The 1,792 evaluations used 1,086,917 commands and 11,870.5 simulation CPU seconds. Each active or sham probe took 239 commands (4.78 simulated seconds) inside the native horizon. Development used 95,520 commands in the earlier study. Neither allocated CPU time nor model access is economically free. [Paired evaluation](dex11_touch.md) · [Failed camera evaluation costs](../tables/dex11_camera_interruption.csv)

January 2 accounting at 05:23 UTC recorded 4,475 settled dexterity allocations including 24 unsuccessful, 591,580 allocated core seconds and 575,170.2 measured CPU seconds. The integrated sensing study separately recorded 33,716 settled core seconds and 32,574.5 measured CPU seconds at 05:23 UTC. Accounting lags completed work. No GPU allocations or new paid API charges. Token use and model inference cost are unknown.

## Separating position from orientation

The 72 new assembly trajectories cost 39,532 commands and 422.88 worker CPU seconds plus 38.09 verification CPU seconds. Four forecasts on the archived movement added 2.57 CPU seconds and no simulations. The two matched image fits on 24 stored frames took 3.40 CPU seconds including verification. No new images were rendered. Counting the 12 old scenes again would overstate the number of independent layouts. [Pose information and image localization](dex11_sparse_pose.md)

January 2 accounting at 05:36 UTC recorded 594,464 settled dexterity core seconds and 577,970.0 measured CPU seconds. The integrated sensing experiments recorded 39,719 settled core seconds and 38,421.9 measured CPU seconds at 05:36 UTC. These totals lag live work. No additional paid API charges or GPU allocations in either study. Model token counts and inference costs are unknown.

## Continuing numerical search under the original command ceilings

Numerical development tried 376 programs including starting versions in 748 episodes, with 57 execution failures. Actual usage was 574,015 commands (87.8% of the ceiling) and 5,818.3 simulation CPU seconds. Charging failed episodes a full horizon brought consumption to 632,063 of 653,841 commands (96.7%). The agent window had 246 submissions, 1,258 development episodes, 653,841 recorded commands and 6,860.7 CPU seconds. Both inherit the first five minutes. Model token and inference costs are unknown. [Outcomes and audit](dex11_continuation.md)

January 2 at 05:45 UTC. Dexterity accounting includes 596,558 settled core seconds and 579,977.1 CPU seconds. The integrated sensing experiments recorded 43,580 settled core seconds and 42,178.2 CPU seconds at 05:45 UTC. Totals lag current work. No additional paid API charges or GPU allocations in either campaign.

## Predicting through delay and spending camera readings

The delay test cost 359,559 commands, 2,754.70 worker CPU seconds and 1,976.25 checking CPU seconds including impact replay. The geometric reanalysis used 17.38 additional CPU seconds. The camera diagnosis used 53,260 commands and 579.05 plus 118.79 checking CPU seconds. Its first images came from the earlier cache. Microwave timing used 194,936 commands and 2,074.66 plus 89.13 checking CPU seconds. These are measured batch components. Historical discovery, image acquisition, queuing and unobserved reasoning costs are separate. [Methods](dex11_lift.md)

January 2 at 05:58 UTC. Dexterity accounting covers 599,440 settled core seconds and 582,751.0 CPU seconds. The sensing campaign recorded 47,640 settled core seconds and 46,095.4 CPU seconds at 05:58 UTC. Accounting lags running jobs. No GPU allocation or additional paid API use for these studies.

## Bimanual engineering follow-ups

Tablet engineering used 58,346 development commands in 165 trials beyond the inherited motor and filtering studies. The 960 test trials used 445,082 commands, 5,890.14 CPU seconds and 39.38 more for scoring. The 780 puzzle trials used 660,751 commands, 10,644.17 CPU seconds and 64.19 more for scoring. An additional check of the same 1,740 trials used 25.52 CPU seconds. Inherited exploration, queue time and unobserved model costs are separate. [Methods](dex11_contact.md)

January 2 at 06:13 UTC. Dexterity totals cover 603,147 settled core seconds and 586,278.1 CPU seconds. Sensing experiments recorded 54,568 settled core seconds and 52,783.1 CPU seconds as of 06:13 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Independent assembly observers

The three searches used 67,221 commands over 157 episodes and 785.78 worker CPU seconds. That includes 3,539 commands from two late batches that could not change the selected programs. Causal replay used 89.62 additional CPU seconds. The original motors and the engineering baselines have separate development costs. Token counts and the monetary value of inference are unknown. [Detailed budgets](dex11_source_observers.md)

January 2 at 06:23 UTC. Dexterity totals cover 607,147 settled core seconds and 590,162.1 CPU seconds. Sensing experiments recorded 61,967 settled core seconds and 59,955.7 CPU seconds as of 06:23 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Monitoring and delivery cost

Rechecking 200 glasses trials at every physics step used 2,349.08 CPU seconds. The 672 watering trials used 1,760.54 CPU seconds and 1,936.75 for full replay including the pilot replays. The new bucket panel used 3,082.00 CPU seconds for 480 trials. These are overlapping accounting categories with earlier reports. The cost table separates executed commands from replays and analysis. Discovery, waiting and model costs are separate. No measured model price or deployment break-even is available. [Physical measurement tests](dex11_contact_sampling.md)

January 2 at 06:37 UTC. Dexterity totals cover 612,675 settled core seconds and 595,492.9 CPU seconds. Sensing experiments recorded 70,890 settled core seconds and 68,621.9 CPU seconds as of 06:37 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Two-frame ego vision

The renderer investigation and the two hammer development panels used 685.43 settled CPU seconds, including 11.58 seconds for the interrupted first check and its dependent jobs. The separate reset study used 156.11 CPU seconds. Total allocation was 933 core seconds. The figures include verification. They exclude original motor discovery and earlier image fitting. No additional paid service or GPU was used. Codex token counts and monetary cost are unavailable. [Latency and reproduction](dex11_hammer_vision.md)

January 2 at 06:50 UTC. Dexterity totals cover 617,431 settled core seconds and 600,083.2 CPU seconds. Sensing experiments recorded 79,417 settled core seconds and 76,905.7 CPU seconds as of 06:50 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Bucket engineering and verification

The bucket search used 145,247 simulation commands across 282 attempted trials and 13,750 more commands to verify 26 saved action sequences. Total use was 158,997 of 160,000 commands, 1,468.08 CPU seconds and 1,550 allocated core seconds across 29 workers. Costs include failures and verification. Original discovery is separate. Model usage and its monetary equivalent are unknown. No new paid services or GPU allocation. [Development search](dex11_bucket_grip.md)

January 2 at 07:17 UTC. Dexterity totals cover 628,363 settled core seconds and 610,679.4 CPU seconds. Sensing experiments recorded 104,368 settled core seconds and 101,087.4 CPU seconds as of 07:17 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Mouse perception and contact verification

Two separate 12-layout development panels used 84 simulated trials. Geometry fitting reused the first panel. The audit replayed all 84 paths at physics resolution. These stages consumed 1,571.97 settled CPU seconds across 1,697 allocated core seconds, including six unsuccessful verifier allocations. The two-image condition received 21 images across 12 starts. Computing resources and the earlier motor development are distinct costs. No GPU or additional paid API was used. Model usage and monetary cost remain unknown. [Timing and outcomes](dex11_mouse_vision.md)

January 2 at 07:26 UTC. Dexterity totals cover 631,522 settled core seconds and 613,754.4 CPU seconds. Sensing experiments recorded 110,866 settled core seconds and 107,385.0 CPU seconds as of 07:26 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Sensing under unexpected forces

The microwave and assembly pilots used 4,891.34 CPU seconds and 4,991 allocated core seconds including verification and diagnostics. The 370 microwave records include ten matched no-force references. All 64 assembly trajectories were replayed to verify physics. There were no new paid API calls or GPU allocations. Discovery costs for the inherited programs are separate and inference costs are unknown. [Measurement and cost](dex11_sensing_events.md)

January 2 at 07:31 UTC. Dexterity totals cover 634,004 settled core seconds and 616,174.8 CPU seconds. Sensing experiments recorded 115,870 settled core seconds and 112,236.8 CPU seconds as of 07:31 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Cost of a second hammer image

The two hammer studies used 3,322.91 CPU seconds and 3,651 allocated core seconds in 130 allocations, including auditing. Summed eligible queue time was 2,130 seconds across jobs. No GPUs or additional paid APIs were used. The inherited motor discovery and visual engineering costs are separate. Model inference costs are unknown. [Per-completion costs](dex11_strike_images.md)

January 2 at 07:35 UTC. Dexterity totals cover 634,967 settled core seconds and 617,101.0 CPU seconds. Sensing experiments recorded 117,290 settled core seconds and 113,604.9 CPU seconds as of 07:35 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Paired intervention cost

The two completed studies and the hammer integration check used 11,262.33 CPU seconds and 11,597 allocated core seconds. The invalid first camera study separately used 1,993.13 CPU seconds and 2,080 core seconds, already recorded. There were no GPUs or additional paid API calls. Historical program discovery and unknown model costs are separate. [Measurements](dex11_selective_feedback.md)

January 2 at 07:43 UTC. Dexterity totals cover 638,450 settled core seconds and 620,498.3 CPU seconds. Sensing experiments recorded 125,695 settled core seconds and 121,831.4 CPU seconds as of 07:43 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Saved-image audit

Localization, the 32 live trials, optical replay and offline fitting used 1,017.21 CPU seconds and 1,070 allocated core seconds. No new paid API or GPU was used. The original motor, shared reset images and historical development have separate costs. Model inference cost is unknown. [Exposure and fit costs](dex11_lens.md)

January 2 at 07:47 UTC. Dexterity totals cover 638,999 settled core seconds and 621,029.0 CPU seconds. Sensing experiments recorded 127,979 settled core seconds and 124,065.1 CPU seconds as of 07:47 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Camera timing and reuse

The 40 hammer and 16 camera trials, shared calibration fit and checks used 870.61 CPU seconds and 922 allocated core seconds across 15 allocations. Eligible queue time summed to 325 seconds. The 16 development exposures used to fit the calibration came from the earlier camera studies. Inference costs are unknown. No GPUs or additional paid APIs were used. [Sensing tradeoffs](dex11_exposure.md)

January 2 at 07:55 UTC. Dexterity totals cover 642,352 settled core seconds and 624,311.2 CPU seconds. Sensing experiments recorded 135,021 settled core seconds and 130,958.0 CPU seconds as of 07:55 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Tablet timing controls

The timing experiment used 5,063.74 CPU seconds and 5,242 allocated core seconds, including 45,967 pilot and 269,484 main-study commands. It includes the failed preflight verifier and its repair. Inherited program discovery and earlier engineering are separate. No additional paid API or GPU was used. Model inference cost is unknown. [Paired evidence](dex11_tapping.md)

January 2 at 07:59 UTC. Dexterity totals cover 643,604 settled core seconds and 625,529.6 CPU seconds. Sensing experiments recorded 137,138 settled core seconds and 133,015.5 CPU seconds as of 07:59 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Reusing a height estimate

Calibration reuse used 6,386.15 CPU seconds and 6,588 allocated core seconds across the registered experiment and integration attempts. This includes a preflight manifest failure before any simulated episode. No GPU or added API charge. Model tokens, inference costs and a monetary break-even remain unknown. [Marginal and joint costs](dex11_reuse.md)

January 2 at 08:10 UTC. Dexterity totals cover 646,786 settled core seconds and 628,613.6 CPU seconds. Sensing experiments recorded 143,551 settled core seconds and 139,245.4 CPU seconds as of 08:10 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Assembly trigger timing

The assembly trigger pilot used 107,270 executed commands plus replay checks, 2,759.74 measured CPU seconds and 2,815 allocated core seconds. No GPU use or additional paid API calls. Historical motor and observer discovery costs are separate. Inference costs and token usage remain unknown. [Timing and insertion](dex11_trigger.md)

January 2 at 08:17 UTC. Dexterity totals cover 649,317 settled core seconds and 631,064.8 CPU seconds. Sensing experiments recorded 149,176 settled core seconds and 144,758.6 CPU seconds as of 08:17 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Finger measurement precision

The tablet diagnostic used 5.78 CPU seconds and 9 allocated core seconds to examine existing records. No new actions, GPU allocation or paid model calls. The original trials are charged separately in the preceding timing study. [Diagnostic](dex11_joint.md)

January 2 at 08:25 UTC. Dexterity totals cover 651,938 settled core seconds and 633,619.7 CPU seconds. Sensing experiments recorded 155,247 settled core seconds and 150,670.7 CPU seconds as of 08:25 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Closed-loop finger noise

The closed-loop pilot used 31,664 commands, 542.43 CPU seconds and 557 allocated core seconds including verification. No GPU allocation or additional paid model calls. Discovery costs are separate. Inference usage remains unknown. [Diagnostic](dex11_precision.md)

January 2 at 08:39 UTC. Dexterity totals cover 656,200 settled core seconds and 637,764.8 CPU seconds. Sensing experiments recorded 164,358 settled core seconds and 159,550.6 CPU seconds as of 08:39 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Which measurements matter?

The paired study used 2,100 episodes, 1,438,600 actions, 14,733.59 CPU seconds and 15,136 allocated core seconds. Across 111 allocations, eligible queue time summed to 2,578 seconds, overlapping across workers. No new agent search, paid API calls or GPU allocations. Historical inference costs remain unknown. [Diagnostic](dex11_channel.md)

January 2 at 08:45 UTC. Dexterity totals cover 659,000 settled core seconds and 640,505.9 CPU seconds. Sensing experiments recorded 168,606 settled core seconds and 163,703.6 CPU seconds as of 08:45 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Short contact histories

The filter pilot and its verification used 56,471 commands, 860.87 CPU seconds and 880 allocated core seconds. Existing controllers are inherited. No new paid API or GPU use. Agent inference usage and economic cost are unknown. [Diagnostic](dex11_smooth.md)

January 2 at 08:52 UTC. Dexterity totals cover 661,692 settled core seconds and 643,125.3 CPU seconds. Sensing experiments recorded 172,037 settled core seconds and 167,053.9 CPU seconds as of 08:52 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Hammer measurement groups

The pilot used 56 episodes and 24,664 commands. Computing a mean from archived paths, simulation and verification cost 382.03 CPU seconds and 404 allocated core seconds. Six allocations accrued 365 seconds of eligible queue time in total. No additional GPU or paid model use. Earlier motor and example collection costs are excluded. Model usage remains unknown. [Diagnostic](dex11_masks.md)

January 2 at 08:58 UTC. Dexterity totals cover 663,993 settled core seconds and 645,330.8 CPU seconds. Sensing experiments recorded 175,056 settled core seconds and 169,978.6 CPU seconds as of 08:58 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Search and screening cost

The retry analysis reuses 33 historical searches and their validation records. There are no new simulation commands. The three-try role scenario includes 1,053,432 development commands, 877,216 validation commands and 12,672 measured discovery worker CPU seconds on average. Counts are rounded separately. These scenario costs overlap the original expenses. Model inference cost is unknown. [Diagnostic](dex11_effort.md)

January 2 at 09:05 UTC. Dexterity totals cover 666,569 settled core seconds and 647,818.0 CPU seconds. Sensing experiments recorded 180,458 settled core seconds and 175,258.7 CPU seconds as of 09:05 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Selective assembly measurement

Simulation and verification of 24 pilot episodes with 12,818 commands used 238.22 CPU seconds and 248 allocated core seconds. The five allocations accrued 1,931 eligible queue seconds in total. The noise check used 2.03 more CPU seconds and four allocated core seconds after a 665-second queue. The fixed-schedule lottery and noise check add no physical trials. Earlier motor and observer discovery are excluded. No GPU time or new paid inference. Model usage and dollar cost are unknown. [Analysis](dex11_decision.md)

January 2 at 09:12 UTC. Dexterity totals cover 668,197 settled core seconds and 649,363.7 CPU seconds. Sensing experiments recorded 187,927 settled core seconds and 182,569.3 CPU seconds as of 09:14 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Microwave timing

The 448 simulations took 356,456 commands. Simulation, independent replay and verification used 4,684.57 CPU seconds and 4,873 allocated core seconds across 65 allocations. Eligible queue times summed to 1,338 seconds. No new paid model use or GPU time. Prior program discovery, model tokens and inference costs are outside these measurements. [Comparison](dex11_calendar.md)

January 2 at 09:24 UTC. Dexterity totals cover 672,402 settled core seconds and 653,413.5 CPU seconds. Sensing experiments recorded 196,107 settled core seconds and 190,594.3 CPU seconds as of 09:24 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Camera goal specification

Development used 2,049 episodes, 1,148,152 commands and 14,876.00 measured CPU seconds. Independent tests used 998,351 commands and 13,258.29 CPU seconds. Verification and earlier goal diagnostics are additional. No extra paid model or GPU use. Inference tokens and costs remain unknown. [Paired comparison](dex11_marker.md)

January 2 at 09:31 UTC. Dexterity totals cover 674,672 settled core seconds and 655,593.6 CPU seconds. Sensing experiments recorded 200,547 settled core seconds and 194,948.0 CPU seconds as of 09:29 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Certification and continued search

The new certification panel used 99 episodes, 88,429 commands and 765.38 simulation CPU seconds. The 2,112 paired executions used 1,577,058 commands and 18,065.32 simulation CPU seconds. Audit CPU times were 32.48 and 562.42 seconds respectively, including physical replay. No extra paid requests or GPU use. Model usage and monetary savings remain unknown. [Decision costs](dex11_routing.md)

January 2 at 09:36 UTC. Dexterity totals cover 675,605 settled core seconds and 656,473.6 CPU seconds. Sensing experiments recorded 205,296 settled core seconds and 199,588.0 CPU seconds as of 09:36 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Tablet timing and sensor quality

The two prospective tablet comparisons used 812 episodes and 336,822 commands. Simulation and verification took 4,773.85 CPU seconds and 4,968 allocated core seconds. Development and inherited motor costs are separate. No GPU or additional paid API use. Inference costs are unknown. [Closed-loop results](dex11_signal.md)

January 2 at 09:42 UTC. Dexterity totals cover 676,786 settled core seconds and 657,624.8 CPU seconds. Sensing experiments recorded 210,993 settled core seconds and 205,175.9 CPU seconds as of 09:42 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Photography reconstruction

The audit reconstructed 998,351 steps and repeated 19,966 commands in 32 simulator replays. It used 271.49 CPU seconds and 290 allocated core seconds including verification. The replays add no evaluation starts. Original discovery and testing costs are reported separately. No GPU allocation or additional paid API use. Model usage and cost remain unknown. [Details](dex11_projection.md)

January 2 at 09:44 UTC. Dexterity totals cover 677,198 settled core seconds and 658,023.5 CPU seconds. Sensing experiments recorded 213,548 settled core seconds and 207,687.6 CPU seconds as of 09:44 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Availability of candidate results

Across 143 development jobs we counted 787 episode records, 2,343.36 CPU seconds and 2,723 allocated core seconds. Eligibility to start summed to 14,532 seconds across jobs. This is a workload measure with overlaps. No GPU allocation or new paid API services. Coding-model tokens, reasoning time and economic cost remain unknown. [All nine searches](dex11_availability.md)

January 2 at 09:49 UTC. Dexterity totals cover 677,991 settled core seconds and 658,797.7 CPU seconds. Sensing experiments recorded 217,115 settled core seconds and 211,179.7 CPU seconds as of 09:49 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Reconstructing assembly measurement timing

The replay processed 117,624 control steps from archived trajectories, with no new simulator commands. It used 44.53 CPU seconds and 50 allocated core seconds, including the failed first attempt. Combined eligible queue time was 1,706 seconds. Original trajectory costs are separate. No new GPU allocation or paid API use. Inference costs are unknown. [Details](dex11_settle.md)

January 2 at 10:01 UTC. Dexterity totals cover 681,125 settled core seconds and 661,843.6 CPU seconds. Sensing experiments recorded 230,435 settled core seconds and 224,167.7 CPU seconds as of 10:01 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Two fixed control checks

The two diagnostics reused existing trajectories and added no new simulator commands. Together they used 5.32 CPU seconds and 11 allocated core seconds. Eligible queue time summed to 1,654 seconds. Earlier simulation and development costs remain in their respective studies. No extra paid API or GPU use. Model usage and price remain unknown. [Details](dex11_control_checks.md)

January 2 at 10:01 UTC. Dexterity totals cover 681,125 settled core seconds and 661,843.6 CPU seconds. Sensing experiments recorded 230,435 settled core seconds and 224,167.7 CPU seconds as of 10:01 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Photographic sensing

The 256 evaluations used 117,721 commands and 256 visual queries. Including independent checks, 65 allocations used 4,426.10 CPU seconds and 4,606 allocated core seconds. Eligible queue time summed to 3,875 seconds across allocations. Earlier motor discovery, perception development and fitting costs are separate. No GPU or additional paid API use. Inference costs remain unknown. [Matched image comparison](dex11_second_view.md)

January 2 at 10:14 UTC. Dexterity totals cover 685,828 settled core seconds and 666,453.4 CPU seconds. Sensing experiments recorded 242,668 settled core seconds and 236,138.2 CPU seconds as of 10:14 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Selective peg updates

The 1,088 evaluations used 994,524 commands and 29,232 external readings. Simulation and checks took 14,375.46 CPU seconds and 14,781 allocated core seconds across 65 allocations, with 1,310 seconds of summed eligible queue time. The separate two-layout preflight had 34 runs, 30,697 commands, 486.13 CPU seconds and 501 allocated core seconds. No GPU or additional paid model calls. Motor discovery and engineering effort are separate. Inference costs remain unknown. [Measurement study](dex11_peg_fields.md)

January 2 at 10:22 UTC. Dexterity totals cover 688,252 settled core seconds and 668,825.9 CPU seconds. Sensing experiments recorded 250,106 settled core seconds and 243,434.8 CPU seconds as of 10:22 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Second arm and disturbance response

The 3,000 runs used 1,296,125 commands. Simulation and audit used 17,974.81 CPU seconds and 18,322 allocated core seconds in 51 allocations. This excludes the prior discovery and timing study and the separate replay study. No GPU or new paid API use. Model reasoning costs remain unknown. [Lateral forces](dex11_stabilization.md)

January 2 at 10:29 UTC. Dexterity totals cover 690,768 settled core seconds and 671,282.2 CPU seconds. Sensing experiments recorded 255,975 settled core seconds and 249,184.5 CPU seconds as of 10:31 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Tablet key events

This retrospective contact check used existing trajectories only. A naming conflict in the first audit stopped it before the data were read. The separately versioned correction kept the same inputs and rules. Both attempts together cost 8.80 CPU seconds and 21 allocated core seconds. No new simulation, GPU or paid API call. Earlier generation costs remain separate and model usage is unknown. [Failure diagnosis](dex11_key_errors.md)

January 2 at 10:38 UTC. Dexterity totals cover 694,481 settled core seconds and 674,910.5 CPU seconds. Sensing experiments recorded 264,305 settled core seconds and 257,373.9 CPU seconds as of 10:38 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Independent checks of three comparisons

This review reuses the original evidence. It added no simulation, GPU allocation or paid API calls. Reviewer inference cost and local analysis CPU time are unmetered.

January 2 at 10:45 UTC. Dexterity totals cover 697,272 settled core seconds and 677,648.0 CPU seconds. Sensing experiments recorded 270,359 settled core seconds and 263,305.0 CPU seconds as of 10:44 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Assembly decisions

The replay checked 34 integration trajectories and 1,088 evaluation trajectories. It added 341.68 CPU seconds and 355 allocated core seconds with 1,009 seconds of eligible queue time. No new simulated starts, GPU or paid API calls. Model reasoning costs remain unknown. [Audit](dex11_lowering.md)

January 2 at 10:52 UTC. Dexterity totals cover 701,886 settled core seconds and 682,184.4 CPU seconds. Sensing experiments recorded 277,926 settled core seconds and 270,691.1 CPU seconds as of 10:52 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Scheduled hammer images

The 320 trials and their checks used 162,313 commands, 560 RGB frames, 3,682.71 CPU seconds and 3,866 allocated core seconds. The sum of eligible queue times over 65 allocations was 6,929 seconds. Image rendering used 352.76 CPU seconds in the test episodes. No GPU or new paid API use. Historical motor discovery and perception development are separate. Model inference costs remain unknown. [Timing study](dex11_arrival.md)

January 2 at 10:53 UTC. Dexterity totals cover 702,102 settled core seconds and 682,397.6 CPU seconds. Sensing experiments recorded 280,509 settled core seconds and 273,189.2 CPU seconds as of 10:56 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Reliability accounting

This reanalysis uses the original 33 searches and 3,300 nominal evaluation trials. It adds no simulation or paid API use. Review inference and local analysis costs are unknown.

January 2 at 11:02 UTC. Dexterity totals cover 705,752 settled core seconds and 685,984.4 CPU seconds. Sensing experiments recorded 285,724 settled core seconds and 278,251.3 CPU seconds as of 11:02 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Finger timing study

The 600 new evaluation trials used 228,500 commands, 3,880.35 CPU seconds and 3,977 allocated core seconds including verification. The 48 pilot runs used 17,798 commands, 307.49 CPU seconds and 319 core seconds. No GPU or additional paid API cost. Prior discovery costs are separate. Model usage and inference costs remain unknown. [Audit](dex11_lag.md)

January 2 at 11:11 UTC. Dexterity totals cover 709,811 settled core seconds and 689,978.8 CPU seconds. Sensing experiments recorded 292,293 settled core seconds and 284,651.5 CPU seconds as of 11:11 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Contact timing on fixed paths

The extra analysis used 12.994 CPU seconds and 16 allocated core seconds. It added no robot episodes, action commands, GPU use or paid API charges. Model usage remains unknown. [Analysis](dex11_prefix.md)

January 2 at 11:15 UTC. Dexterity totals cover 711,178 settled core seconds and 691,327.8 CPU seconds. Sensing experiments recorded 297,012 settled core seconds and 289,251.9 CPU seconds as of 11:16 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Hammer component replay

Reproducing the serialized measurements on 320 archived trajectories used 324.11 CPU seconds and 338 allocated core seconds. No extra robot steps, model calls at deployment, GPU allocation or new API charge. Discovery inference usage remains unknown. [Components](dex11_height.md)

January 2 at 11:24 UTC. Dexterity totals cover 713,375 settled core seconds and 693,497.6 CPU seconds. Sensing experiments recorded 302,608 settled core seconds and 294,721.0 CPU seconds as of 11:24 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Periodic external measurements

The full sweep used 7,700 rollouts, 4,909,052 commands and 799,665 external packets. The sweep and independent accounting used 52,426.843 CPU seconds and 53,399 allocated core seconds. No GPU allocation or new API charge. Model usage and inherited discovery cost are separate. [Resource trade-offs](dex11_frequency_study.md)

January 2 at 11:28 UTC. Dexterity totals cover 715,235 settled core seconds and 695,319.1 CPU seconds. Sensing experiments recorded 306,118 settled core seconds and 298,158.2 CPU seconds as of 11:28 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Direct and inherited search

The 1,250 evaluation trials used 726,338 commands, 54,056 measurement packets, 11,183.803 CPU seconds and 11,511 allocated core seconds including verification. No GPU use or additional API charge. Token counts and inference costs remain unknown. [Discovery and marginal reuse](dex11_reverse.md)

January 2 at 11:35 UTC. Dexterity totals cover 716,485 settled core seconds and 696,545.9 CPU seconds. Sensing experiments recorded 312,528 settled core seconds and 304,417.2 CPU seconds as of 11:36 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Displacement replay

The 800 additional physics replays used 242,941 commands, 3,093.381 CPU seconds and 3,138 allocated core seconds. The original 3,000 trials are charged separately. No GPU or additional API charge. Inference usage is unknown. [Conditions](dex11_command_replay.md)

January 2 at 11:40 UTC. Dexterity totals cover 717,228 settled core seconds and 697,278.3 CPU seconds. Sensing experiments recorded 315,020 settled core seconds and 306,840.7 CPU seconds as of 11:40 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Phase reanalysis

Reanalysis used 2.606 CPU seconds and four allocated core seconds. It added no simulation, deployment commands, GPU allocation or paid API charge. Discovery tokens and inference cost remain unknown. [Exposure counts](dex11_phase.md)

January 2 at 11:48 UTC. Dexterity totals cover 718,348 settled core seconds and 698,376.6 CPU seconds. Sensing experiments recorded 318,888 settled core seconds and 310,621.0 CPU seconds as of 11:45 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Independent Hanoi searches

Discovery used 109 submissions, 46 distinct files counted within searches, 459 episodes, 346,591 commands and 6,518.22 worker CPU seconds. The 1,548 evaluation episodes used 1,151,709 commands and 21,610.65 episode CPU seconds. Separate primary audits used another 66.16 CPU seconds. No additional paid API use or GPU allocation. Token and model costs are unknown. [Development and evaluation](dex11_puzzle.md)

January 2 at 11:54 UTC. Dexterity totals cover 719,050 settled core seconds and 699,065.0 CPU seconds. Sensing experiments recorded 325,258 settled core seconds and 316,860.9 CPU seconds as of 11:54 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Hand contact replay

Replaying 125,189 archived commands under both conditions used 880.272 CPU seconds and 908 allocated core seconds. The sensor stream fell from 62,597 to 12,596 packets. No GPU allocation, additional paid API call or new model search. Historical inference usage is unknown. [Depth and cost](dex11_depth_clock.md)

January 2 at 11:58 UTC. Dexterity totals cover 720,369 settled core seconds and 700,345.2 CPU seconds. Sensing experiments recorded 328,487 settled core seconds and 320,007.2 CPU seconds as of 11:58 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Assembly after a push

The 1,150 condition records used 1,110 actual rollouts and 502,531 commands. Identical paths were reused 40 times. The primary evaluation used 14,218.155 CPU seconds and 14,499 allocated core seconds. Diagnostic replay used 22.930 CPU seconds and 32 allocated core seconds. No GPU or additional paid API use. Historical model costs remain unknown. [Schedule and cost](dex11_push.md)

January 2 at 12:06 UTC. Dexterity totals cover 722,568 settled core seconds and 702,506.5 CPU seconds. Sensing experiments recorded 335,045 settled core seconds and 326,456.8 CPU seconds as of 12:06 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Reuse before convergence

The 1,350 evaluation episodes used 440,600 commands and 25,817 pose packets. The technical preflight added 14,726 commands. Including verification, this study used 7,463.173 CPU seconds and 7,706 allocated core seconds. No new policy discovery, GPU allocation or paid API use. Historical inference cost is unknown. [Checkpoint coverage](dex11_headstart.md)

January 2 at 12:10 UTC. Dexterity totals cover 723,667 settled core seconds and 703,586.8 CPU seconds. Sensing experiments recorded 337,555 settled core seconds and 328,883.3 CPU seconds as of 12:11 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Transfer trace checks

The initial audit failed before scoring. Its five workers used 2.579 CPU seconds and 22 allocated core seconds. Corrected replay used 40.666 CPU seconds and 66 allocated core seconds. No new simulation episodes, GPU use or paid API charge. Historical inference costs remain unknown. [Verification costs](dex11_estimate_audit.md)

January 2 at 12:17 UTC. Dexterity totals cover 725,954 settled core seconds and 705,835.6 CPU seconds. Sensing experiments recorded 341,203 settled core seconds and 332,450.2 CPU seconds as of 12:16 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Initial strike and later completion

The 896 main trials used 395,425 commands, 4,999 scheduled packets and 512 additional reads. Including the timing reference, pilot, verification and archived replay, the study used 4,775.586 CPU seconds and 4,987 allocated core seconds. No additional model search, paid API use or GPU allocation. Historical inference costs are unknown. [Cost and outcomes](dex11_stroke_timing.md)

January 2 at 12:21 UTC. Dexterity totals cover 726,350 settled core seconds and 706,225.4 CPU seconds. Sensing experiments recorded 346,867 settled core seconds and 338,011.5 CPU seconds as of 12:21 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.

## Checking contact between commands

Replaying the 143,968 commands generated 1,439,680 substep observations. The pilot, full replay, verification and diagnostic cost 2,910.629 CPU seconds and 2,960 allocated core seconds. No new search, GPU allocation or separate paid API use. Historical inference cost is unknown. [Contact and cost](dex11_transport_clock.md)

January 2 at 12:39 UTC. Dexterity totals cover 731,824 settled core seconds and 711,626.0 CPU seconds. Sensing experiments recorded 365,277 settled core seconds and 356,077.1 CPU seconds as of 12:39 UTC. Pending and unsettled usage is excluded. No GPU allocation or new paid API use.
