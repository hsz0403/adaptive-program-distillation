# What does the coding agent add after five minutes?

## Testing a stopping rule

A three-trial check would have stopped 13 of 33 Heuristic Learning searches at five minutes. Charging the checks left a 17.7% reduction in simulator commands, below the registered 20% requirement. Across 1,056 new paired starts the rule lost 10 official passes and 65 passes under the additional physical, role and depth checks. A stricter stopping rule preserved all observed totals but cost 7.8% more commands than continuing every search. [Paired comparison and cost audit](dex11_routing.md)

January 2, 2027 · RQ1 and RQ3 · Locked follow-up with fresh nominal scenes and a second statistical audit.

Across 33 five-minute programs on 11 DexJoCo tasks, the coding agents’ 15-minute versions passed 984/1,056 new paired starts. Numerical search on the same starting programs passed 535/1,056. The official gain was 42.5 percentage points (95% interval 31.8 to 54.1). The comparison reused existing discovery sessions. Both branches had the same simulator command ceiling. Feedback, reasoning and actual commands differed. The test concerns one numerical procedure and one benchmark.

![Official success on 11 tasks and exploratory groups by early competence](../figures/dex11_continuation.png)

## Why repeat the comparison?

A [smaller comparison](dex11_scaling.md) stopped numerical search early and left much of its budget unused. We tested whether its result survived continued optimization, more validation and wider eligibility. We used all three earlier controlled Heuristic Learning discoveries per task. Each discovery had submitted a program by five minutes and another before minute 15. The earlier outcomes and program families were known. This is new test data on old discoveries.

The coding branch used the last program submitted by minute 15. The numerical branch started from the corresponding last submission by minute five. It could alter eligible real-valued constants inside a wider range of expressions, including loops, while preserving control flow and integer timing. It could compare candidates using binary development success, physical progress and other trajectory diagnostics on up to six paired development scenes. It continued past its first three-success candidate. Each continuation had a separate command ceiling set by the agent’s recorded simulator use between minutes 5 and 15. One prefix had only enough budget to evaluate the starting version. The agent used physical development feedback without official success flags. Wall time and model reasoning differed. All deployed programs used privileged state and ran without neural inference, demonstrations or further model calls.

## Registered evaluation

All selections preceded fresh test draws. Each discovery had 32 independent new starts. Versions within a discovery saw identical initial conditions. We included all failures. The primary contrast was the minute-15 agent minus the final numerical incumbent on native success. We required at least a 15-point advantage with a positive lower 95% bound. We averaged three sessions per task and then eleven tasks equally. The 10,000 bootstrap draws resampled sessions within each task, then paired scenes within each sampled session. Intervals condition on these tasks, the discovery environment and the feedback contracts.

| Version | Official | Physical event | Required hand roles | Also hand depth ≤ 5 mm | Perfect 32/32 | Zero 0/32 |
|---|---:|---:|---:|---:|---:|---:|
| Initial five minutes | 487 | 437 | 280 | 51 | 12 | 14 |
| Early numerical incumbent | 509 | 465 | 277 | 51 | 13 | 15 |
| Final numerical incumbent | 535 | 497 | 309 | 66 | 14 | 15 |
| Agent at 15 minutes | 984 | 915 | 698 | 337 | 29 | 2 |

The first four outcome columns count matched starts out of 1,056. The final two count discoveries out of 33. The early numerical version is the incumbent when a candidate first reached three successes, or the final incumbent if none did. The physical event includes a loaded strike check at physics frequency for hammering and verified insertion for assembly. Hand roles are task specific. Hanoi includes a cooperative transport witness. The depth screen checks sampled hand contacts. These tests do not certify physical safety. The agent checkpoint can differ from a solver’s final selected program.

## How large and how reliable was the difference?

| Agent minus final numerical search | Percentage points | Paired 95% interval | Starts gained | Starts lost |
|---|---:|---:|---:|---:|
| Official | +42.5 | 31.8 to 54.1 | 453 | 4 |
| Physical event | +39.6 | 29.4 to 50.8 | 426 | 8 |
| Hand roles | +36.8 | 27.4 to 47.0 | 394 | 5 |
| Also hand depth ≤ 5 mm | +25.7 | 14.5 to 36.6 | 278 | 7 |

The official contrast cleared the registered threshold. Seventeen discovery pairs improved, 16 tied and none declined on that endpoint. Nine tasks gained and two tied. Dropping one task at a time left gains of 36.8 to 46.8 points. Reprocessing all 3,104 distinct test trajectories independently reproduced the estimate. A second implementation using 20,000 multinomial count resamples gave 31.3 to 53.9 points. Resampling only discovery sessions gave 31.6 to 53.9. The small differences are compatible with Monte Carlo variation. With just three discoveries per task, the intervals cannot describe all search variability.

Other endpoints are descriptive. One discovery lost ground under the hand-depth check. The agent branch passed 93.2% of official evaluations but only 31.9% under the deepest screen. Numerical continuation added 4.5 points over its initial program and 2.5 points over stopping early (95% interval 0.0 to 5.3). Two final numerical programs did worse than their starting version. More trials alone did not consistently help.

## The returns may depend on early competence

In an exploratory split, 17 programs failed all three initial development checks. They accounted for 433 of 449 net extra successes from further coding. A good start could change the return on more discovery time. The three checks came from the initial numerical development runs. No held-out outcome entered those checks. We chose this grouping after seeing the pooled result, so all subgroup comparisons are exploratory.

| Initial development passes | Discoveries | Initial held-out | Final numerical | Agent at minute 15 |
|---|---:|---:|---:|---:|
| 0 of 3 | 17 | 11/544 | 41/544 | 474/544 |
| 1 or 2 of 3 | 2 | 47/64 | 59/64 | 62/64 |
| 3 of 3 | 14 | 429/448 | 435/448 | 448/448 |

The 13 additional successes in the last group all came from one mouse program. Passing three starts did not guarantee reliability. The groups differ in task composition and opportunity to improve. A ceiling in the last group could explain much of their difference. More importantly, a change of program text need not represent a new algorithm. All 33 agents changed syntax beyond integer and floating constants. This audit also counts changes to names, documentation and inactive code. It cannot identify the active causal change.

## Costs and the next decision

Numerical development tried 376 programs including starting versions in 748 episodes, with 57 execution failures. Actual usage was 574,015 commands (87.8% of the ceiling) and 5,818.3 simulation CPU seconds. Charging failed episodes a full horizon brought consumption to 632,063 of 653,841 commands (96.7%). The agent window had 246 submissions, 1,258 development episodes, 653,841 recorded commands and 6,860.7 CPU seconds. Both inherit the first five minutes. Model token and inference costs are unknown.

We evaluated 4,224 version and scene combinations with 3,104 distinct episodes, sharing computation only for identical frozen programs on the same start. Those simulations used 2,416,305 commands and 23,299.2 CPU seconds. Physical verification additionally replayed 95,418 hammer commands. The independent check used 19.4 CPU seconds. An allocation and the time actually used by a process are different quantities.

Can three early trials identify when to keep an existing program? A prospective test must charge for those trials and inspect both physical reliability and nominal success. Would a different numerical search with more informative intermediate objectives recover programs that did not complete the task at five minutes? Nothing here establishes a general law of compute scaling, the optimality of code revision or an advantage over a neural controller.

[Program outcomes](../tables/dex11_continuation_scores.csv) · [Discovery groups](../tables/dex11_continuation_groups.csv) · [Every paired run](../tables/dex11_continuation_discovery.csv) · [Task differences](../tables/dex11_continuation_tasks.csv) · [Pooled differences](../tables/dex11_continuation_gaps.csv) · [Independent check](../tables/dex11_continuation_check.csv) · [Costs](../tables/dex11_continuation_cost.csv)
