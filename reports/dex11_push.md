# When a displacement suppresses useful sensing

Heuristic Learning · January 2, 2027 UTC · RQ2 and RQ3 · Prospective scheduling comparison and retrospective trajectory audit

After a brief lateral push, two independently discovered assembly estimators each achieved 50/50 insertions with live sensing. The third fell from 50/50 to 16/50. With the same third estimator and eight fixed readings, 50/50 succeeded.

![Insertion counts by estimator and schedule with realized observation costs](../figures/dex11_push.png)

## Did choosing when to look help?

Across the three discoveries, live requests lost four insertions and gained none versus borrowing another trial’s schedule. The mean difference was −2.7 points. The 95% interval widened from −5.3 to −0.7 over layout pairs to −9.3 to 0 when resampling discoveries too. All four losses were in different donor pairs and in the same program. Against the prespecified target of a gain of at least 10 points with a positive lower confidence limit and no increase in average observation count, the hypothesis failed. Live timing also used 0.067 more readings per episode. This is limited evidence about three specific programs. It cannot establish that active sensing in general is worse.

One frozen assembly motor and three independently discovered state estimators ran on 50 fresh native starts. A development screen specified the push magnitude. The evaluator applied a horizontal force of five peg weights for 40 ms at the center of mass, starting at a random command from 160 to 200 along a random signed horizontal axis. The policy had no access to the disturbance specification. This is a deliberate simulator stress test. Each program saw current robot state and could request at most eight external readings, including reset.

We compared live requests to a schedule borrowed from the other member of a matched pair of starts, fixed timing selected during development and the same layout’s undisturbed timing. Only timestamps were borrowed. Every delivered pose came from the current rollout. The last comparator is a diagnostic that requires a separate undisturbed trajectory. Continuous sensing gave 50/50 with or without the push. The primary outcome required both official success and an independently witnessed insertion. We kept all 25 donor pairs intact in 20,000 bootstrap draws and crossed the same draws with the three estimator identities. There was one primary contrast.

| Discovery 3 under force | Official | Witnessed | Readings per episode | Median peg position error at step 265 |
|---|---:|---:|---:|---:|
| Live requests | 17/50 | 16/50 | 3.46 | 7.27 mm |
| Donor timing | 21/50 | 20/50 | 3.26 | 6.89 mm |
| Fixed schedule | 50/50 | 50/50 | 8.00 | 0.31 mm |
| Own undisturbed timing | 50/50 | 50/50 | 5.00 | 0.33 mm |

The live and comparison schedules had the same ceiling and different realized costs. No method passed the separate requirement to hold both objects at insertion. All three live observers passed 50/50 without force. The first two spent eight readings under force while the third left most of its budget unused. Donor schedules offered the same total number of times across the paired starts, but early termination removed ten readings from the third program's donor total.

## The trigger and the grasp tell different stories

After inspecting the endpoints, we independently replayed the third estimator’s 350 traces, giving it only the packets it had requested. The working hypothesis that it prematurely classified the peg as released failed. Its release indicator never fired in the inspected interval following onset through step 309. With live sensing after the push it obtained no further measurement on one trial. On 41 it first read again at step 310 or later. Of those 41 only eight succeeded. All eight with earlier readings succeeded. Different post-push trajectories can influence both observation timing and success. These subgroups cannot identify an optimal reading time.

Applying the undisturbed schedule improved the third discovery’s insertion rate by 68 points (descriptive paired 95% interval 54 to 82) at a higher realized observation cost. We need a control that matches the number of delivered readings before attributing the full effect to timing. The corresponding scheduled replays ran without asking a live trigger to choose their times.

## Completion is distinct from path recovery

All 50 pushes in each live program and the full and fixed controls displaced the peg by at least 2 mm relative to its matched undisturbed path. With full sensing, the median displacement after the two force commands was 10.68 mm. Only 10/50 full-sensing paths and 9/50 for each live program returned within 2 mm for at least five consecutive samples in the first 40 commands. The same physical goal can therefore be met on a different path. For the third estimator all 50 live paths changed actions before another external measurement or without one. Proprioceptive feedback alone can account for such a change. This experiment tests within-episode responses. It provides no evidence for persistent adaptation.

## What should be verified next?

An independent experiment is testing a late observation decision against a fixed alternative. The main review questions are whether a reliable late sample beats a more complex trigger at equal cost, and how to value a completed insertion when the receiving tray stays supported by the table.

The 1,150 condition records used 1,110 actual rollouts and 502,531 commands. Identical paths were reused 40 times. The primary evaluation used 14,218.155 CPU seconds and 14,499 allocated core seconds. Diagnostic replay used 22.930 CPU seconds and 32 allocated core seconds. No GPU or additional paid API use. Historical model costs remain unknown. Across all logical records, the corresponding deployment streams would deliver 46,741 packets. These are per-condition counts, including the reused paths.

[All conditions](../tables/dex11_push_timing.csv) · [Paired contrasts](../tables/dex11_push_contrasts.csv) · [Motion and rejoining](../tables/dex11_push_motion.csv) · [Decision audit](../tables/dex11_push_release.csv) · [Audit intervals](../tables/dex11_push_release_pairs.csv) · [Compute](../tables/dex11_push_compute.csv)
