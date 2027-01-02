# Does it matter when the program looks?

January 2, 2027 UTC · Two engineering pilots on hammering and assembly

**On three new layouts per task, feedback-timed queries, schedules copied from another layout and a fixed calendar gave identical physical success counts at every budget. In hammering, the live times themselves were identical across layouts.** This comparison tests two particular heuristics. It does not establish equivalence or an optimal sensing rate.

## What counts as a query

Every control step supplies current robot proprioception at 50 Hz. A separate process requests external data before seeing any of that step's object readings. A grant releases the object and fixture packet and costs one query, including reset. No actions can use simulator internals, task state, reward or future observations. Verification reran the estimator in a fresh process with unrequested packets removed. We checked query times, predictions and motor input hashes. We charged actual grants, including those on failed attempts. All external measurements here provide exact state. The cost of inferring a pose from pixels is separate.

## The first trigger spent too early

We tested an inherited switching estimator and holding the last measurement. For two matched development starts per task we crossed both prediction choices with live, transferred, uniform, random and movement-based schedules at four and sixteen readings. Separate initial-only and full references brought the total to 92 trials. A transferred schedule copies the other start's live request times. Uniform schedules use a development horizon. The fixed movement schedule used the distribution of object motion on two earlier full-feedback paths.

At four queries, live sampling consumed the last reading by command 36 or 49, depending on the task. This produced no loaded hammer strike or verified insertion in either predictor. Four uniform samples sufficed for 2/2 loaded strikes with either predictor. In assembly four movement-based observations plus prediction gave 1/2 insertions. Uniform sampling gave none. At sixteen readings the live, transferred and uniform schedules each gave 2/2 on both tasks with prediction. Keeping the latest pose under uniform sampling gave 2/2 strikes but no insertions. A reading can be valuable because it corrects the estimate, even when its precise timing does not matter.

## Reserve observations for the critical interval

In 72 additional trials we used three new layouts per task and kept the predictor fixed. Each budget reserved one reset measurement and then one observation in each of several disjoint windows chosen on earlier development evidence. The active rule could move each observation within its window based on proprioception and previous errors. The fixed schedule used the centers. The transferred schedule copied the times from the next layout in a three-way cycle.

| Query cap | Hammer, each schedule | Assembly, each schedule |
| ---: | ---: | ---: |
| 4 | 3/3 | 0/3 |
| 8 | 3/3 | 3/3 |
| 16 | 3/3 | 3/3 |
| 32 | 3/3 | 3/3 |

All 72 trials spent their exact budgets. Transferred timing differed from live timing on 0/12 hammer trajectories and 6/12 assembly trajectories. It changed commands on only four of the latter. The numbers above require a loaded strike or a physical insertion. No run in this second pilot cleared the stricter combined checks for hand roles and contact depth. The first hammer motor has hand self-contact issues. The assembly motor does not hold the tray with its left hand. These are mechanistic tests of the named motor programs. Three layouts cannot support precise uncertainty estimates.

## Is synchronization more valuable when lift is delayed?

The previous 96-trial fault pilot moved the wrist but rarely moved the lift time. A separate development study introduced longer communication outages around planned lift, keeping finger commands and the physical clock active. Two related hammer programs and three new layouts covered 8, 12 and 16 stale wrist commands plus clean references. Under full sensing the measured lift moved by 4, 7 or 11 commands. All six motor and fault combinations passed the timing screen. All four sensing approaches retained all 18 perturbed loaded strikes, including the fixed clock and latest-reading controls. Only the second motor passed the additional hand-depth test on all nine perturbed paths. Independent evaluation uses 50 paired layouts, both motors, fresh sensor phases and the three interruptions plus clean controls.

The scientific question is whether the live scheduler can outperform a well-chosen fixed calendar when the two produce genuinely different inputs. The next comparison should include timing transfer across independent pairs, enforced equal caps, realized counts, and both hold and predictive output. A large benefit over a schedule that simply spends its budget too early is insufficient evidence.

[Timing and resource table](../tables/dex11_timing_pilots.csv) · [Interruption checks](../tables/dex11_lift_interruption.csv) · [First interventions](dex11_sensor_pilots.md) · [Cost record](dex11_costs.md)
