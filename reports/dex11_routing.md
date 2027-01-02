# Can three successful trials justify stopping early?

## Estimator discovery costs

Nine estimator searches each had 45 minutes and 52,000 simulator commands. Only two had a valid execution after one minute, four after five minutes and all nine after fifteen. By selection, valid results covered 3,065 to 46,212 commands per search. Of 169,180 charged commands, 4,415 finished after the deadline and another 876 finished after selection but before the deadline. [Resource audit](dex11_availability.md)

January 2, 2027 UTC · Heuristic Learning · RQ1 and RQ3 · Independent starts, original discovery histories

A three-trial check would have stopped 13 of 33 Heuristic Learning searches at five minutes. Charging the checks left a 17.7% reduction in simulator commands, below the registered 20% requirement. Across 1,056 new paired starts the rule lost 10 official passes and 65 passes under the additional physical, role and depth checks. A stricter stopping rule preserved all observed totals but cost 7.8% more commands than continuing every search.

![Discovery commands and their performance consequences](../figures/dex11_routing.png)

## What was tested?

The [earlier checkpoint study](dex11_continuation.md) found that a working program at five minutes could change substantially by minute fifteen. An operator may want to finish discovery as soon as an acceptable solution exists. We asked whether three trial successes identify such programs cheaply enough to save discovery work.

We kept every recorded five- and fifteen-minute program from three original searches on each of eleven tasks. A new three-scene screen tested only the early version. All 33 stop decisions were frozen before the fresh test scenes were drawn. Each early and later pair then saw the same 32 new starts, with independent banks across searches. This is prospective evaluation of a decision rule on existing histories. The original agent could not see these decisions.

| Allocation rule | Early stops | Charged commands | Official | Physical event | Also roles | Also depth |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Continue all | 0 | 824,168 | 985 | 909 | 689 | 326 |
| Stop all | 33 | 170,327 | 502 | 449 | 283 | 55 |
| Stop after three official passes | 13 | 678,337 | 975 | 898 | 659 | 261 |
| Stop after three strict passes | 1 | 888,852 | 985 | 909 | 689 | 326 |
| Random, same per-task stop counts as official | 13 | 597,589 | 901.67 | 822.33 | 620.33 | 255.33 |
| Random, same per-task stop counts as strict | 1 | 799,561.33 | 976.67 | 895.33 | 675.33 | 313.00 |

All denominators are 1,056. The final column requires a sampled hand overlap no greater than 5 mm in addition to event and role evidence. Random rows are expectations over a blind assignment within each task. They pay no certification cost and are matched on counts of stops, so command cost can differ. No new policy is fitted. Results are conditional on the realized screening draws.

## The registered tradeoff failed on cost

The official rule had to clear two one-sided 95% lower limits above −3 percentage points and reduce charged commands by at least 20%. The observed native difference was −0.95 points. Lower limits were −1.33 points with the discovery set fixed and −2.37 points resampling discoveries inside tasks. These cleared the performance requirement. The saved continuation work was 234,260 commands. To reach the cost target, the checks could have consumed at most 69,426 whole commands. They consumed 88,429. The stricter rule stopped one mouse search, saving too little to pay for the screen.

| Endpoint | Improved starts | Worse starts | Change in points | Paired 95% interval |
| --- | ---: | ---: | ---: | ---: |
| Native | 0 | 10 | −0.95 | −2.75 to 0.00 |
| Physical event | 0 | 11 | −1.04 | −2.84 to 0.00 |
| Hand roles | 0 | 30 | −2.84 | −6.53 to 0.00 |
| Depth screen | 0 | 65 | −6.16 | −12.12 to −0.66 |

The table uses an independent exact calculation of the empirical bootstrap distribution. Keep tasks fixed, draw three discovery histories with replacement within each task and resample 32 paired trials per selected history. The check convolves the paired outcome distribution within each search before mixing searches within task. The registered 20,000-draw analysis reached the same primary decision. Its corresponding two-sided native interval was −2.65 to 0 points. Secondary endpoints are descriptive. This procedure does not estimate all uncertainty about the three screening scenes.

## Where did performance go?

All ten lost official passes came from one mouse program. The 65 losses under the full screen came from mouse (21), bucket (22), Hanoi (20) and hammer (2). Screening on official success alone therefore concealed most of the added physical losses. Under the strict rule a lack of observed losses cannot establish equivalence. Only one discovery actually stopped.

## Resources and limitations

The new certification panel used 99 episodes, 88,429 commands and 765.38 simulation CPU seconds. The 2,112 paired executions used 1,577,058 commands and 18,065.32 simulation CPU seconds. Audit CPU times were 32.48 and 562.42 seconds respectively, including physical replay. No extra paid requests or GPU use. Model usage and monetary savings remain unknown. The 28.31 and 507.32 seconds attributed specifically to physical replay are subsets of the audit totals. A first certification job failed on a check for exact floating-point equality in historical cost sums. We retained it and verified the same historical terms in a fixed order before assigning either rule. No failed test episodes were dropped.

Assigned launch budgets were 495 minutes for continuing all and 365 for official screening, before charging screening and queue time. Worker commands completed inside discovery cutoffs were 675,756 and 470,878 respectively, excluding probes. Submitted work beyond the cutoff remains charged. The counterfactual simulation CPU figures are derived from historical records and new probes. They are separate from the physical cost of running the verification above. These estimates replay choices on frozen search histories. A real coding agent might change its search under a different deadline. No live inference savings were measured.

The locked study closes here. A subsequent question is whether a cheaper independent certification protocol could preserve hand use and contact quality. Any such comparison needs fresh discoveries and a new stop rule, since selecting a threshold from these tests would overstate its performance.

[Decisions by session](../tables/dex11_routing_sessions.csv) · [Allocations](../tables/dex11_routing_rules.csv) · [Tasks](../tables/dex11_routing_tasks.csv) · [Independent check](../tables/dex11_routing_effects.csv) · [Registered intervals](../tables/dex11_routing_all_pairs.csv) · [Study costs](../tables/dex11_routing_resource.csv)
