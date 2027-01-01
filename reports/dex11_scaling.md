# When did nominal manipulation emerge?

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
