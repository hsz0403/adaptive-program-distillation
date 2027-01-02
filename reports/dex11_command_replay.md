# Does the second arm need a new command after a push?

Heuristic Learning · January 2, 2027 UTC · RQ2 · Prespecified mechanism study on an archived subset

The second arm reduced movement after a push by 10.24 mm with live commands and 10.27 mm when replaying commands recorded without a push. The difference was 0.030 mm at 60 ms.

![Second-arm displacement differences for ten controllers and matched counterfactual replay](../figures/dex11_stabilization.png)

## Why replay the undisturbed commands?

In the [full stabilization study](dex11_stabilization.md), five tablet and five assembly programs reduced target motion by an average of 10.19 mm when we allowed the left arm to act. The 95% crossed resampling interval for that reduction was 9.72 to 10.64 mm. This comparison changes left-arm positioning before the push as well as feedback afterwards. A program could benefit even if it never recognized the disturbance.

We registered ten of the original 50 layouts per task before seeing the parent scores. Each program experienced a three-command horizontal pulse with magnitude twice the target weight, once in each direction. We compared normal execution against keeping left commands at their legal neutral targets from reset. For each arm condition and push direction, two executions received the same force. One replayed commands from the disturbed run and reproduced its trajectory and flags. The other replayed the corresponding commands recorded without disturbance. We checked starting states, pre-pulse movement, applied force and object positions. Native stopping applied to both.

## Changes in displacement

Measure displacement from the matching undisturbed path for each arm condition. Subtract neutral from intact. A negative result means less movement with the left arm active. The last column subtracts the undisturbed-command result from the disturbed-command result. Each complete unit links a program, layout and direction across both arm conditions.

| Task and window | Complete units | Disturbed commands, mm | Undisturbed commands, mm | Difference, mm |
|---|---:|---:|---:|---:|
| Tablet, 60 ms | 100/100 | -4.365 | -4.425 | 0.061 |
| Assembly, 60 ms | 100/100 | -16.109 | -16.109 | 0.000 |
| Equal tasks, 60 ms | 200/200 | -10.237 | -10.267 | 0.030 |
| Tablet, 500 ms | 70/100 | -1.694 | -1.786 | 0.092 |
| Assembly, 500 ms | 100/100 | -36.510 | -36.510 | 0.000 |
| Equal tasks, 500 ms | 170/200 | -19.102 | -19.148 | 0.046 |

At 500 ms, native stopping and the available command sequences left 70 tablet and 100 assembly units. The complete-unit average difference was 0.038 mm, compared with 0.046 mm weighting the two task means equally. We did not continue an episode beyond its original commands. There are only ten layouts per task, shared across five programs. Neither two force directions nor replay counts supply independent discoveries. No additional significance test was registered.

## Could the small mean hide opposite responses?

At 60 ms the mean absolute contribution of new commands to the difference was 0.069 mm on tablet and below 0.001 mm on assembly. On tablet the signed change averaged +0.122 mm in the negative direction and less than 0.001 mm in magnitude in the positive direction. Thirty-two of the 100 tablet units showed extra attenuation and 30 showed extra displacement above a numerical tolerance of one millionth of a millimetre. The rest fell inside that tolerance.

Even though the right-hand commands changed promptly in 180 of 200 intact comparisons, the short-term displacement advantage remained with the original commands. On tablet, 40 of 100 intact comparisons changed left commands during the observed window. On assembly none did. The corresponding right-hand counts were 80 and 100. The first changes occurred within the pulse. A command change may reflect the sensing of displacement without being responsible for the stabilization.

The replay keeps low-level feedback. The result is consistent with positioning, servo response or mechanical constraint. It provides no evidence of learning across episodes. Our next check varies push timing because a single moment in a scripted movement may exaggerate the effect of a well-placed hand. Would the same result hold under a direction that pulls the object away from its support?

The 800 additional physics replays used 242,941 commands, 3,093.381 CPU seconds and 3,138 allocated core seconds. The original 3,000 trials are charged separately. No GPU or additional API charge. Inference usage is unknown.

[All directions and complete units](../tables/dex11_stability_replay.csv) · [Equal-task means](../tables/dex11_stability_task_means.csv) · [Timing and commands](../tables/dex11_stability_timing.csv) · [Program effects](../tables/dex11_stability_programs.csv) · [Parent estimates](../tables/dex11_stability.csv) · [Task counts](../tables/dex11_stability_counts.csv) · [Resources](../tables/dex11_stability_cost.csv)
