# Three independent programs solved unseen disk arrangements and failed the same change in geometry

Heuristic Learning · January 2, 2027 UTC · RQ1–3 · Controlled custom discovery on bimanual Hanoi

Three coding agents independently discovered coordinated Hanoi programs. On 20 unseen disk arrangements they completed 159, 160 and 160 of 160 trials under the 50 Hz physical audit. All three passed 100/100 native trials. Rotating the entire board by six degrees in either direction gave zero official successes in 80 trials per direction for every program on those unseen arrangements.

![Audited counts by discovery, withheld layout and board rotation](../figures/dex11_puzzle.png)

## What did the coding agents have to discover?

Earlier engineering combined two descendants of one motor program. Could fresh agents discover coordinated solutions directly? We registered a reproducibility criterion of two qualifying searches among three. Each had to reach 90% on new arrangements and 80% on the seven-move subset. All three qualified. The Wilson 95% interval on 3/3 is 44% to 100%. Hundreds of resets give little additional information on the probability of a successful search.

Separate contexts received six practice arrangements, a physical task description, allowed state, geometry and development diagnostics. They had up to 90 minutes and 140,000 simulator commands each. They received no prior solution, demonstration, hidden evaluation score or rotation test. Isolation was procedural on a shared account. Each program froze before its independent test draws. All three use executable non-neural control without model calls. Their explicit coordination objective and larger search budgets distinguish this study from the original eleven-task comparison.

## Success and its limits

The native preset and the custom starts used the native horizon, dynamics, action interface and success field. Each custom trial began in one of 26 unfinished layouts, with eight fresh starts per layout at the original angle. Both rotations shared the first four per layout. We preserved all failures. A strict pass requires official completion, a stable legal stack, supported legal changes with at least one hand throughout each sampled passage, two hands at 95% or more of those samples, other disks moving at most 5 mm and a sampled contact depth of at most 5 mm. Contact does not establish load sharing. This is a 50 Hz audit. Finer sampling is a separate check.

| Search | Official, unseen | Strict, unseen (95% interval) | Strict, seven moves across all layouts | Paired loss on unseen layouts in points |
|---|---:|---:|---:|---:|
| 1 | 160/160 | 159/160 (98.1–100%) | 63/64 | 98.75 (96.25–100) |
| 2 | 160/160 | 160/160 (100–100%) | 64/64 | 100 (100–100) |
| 3 | 160/160 | 160/160 (100–100%) | 64/64 | 100 (100–100) |

All three passed every unrotated start from the six practice layouts. Each strict pass on unseen unrotated layouts took a shortest legal path. The single audit rejection involved motion of another disk. We resampled starts within the fixed layouts 10,000 times, keeping both signs together and comparing them to their own zero-angle controls. Degenerate intervals reflect no observed within-layout variation. They cannot bound rare failures or uncertainty on a population of new tasks.

The failures often came before a first witnessed legal change. Across both rotations on the unseen layouts the counts with no such change were 152/160, 156/160 and 96/160. The third program more often made partial progress. No program achieved a strict pass even on rotated practice layouts, although the official totals there were 1, 7 and 1 out of 48. Separating the official score from coordinated completion matters even for failure analysis.

## What could explain the gap?

The three discoveries share the simulator, task description and privileged pose interface. The custom resets probe two distinct changes within one task. Neither requires persistent memory. These outcomes are consistent with sensitivity to the frame in which the motor skill was discovered. They do not isolate planning from grasp mechanics or establish why each solver chose its approach. An earlier engineered composition achieved 299/312 strict passes over both rotations across all 26 layouts. It inherited a different program and additional engineering. A new preregistered intervention pairs each frozen controller with and without that existing change of coordinates on fresh starts. Any gain will count as engineering reuse. The review question is whether the benefit persists at the physics sampling rate and whether the fragile part is approach or transport.

## Search cost

| Discovery | Submissions | Commands | Minutes to selection | Source bytes |
|---|---:|---:|---:|---:|
| 1 | 39 | 128,301 | 71.7 | 3,940 |
| 2 | 27 | 78,989 | 42.4 | 4,546 |
| 3 | 43 | 139,301 | 77.9 | 5,941 |

Discovery used 109 submissions, 46 distinct files counted within searches, 459 episodes, 346,591 commands and 6,518.22 worker CPU seconds. The 1,548 evaluation episodes used 1,151,709 commands and 21,610.65 episode CPU seconds. Separate primary audits used another 66.16 CPU seconds. No additional paid API use or GPU allocation. Token and model costs are unknown. Selection times include queueing. These data do not measure pure model reasoning time or an economic break-even point.

[Outcomes](../tables/dex11_puzzle_scores.csv) · [Paired effects](../tables/dex11_puzzle_rotation.csv) · [Move counts](../tables/dex11_puzzle_stages.csv) · [Failure stages](../tables/dex11_puzzle_issues.csv) · [Search](../tables/dex11_puzzle_search.csv) · [Evaluation cost](../tables/dex11_puzzle_tests.csv) · [Earlier engineering and registered protocol](dex11_hanoi.md)

## Verification between commands

Every unrotated Hanoi pass in the replay sample survived the finer physical screen, 20/20 per independent discovery. Both hands touched the disk at every measured instant above the posts on all 318 passages. After a six-degree rotation in either direction, 117 of 120 trials had a reported contact depth over 5 mm. No rotated trial achieved the official goal. The highest reading, 66.55 mm, also appeared with stationary commands before the hands arrived. [Contact audit and neutral comparison](dex11_transport_clock.md)
