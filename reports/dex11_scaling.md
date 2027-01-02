# When did nominal manipulation emerge?

## Estimator discovery costs

Nine estimator searches each had 45 minutes and 52,000 simulator commands. Only two had a valid execution after one minute, four after five minutes and all nine after fifteen. By selection, valid results covered 3,065 to 46,212 commands per search. Of 169,180 charged commands, 4,415 finished after the deadline and another 876 finished after selection but before the deadline. [Resource audit](dex11_availability.md)

## Testing a stopping rule

A three-trial check would have stopped 13 of 33 Heuristic Learning searches at five minutes. Charging the checks left a 17.7% reduction in simulator commands, below the registered 20% requirement. Across 1,056 new paired starts the rule lost 10 official passes and 65 passes under the additional physical, role and depth checks. A stricter stopping rule preserved all observed totals but cost 7.8% more commands than continuing every search. [Paired comparison and cost audit](dex11_routing.md)

## Continued discovery on all 33 early programs

Across 33 five-minute programs on 11 DexJoCo tasks, the coding agents’ 15-minute versions passed 984/1,056 new paired starts. Numerical search on the same starting programs passed 535/1,056. The official gain was 42.5 percentage points (95% interval 31.8 to 54.1). In an exploratory split, 17 programs failed all three initial development checks. They accounted for 433 of 449 net extra successes from further coding. A good start could change the return on more discovery time. The comparison reused existing discovery sessions. Both branches had the same simulator command ceiling. Feedback, reasoning and actual commands differed. The test concerns one numerical procedure and one benchmark. [Results and independent verification](dex11_continuation.md)

Was native completion already common after a few minutes, or did it emerge only after several iterations? We expected the most complex sequences to need more time. The coarse time grid cannot distinguish most of their transition times.

![Task-level checkpoint and observation counts](../figures/dex11_time_feedback.png)

## All eleven tasks, one discovery per task

The first discovery on each of 11 tasks yielded a combined score of 43/176 on the five-minute submissions and 176/176 at minute 15. Each task had 16 paired, previously unseen starts. The two later cuts were also perfect, but by minute 60 every search had already stopped. The equal-task change from five to fifteen minutes was +75.6 percentage points. The descriptive 95% paired interval was +73.9 to +77.8 points, conditional on these files and tasks. There were 133 new successes and no losses on the matched scenes. Eight tasks went from zero to sixteen. Hammer and tablet already scored 16/16 at minute five. Mouse rose from 11/16 to 16/16. At minute one, none of nine available policies scored any success. Bucket and microwave had no submission.

| Elapsed minutes | Policies available | Carried forward | Completions | Tasks at 50% or above | Tasks at 90% or above |
|---|---:|---:|---:|---:|---:|
| 1 | 9 | 0 | 0/144 | 0/9 | 0/9 |
| 5 | 11 | 0 | 43/176 | 3/11 | 2/11 |
| 15 | 11 | 0 | 176/176 | 11/11 | 11/11 |
| 30 | 11 | 3 | 176/176 | 11/11 | 11/11 |
| 60 | 11 | 11 | 176/176 | 11/11 | 11/11 |

These fractions measure observed completion on a small diagnostic bank. The 95% Wilson interval at 16/16 is 80.6–100%, and at 0/16 it is 0–19.4%. Each row in the figure refers to one solver. Independent reliability needs additional discoveries. Native scoring also leaves hand roles, grasp quality and physical transfer unresolved.

## Design and interpretation

We specified this exploratory study after the first main scores, then sealed each version and drew a fresh matched bank for each task. All first attempts were included, with a limit of 3,600 elapsed seconds and 80,000 commands each. Each cutoff uses the last submitted file, even if its simulation had yet to finish. Only development evidence selected the final program. Identical files share one score on the same starts. The selected programs also scored 176/176. The table records missing files, carried observations and workers completed by each cutoff. A worker finishing does not tell us when the solver read its result.

The paired interval resamples starts 10,000 times within each task while holding tasks and searches fixed. All 15-minute scores are one, so each change is one minus the earlier binary outcome. Saturated rows contribute no resampled variation. The narrow interval reflects these particular scenes. It omits search variability and has poor coverage at boundaries. Task and checkpoint comparisons are exploratory, without multiplicity-adjusted claims.

The last recorded activity ranged from 26.1 to 48.6 minutes. The earliest programs often probe the simulator. A solver told to stop at five minutes might submit a different file. Queueing, evaluation and model work all count toward elapsed time. The coarse cuts can also hide regressions. The result gives no estimate of a universal budget, a causal effect of additional reasoning or a scaling law.

## Tests that could change the conclusion

Track all submitted versions, including failures between cuts. Compare declared incumbents to last submissions in independent runs. A new branch after the five-minute prefix allows numerical changes only, with development success feedback and a matched command ceiling. It has a feedback advantage over autonomous discovery. Does numerical tuning reproduce the improvement, and do independent sessions show the same timing? Would a short-deadline study be more informative than another long run?

Checkpoint testing used 40 distinct files on 640 starts, 519,710 control steps and 5,619.2 worker CPU seconds. Feedback testing used 1,980 replays, 1,481,852 steps and 15,730.7 worker CPU seconds. Each count is incremental to the original discovery and release tests. Model use and inference cost are unknown.

[Task and checkpoint counts](../tables/dex11_scaling.csv) · [Threshold coverage](../tables/dex11_scaling_coverage.csv) · [Incremental evaluation costs](../tables/dex11_scaling_cost.csv) · [Discovery resources](../tables/dex11_discovery_runs.csv)

## Did the search ever lose a working solution?

Across all 250 submissions from the first eleven searches, we observed eight declines on paired starts. They clustered in three tasks. The median time to a first 8/8 result was 7 minutes 57 seconds. The five-minute to fifteen-minute jump in the original time study above could have hidden reversals. We locked the chronological submission order and tested every distinct file from those sessions on a new eight-start bank per task. All submissions were included, even early probes. Scores never changed program selection. The eight-start bank is separate from both the 16-start time study and the main 100-start evaluation.

![Complete ordered first-pass development trajectories](../figures/dex11_revisions.png)

The first observed 8/8 appeared between 1 minute 44 seconds for tablet and 13 minutes 28 seconds for bucket. At these points the median number of prior simulator commands was 4,770. These are retrospective first observations, conditional on eight starts. The solver had no evaluator access. An 8/8 result has a 95% Wilson interval of 67.6–100% for a fixed program prior to selection. Taking the first favorable reading from a sequence adds selection bias.

| Change from previous submission | Submissions | Higher score | Lower score | Same score |
|---|---:|---:|---:|---:|
| Numbers only | 36 | 4 | 2 | 30 |
| Other syntax changes | 113 | 17 | 6 | 90 |
| Exact repeats | 90 | 0 | 0 | 90 |

There were 11 initial files with no previous score. Exact repeats reuse the original outcomes on that bank. Other syntax changes can include incidental edits. Nine first 8/8 results followed changes beyond numeric literals, two followed purely numeric changes. This does not imply that a larger revision is more effective. The timing, observed failures, objectives and candidate choices differ. A separate numerical search tests what can be gained from fixed five-minute programs.

Tablet fell from 8/8 to zero once. Tongs had four declines and watering had three, including temporary returns to zero. All ended at 8/8. A change that reduces native success may be a deliberate probe or an attempt to improve physical behavior. Further comparisons should preserve both the last submission and the development-selected incumbent. Do longer independent searches preserve high physical quality if the native score has saturated? One trajectory per task cannot answer that question.

Scoring 157 distinct files on eight starts each required 961,836 commands and 9,631.6 worker CPU seconds. These are independent scoring costs outside discovery. No additional paid API or GPU was used. Model costs and tokens are unknown.

[Submission scores](../tables/dex11_revisions.csv) · [Timing and cost](../tables/dex11_revision_cost.csv) · [Edit categories](../tables/dex11_revision_types.csv)

## Can numerical search catch up to continued discovery?

On ten eligible tasks, continuing code discovery from minute 5 to 15 produced 285/320 native completions. A fixed-structure numerical search from the same programs produced 206/320. The paired gain was 24.7 percentage points (95% interval 21.6 to 27.8). The agent used about twice the simulator commands. Numerical search received success feedback and often stopped early. This difference measures the two procedures as run. It cannot isolate the value of structural edits.

![Paired task scores, intervals and actual simulator usage](../figures/dex11_search.png)

### What changed after minute five

The first discovery series suggested most of the early gain came between minutes 5 and 15. We registered this comparison on a different series, the third independent discovery on each task. We expected at least a 20-point advantage for continued discovery. Each branch started from the last program submitted by minute five. The agent could revise any part of it using physical development feedback. We evaluated its last submission by minute 15. The competing engineering procedure could edit eligible real constants only. On up to three paired development starts it ranked the native success flag first, then task-specific motion, with speed or contact depth for ties. It retained its development incumbent and stopped at three successes or when unable to reserve another horizon. Invalid actions consumed a full horizon. All deployed versions used only the same state interface.

The challenger could spend up to the agent's incremental simulator commands in each task. The original program passed all three development trials in five of ten eligible searches. Those searches stopped without an edit. Two of those seeds later completed only 20/32 mouse trials and 28/32 microwave trials. In Hanoi the operator excluded the loop containing the available constants. **One task is missing.** Its performance does not enter either average.

We froze both continuations, the seed and secondary versions before drawing 32 paired native starts per eligible task. We checked scene equality, action validity and outcomes, and reused identical programs on identical starts. All 32 runs of the final unselected tongs mutation errored and count as failures. No selected primary program errored. The main estimate weights tasks equally. We resampled whole starts within each of these ten tasks 10,000 times. Intervals condition on these ten discoveries. They omit uncertainty across new agents or task samples. Wilson intervals for individual completion rates accompany the counts.

| Version | Official | Physical event | With hand roles | Also within 5 mm |
|---|---:|---:|---:|---:|
| Five-minute seed | 165/320 | 157 | 105 | 4 |
| Numerical incumbent | 206/320 | 159 | 105 | 4 |
| Agent at 15 minutes | 285/320 | 265 | 206 | 106 |

The physical checks require native success plus evidence specific to each task. Examples include a held hammer impact checked at the physics rate, a clean tablet key sequence and actual insertion. For two-hand tasks the next column also checks the assigned roles, including a sustained left tablet grasp or a dual hold during peg entry. The final column adds a sampled hand contact depth limit. That threshold screens for deep overlap. It cannot establish safety or exclude brief contact peaks.

### Where the gain came from

The primary contrast exceeded the 20-point criterion. On 112 paired starts only the later agent completed the task and on 33 only numerical search did. Six tasks improved, three tied and one declined. The median task gain was 12.5 points. Leaving out one task at a time gave gains from 16.3 to 37.8 points. The camera reversed the typical ordering. Numerical tuning gained 41 official completions over the starting versions but gained no net completions with the required hand roles. The camera alone accounted for 30 additional official completions, all without the specified left-hand hold. On the same 30 scenes the seed also pressed the shutter. The manipulation audit therefore changes the interpretation of the numerical gain. The agent itself still failed every official camera trial at minute 15.

The following contrasts are descriptive. Relative to the five-minute seed the agent gained 37.5 points (34.7 to 40.3) and numerical tuning gained 12.8 (10.6 to 15.3). Relative to the numerical incumbent the later agent gained 31.6 points with the hand roles required (28.8 to 34.4) and 31.9 with the additional contact screen (29.7 to 34.1). Limiting numerical proposals to the number of new agent sources where available gave 199/320. Taking the last numerical proposal regardless of validation gave 194/320. Across the six single-arm tasks, the three numerical searches reached 91, 90 and 126 completions out of 192. Those restarts share both initial code and test cases. The later agent reached 192/192.

### What would falsify this interpretation?

The result warrants a stronger numerical comparison with the early stopping rule removed, more validation scenes and a richer set of editable parameters. Does the gap persist when actual command counts are closer? Could a better task score remove it even without changing controller structure? Each agent's final program differed in syntax from its seed after numeric normalization. The count can include incidental edits. These data cannot assign credit to a particular edit or establish a scaling law.

From minutes 5 to 15 the agents made 75 submissions with 55 new sources, 42 distinct new syntax patterns across tasks, 418 development episodes, 219,308 commands and 2,394.3 measured CPU seconds. Numerical search tested 59 programs including the ten seeds, with 109 episodes, 106,878 executed commands, 111,866 charged and 1,034.3 CPU seconds. Five failed episodes were charged full horizons. Two additional numerical restarts per single-arm task used 101 programs, 173 episodes including six failures, 151,931 executed commands, 157,218 charged and 1,246.8 CPU seconds. Evaluation used 46 distinct versions within tasks, 1,472 starts including repeats across programs, 1,212,194 commands and 11,064.3 CPU seconds. The audit and statistical analysis used 238.9 more CPU seconds, including 23,584 replay commands. These totals exclude common prefix discovery and overlap campaign accounting. Token counts and model costs are unknown. No additional paid API was used.

[Per-task outcomes and Wilson intervals](../tables/dex11_search_outcomes.csv) · [Paired estimates](../tables/dex11_search_summary.csv) · [Task differences](../tables/dex11_search_comparisons.csv) · [Camera behavior](../tables/dex11_search_camera.csv) · [Search resources](../tables/dex11_search_resources.csv) · [Evaluation resources](../tables/dex11_search_evaluation.csv)

## Registered follow-up with continued tuning

The early stopping rule may explain the apparent advantage of the coding agent. We are testing this on all 33 original frozen discovery trajectories. This follow-up reuses known program families. It will use new initial states. We extended the set of safe numerical edits to include real constants inside loops and array concatenations. All 33 five-minute submissions are eligible, including the two Hanoi prefixes previously outside the operator's reach.

The procedure records the incumbent at the first three successes but continues proposing edits until the remaining command budget cannot cover another episode. It gradually expands the validation bank to six starts. Invalid actions consume a full horizon. The aggregate budget is 653,841 simulator commands with a distinct ceiling for each agent trajectory. Early and late choices on the same search isolate continuation under these rules. Other differences from the earlier comparison also include the broader editing rules and new development scenes.

We will freeze all choices before drawing 32 matched scenes per session. The primary contrast is official completion at minute 15 minus the final numerical incumbent. We average within task, then across 11 tasks. We will resample sessions within task and paired starts within session, 10,000 times. A gain of at least 15 points with a positive lower 95% interval would support a material difference here. A remaining gap could reflect search, representation or feedback quality. It would not estimate the causal effect of reasoning alone. No test outcome is available at registration.
