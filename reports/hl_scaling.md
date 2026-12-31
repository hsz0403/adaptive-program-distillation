# Discovery time and reliability

## Why a valid search lost an effective controller

![Development trajectory and component interventions](../figures/x24_drift.png)

**Question.** Numerical branch AM84 fell sharply in the final checkpoint even though its submitted file was valid. X123 used only its private development history and new starts on 39 development settings for a diagnostic. It was chosen because of a test failure. It cannot estimate the frequency of this problem. Neither the primary study nor its scoring changed.

Each round chose a proposal only if it beat the incumbent on that round's small common sample. The winner could still drift away from good performance on the broader population. In 678 rounds after minute 30, an exploratory least-squares split put the mean incumbent score at .880 in the first 427 rounds and .212 in the next 251. Search continued to accept 158 changes in that second segment.

The transition nearest the split changed one calibration movement. It increased the two-case development objective from 2.687 to 2.739. Both original cases and both next-round cases replayed exactly for the selected program. On the 39-setting comparison it instead lowered retained performance from .724 to .601, a paired change of −.123 [−.226, −.033]. Sixteen settings improved and twenty deteriorated. The error of the second estimated angle increased by .312 radians on average. This single change cannot explain the full later deterioration.

| Controller components | Retained work | Reset work | Mean absolute error on axes 1 and 2, radians |
|---|---:|---:|---:|
| First minute | .924 | .882 | .0001, .0006 |
| Minute 30 | .932 | .894 | .034, .008 |
| Final movement with minute 30 estimator | .214 | .173 | .024, .853 |
| Final estimator with minute 30 movement | .002 | .002 | 2.142, .541 |
| Final version | .001 | .005 | 2.132, 1.401 |

Holding the earlier movement fixed and replacing only the estimator lowered retained performance on all 39 settings, by .931 [.913, .945] on average. Changing only the movement cost .719 [.606, .823]. The interventions overlap in their effects. They are unsuitable for adding up causal shares. On the first fixed example the earlier version reached the velocity criterion by action 17. The final version never did.

These are pointwise 95% intervals from 50,000 paired resamples of settings conditional on this trajectory and the post hoc split. A separate check reconstructed the split and all 56 differences and checked 222 recorded trajectories. Total diagnostic use was 752,500 commands, 903 episodes, 23.5 CPU seconds and 58 reserved core seconds. No model, paid API or GPU. Should the numerical comparison protect the starting controller and reserve final commands for a broader validation sample? Test this separately without rewriting any failed path.

[Development averages](../tables/x24_drift_progress.csv) · [Variants](../tables/x24_drift_variants.csv) · [Paired effects](../tables/x24_drift_effects.csv)

## Accounting for the Spin discovery gain

X69A uses only the published means by path. Let N denote nominal work, C work from reset on a shifted device and H work with one saved support. By identity, H = N + (C − N) + (H − C). The table expresses the corresponding changes in percentage points. The third term measures the incremental value of one record.

| Scope and interval | Total | Nominal change | Change in cold shift penalty | Change in record benefit |
|---|---:|---:|---:|---:|
| Standalone, 1 to 60 min | +86.43 | +84.30 | +1.56 | +0.57 |
| Module, 1 to 60 min | +4.22 | +7.57 | −0.04 | −3.32 |
| Standalone, 15 to 60 min | +1.80 | +2.36 | −0.04 | −0.52 |
| Module, 15 to 60 min | +0.68 | +0.95 | +0.01 | −0.28 |

All five modules lost incremental memory value between minutes one and sixty while improving their retained scores. The change in that value was −3.32 points [−4.28, −2.28] with modules and +.57 [.31, .81] standalone. Descriptive 95% limits enumerate all 3,125 ordered five-index resamples. The cold and nominal starts differ. These sums do not identify causal mediation. The aggregate analysis cost 2.4 CPU seconds without further rollouts.

[All decompositions](../tables/x24_components_a_parts.csv) · [Path-level differences](../tables/x24_components_a_versions.csv)

## Tongs numerical opportunity before opening the performance panels

![Actual command exposure and local comparisons](../figures/x24_num_d_exposure.png)

Across 20 branches, one had no adjustable numbers. The remaining 19 used 9,018,225 commands in 8,673 evaluations, including incumbent retests. Of 6,925 new proposals, 245 were invalid, 3,805 tied the incumbent and 1,281 improved on it. Only 649 became incumbents. One later incumbent failed, separately from the proposal rejections. A standalone path had 526 scored proposals and all 526 tied. Local ties can reflect poor resolution of the development objective. The denominator and meaning of a numerical update differ across tasks. The comparison with hour-budget programs remains blinded pending complete checks.

[Window costs](../tables/x24_num_d_window.csv) · [Cumulative costs](../tables/x24_num_d_cumulative.csv) · [Shares](../tables/x24_num_d_shares.csv)

## Spin discovery improves control much more than retention

![Held-out Spin by search deadline and controller inheritance](../figures/x24_scale_a_curves.png)

**Question.** Does time to change a program's structure buy better control or better use of past experience? X21A compares all 30 Spin attempts, five per combination of advertised deadline (1, 5 or 60 minutes) and scope (standalone S or a module M with the frozen A4 motor). The ten hour-long trajectories supply correlated checkpoints. Separate numerical continuations start at minute one with the agent's subsequent command ceiling. They use a researcher-designed objective and search. This comparison cannot isolate structure from objective choice, debugging, strategy or interactions actually consumed.

**Independent test.** Each of five replication indices shares 128 new devices across versions. Two hidden angle shifts per device are uniform within ±.35 radians. Two nominal starts, one 500-action support and two fresh shifted starts per memory condition measure the fraction of 1,000 actions attaining the Spin velocity criterion. Programs never update between readouts. Adjacent devices exchange state. An absent version scores zero. Of 130 version opportunities, five numerical entries were unavailable across two stopped searches. Checks accounted for 16,000 available device-version assignments and 123,869,000 simulated commands. Charging a failed support against the downstream score left every primary difference unchanged.

| Mean after support | 1 min | 5 min | 15 min | 30 min | 60 min |
|---|---:|---:|---:|---:|---:|
| Standalone, hour trajectory | .116 | .705 | .962 | .974 | .980 |
| Standalone meeting .80 | 0/5 | 2/5 | 5/5 | 5/5 | 5/5 |
| With motor, hour trajectory | .929 | .939 | .965 | .969 | .971 |
| With motor meeting .80 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| Standalone, advertised short deadline | .163 | .923 | | | |
| With motor, advertised short deadline | .924 | .946 | | | |

The five-minute standalone checkpoint lagged the explicitly short attempts by .218 [.055, .382]. Every paired index favored the short attempt. Search timing and the available strategies differed, so this association warrants a randomized resource comparison. The last 45 minutes added .0180 [.0102, .0278] standalone and .0068 [.0052, .0084] with A4. At sixty minutes the median, best and sample standard deviation were .9810, .9826, .0021 standalone and .9713, .9749, .0029 with A4.

| One-hour advantage after support | Mean | Whole path interval | Device interval conditional on paths |
|---|---:|---:|---:|
| S over own first minute | +.8643 | [.8035, .9508] | [.8559, .8726] |
| S over numerical continuation | +.8102 | [.7546, .8968] | [.8047, .8158] |
| M over own first minute | +.0422 | [.0361, .0485] | [.0385, .0460] |
| M over numerical continuation | +.4211 | [.0386, .9692] | [.4181, .4243] |

**Uncertainty.** The four primary rows use 50,000 bootstrap draws and 99.375% intervals for eight comparisons across two tasks. Resample whole indices or complete exchange pairs within index. All four improve on all five paths. Only the third misses the .05 practical threshold. The smallest attainable two-sided whole-path sign-flip probability is .0625, observed in each row. Five discoveries give weak population inference even when the bootstrap excludes zero. Other intervals are descriptive pointwise 95%.

**Failure concentration.** Numerical controls averaged .1701 and .5502. In M, one stopped branch scores zero, and one available branch fell from .9314 at minute 30 to .0023 at minute 60. Carrying a valid saved file forward or falling back to minute one reduces the M difference to .2354 [.0402, .6036]. Objective failure, drift and invalid commands need separate investigation. No failed branch was removed.

| Terminal performance | Nominal | Reset | Retain | Peer | Retain minus reset | Retain minus peer |
|---|---:|---:|---:|---:|---:|---:|
| S | .9745 | .9746 | .9803 | .1811 | +.0057 [.0031, .0080] | +.7992 [.6744, .8839] |
| M | .9682 | .9684 | .9713 | .2078 | +.0029 [.0014, .0045] | +.7635 [.7086, .8184] |

Memory changed at least one action on every paired terminal job. The first action changed beyond tolerance on 75.6% and 53.4%. Scores improved over reset on 78.4% and 55.9% of starts and deteriorated on 9.8% and 27.4%. Over the last half hour, action sequences changed on 86.2% and 76.6% of starts. The new version improved 64.2% and 33.0%, and harmed 8.6% and 15.4%. Average reset performance improved faster than retained performance after minute fifteen. These outcomes show strong device dependence with a small return to using a correct record on top of current feedback. One support cannot establish continual learning.

**Forecast check.** In five leave-one-path-out predictions of the terminal standalone score, carrying the other paths' preceding mean forward achieved .0061 mean absolute error and beat the fitted shapes. For modules one saturating curve scored .0028 versus .0038 for that reference. No single scaling law is supported.

**Measurement and review.** Evaluation and checks used 4,277.4 CPU seconds and 5,150 reserved core seconds, including a failed checker. Its expected 31 comparisons per path and scope disagreed with the specified 18 version and 10 state comparisons. The revised checker independently recovered 71,680 paired comparisons without changing scores. Terminal files ranged from 8,933 to 23,499 bytes, state was 16 bytes and measured action means spanned 1.44 to 3.81 microseconds. Offline discovery and numerical costs are separate. No paid API or GPU, inference cost unknown. Should a conservative numerical search with feasibility checks and a protected incumbent close the gap? The interrupted-branch development continuation passed its pilot checks (X121L, fcc2534e4ddf0118). We will keep those outcomes distinct and inspect the legal regression on development starts.

[Individual versions](../tables/x24_scale_a_individual.csv) · [Distribution](../tables/x24_scale_a_distribution.csv) · [Paired effects](../tables/x24_scale_a_effects.csv) · [Threshold crossing](../tables/x24_scale_a_crossing.csv) · [Support audit](../tables/x24_support_a_effects.csv) · [Fallback](../tables/x24_fallback_a_means.csv) · [Held-out forecasts](../tables/x24_forecast_a_errors.csv) · [Action changes](../tables/x24_action_a_rates.csv)

Can the coding agent use more discovery time to develop new control structures, or does it mainly tune constants? We record development-selected, time-stamped versions from each solver. The latest eligible selection at 1, 5, 15, 30 and 60 minutes is binding within its trajectory. Missing submissions count as discovery failures. A controller retained after search stops cannot be described as further reasoning. Independent short sessions test whether knowledge of a shorter deadline changes the strategy.

## First five-minute sessions

The opening comparison allocated five minutes and two CPU cores per session. Command limits were two million for Spin and 100,000 for tongs. The ten attempts comprised one each of standalone adaptive, inherited module, nominal, robust feedback and second-stage adaptive discovery per task. Each made a selection by both the one-minute and five-minute deadlines. The agents issued 10,210,587 simulator commands combined. Three development requests returned an error. All final programs could execute on fresh pilot draws. There was no additional paid service or GPU.

[Archived discovery counts](../tables/x24_discovery.csv) · [Pilot outcomes](../tables/x24_pilot.csv)

The table repeats a session's final totals across its checkpoints. Count them only once. Resets include partial trajectories. Checkpoint counts include only requests finished by that deadline. Structural and tuning labels count agent-designated submissions. Some self-reported candidate counts disagree with archive annotations, so the number of distinct evaluated policies is unresolved. Per-agent inference tokens and expenses are unavailable.

These records establish operational feasibility. There is no independent scaling conclusion yet. The unit of discovery is one agent session. Scores from different cutoffs of that session are correlated. The next comparison needs independent short runs, genuinely longer structural search and fixed-structure numerical optimization. A central review question is whether the same quantity of simulator interaction yields different outcomes when search can modify structure. The prespecified competence thresholds are .80 mean Spin fraction and .50 tongs success. Nominal and shifted scores are distinct endpoints.

## Second five-minute wave and separate short searches

Ten further five-minute sessions archived a program at both deadlines. They used 10,197,242 simulated commands in 163 development requests. Separately, four solvers told they had only one minute each made an eligible selection within that time. Those four used 479,470 commands in 19 requests. No request in these two groups returned a nonzero status. Program availability does not imply competence. The three independent hour-budget trajectories are still in progress. No performance from them enters this update.

## Numerical comparator

A separate researcher-designed search starts from each one-minute selection. It can alter floating-point values while preserving the normalized syntax tree, discrete structure, controller interface and any inherited motor. Match the ceiling to the number of new simulated commands the agent actually completed by a deadline. Unused commands and failures count in the ledger. The same early selection without change is a further comparator. This isolates a restricted numerical continuation under an interaction ceiling. Scoring, elapsed time and the number of proposals can still differ.

The first two Spin branches evaluated 442 and 501 new proposals. They used 1,654,500 of 1,654,588 and 1,878,000 of 1,878,353 available commands respectively. The same incumbent was re-evaluated on matched development cases within each comparison. These are resource measurements only. No test performance is available at this milestone.

### Completed initial numerical branches

All four first branches reached their interaction ceilings within the cost of a last paired comparison. The first tongs branch used 64,800 of 64,931 commands, testing 38 new numerical proposals. Its module counterpart used 85,131 of 87,501 commands, testing 94. The two tongs searches took 434 and 594 seconds of elapsed compute, respectively. They do not represent additional agent reasoning. Across both tasks a second analysis reconstructed the candidate ancestry, choices, normalized structure and logged commands. No proposal was invalid in this batch. The four branches used 1,343.3 measured CPU seconds and 2,400 reserved core seconds. The audit used 2.5 CPU seconds and five reserved core seconds. [Numerical resource table](../tables/x24_numeric.csv)

Observe the unmatched granularity. In this experiment tongs used one development device per comparison because of rollout cost. Spin used two for a full comparison. A large candidate count alone cannot establish search quality. A held-out comparison will also need to include the initial unchanged program.

## What changed between minute one and minute five?

X21V is an operational pilot with **one** clean-task search path per cell and a separate one-minute search. The restricted alternative starts from the corresponding path's first-minute choice. We expected the opportunity to change structure to matter more when no competent motor was inherited. None of these results were given to the solvers. The table reports shifted performance after one support, with fresh readouts on eight Spin or six tongs development devices and two paired starts each.

| Task and discovery | Independent one minute | First minute of five | Numerical branch | Agent at five | Agent minus numerical [95%] |
|---|---:|---:|---:|---:|---:|
| Spin, standalone | .055 | .468 | .534 | .882 | .349 [.341, .356] |
| Spin, module | .915 | .919 | .930 | .941 | .011 [.006, .015] |
| Tongs, standalone | .000 | .000 | .000 | .750 | .750 [.500, 1.000] |
| Tongs, module | 1.000 | 1.000 | 1.000 | 1.000 | .000 [.000, .000] |

Each interval conditions on the particular search path. It uses 10,000 bootstrap resamples of only four or three peer blocks. Even a narrow interval cannot establish reliable discovery. A perfect cell leaves no headroom. The two module searches started with the cost of an earlier motor. A separate agent given a one-minute deadline is confounded with a different discovery. No effect of knowing the deadline is identified here.

The large standalone tongs difference needs particular caution. Its five-minute program scored only 3/12 on nominal starts, 8/12 at reset, 9/12 after one support **and 9/12 when the stored state was exchanged**. The module achieved 12/12 even at reset. These results give little evidence of useful persistent adaptation. Standalone Spin at five minutes averaged .856 nominal, .795 at reset, .882 with its own memory and .053 with exchanged memory. Only the separate larger tests can answer whether this pattern repeats.

The agent and numerical comparator had different development objectives and proposal mechanisms. Restricted search retained all integer structure. Some useful changes cannot be expressed as floating-point tuning alone. A stronger comparison should allow fixed-structure integer search and explicitly assess sensitivity to the scoring procedure. This pilot cannot identify the causal effect of structural reasoning or any universal scaling relation.

X21V used 1,020 distinct evaluation episodes, 822,440 simulated actions, 1,689.1 CPU seconds and 2,104 reserved core seconds. No invalid actions, GPU or paid API usage were recorded. The follow-up compares repeated independent paths with all five nested deadlines. The cost of model reasoning remains unknown. [All program outcomes, state sizes and latencies](../tables/x24_scaling_pilot.csv) · [Within-path comparisons](../tables/x24_scaling_contrasts.csv)

## First genuine hour-budget discoveries

Would longer autonomous search find better motors, more useful memory or both? Three independent contexts received up to 3,600 seconds each, including their own simulator interaction. One discovered Spin from scratch, one discovered tongs from scratch, and one could adapt a supplied, immutable D4. Each chose its candidate on development information. The five deadlines within a path are correlated. We subsequently ran each archive on the same separate development starts for that task. Spin used 12 devices and tongs used 8, each with two starts, one support episode and paired readouts. No outcome affects future inclusion.

![Development performance by discovery deadline](../figures/x24_long_search.png)

| Discovery | 1 min | 5 min | 15 min | 30 min | 60 min | Final reset | Final swap |
|---|---:|---:|---:|---:|---:|---:|---:|
| Spin from scratch | .065 | .467 | .965 | .975 | .979 | .972 | .403 |
| Tongs from scratch | .000 | .375 | 1 | 1 | 1 | 1 | 1 |
| Tongs with D4 | .688 | .938 | 1 | 1 | 1 | 1 | .375 |

The five deadline columns show the fraction of rewarded actions for Spin or successful episodes for tongs after one support. Spin improved .914 [.891, .938] between the first and last deadlines. At the last deadline its retained advantage was .0073 [.0052, .0101] over reset and .576 [.373, .733] over exchange. The latter gap was mostly caused by harm from the wrong calibration. Both tongs discoveries achieved 16/16 with retained or reset memory. The modular policy lost .625 [.188, .938] under exchange, while the standalone tongs discovery stayed at 16/16. A bootstrap sample consisting only of wins gives a degenerate interval. Just four independent tongs pairs cannot establish a population ceiling. All intervals here are descriptive 95% paired bootstrap intervals conditional on each discovery.

**Actual search effort.** Spin, standalone tongs and modular tongs finished at 3,571, 3,332 and 3,551 seconds. The budgets remaining at exit were 2,079, 40 and 584 simulator commands. The last submitted candidates were archived at minutes 54.1, 44.7 and 49.4. Later validation counts toward elapsed cost. The 60-minute point uses the last eligible candidate, with no assumption of further improvement. There were 30, 14 and 18 marks respectively, with 30, 12 and 13 distinct syntax trees after masking numeric literals. Names, formatting-independent refactors and changes in data shape can inflate this proxy for structural revisions. Conversely an exploration that was never submitted does not appear in this count. Two development requests failed on Spin. No readout had an invalid action.

**Metering qualification.** Five standalone and one modular tongs submissions overlapped unfinished requests. The effort table flags request overlap at each submission count and checkpoint. Command accounting at a cutoff includes only completed requests. Some early parts of an hour-long search spend faster than a separately capped short session. Discovery time, simulator usage and independent sessions answer different questions. The numerical controls use the recorded completed-command increments. All three long sessions ended early near the interaction limit. The discovery table's censored flag denotes a broker interruption, while the effort table separately reports early completion.

**Costs and next test.** The long searches used 26,397,297 commands, 10,700 CPU seconds and 22,830 allocated core-seconds together. The development check added 798,384 commands, 1,108 CPU seconds and 1,275 allocated core-seconds. Model prices and individual token counts are unknown. There was no GPU reservation or new API charge. The inherited motor also has an earlier discovery cost. Only one search per cell has been measured here. Replicate paths, test the frozen numerical branches and include a module on Spin before drawing a scaling conclusion. The immediate scientific question is whether the apparent plateau reflects task saturation, a superior fixed motor, or an insensitive shift.

[All readouts, sizes and latencies](../tables/x24_long_development.csv) · [Within-search changes](../tables/x24_long_change.csv) · [Clocks and commands](../tables/x24_discovery.csv) · [Archive diagnostics](../tables/x24_effort.csv)

## Prospective replication of the compute comparison

**Question.** Does continuation of open search improve shifted work after one support beyond the same search's first minute and beyond numerical search with the same additional command ceiling?

Plan five independent searches for each task, standalone or inherited scope, and explicit deadline of one, five or sixty minutes. Every one-hour path yields five correlated deadline versions. Every eligible five-minute or hour-long path also has a branch that changes numbers in the first-minute structure and never sees later proposals. All roles within one replication index see a common sealed evaluation bank. Different indices use fresh banks. Candidate failures count as zeros in unconditional means and competence counts. Report the submitted-only mean separately. The original development banks are excluded.

Each index uses 128 paired Spin devices or 64 tongs devices, two nominal starts, one support and two paired shifted readouts. Across five indices this yields 640 and 320 devices per task, respectively. There are only five independent search replications per comparison. Development cost was about .39 CPU seconds per Spin device and version versus 13.55 for tongs. At 26 versions per index, the estimated tongs evaluation costs about 22,550 CPU seconds per index. Controller failures can increase this cost. Independent repeatability is the limiting factor for a claim about search algorithms.

Use two primary contrasts per task and scope. Compare the one-hour path's final program with its first-minute version and with the final numerical branch. Require point effects above .05 for Spin and .10 for tongs and a positive lower bound. Use 50,000 draws, resampling whole search indices for the main 99.375% intervals over eight contrasts. Report separate conditional intervals from resampling device pairs within each realized index. Preserve all five paired effects. Independently enumerate the 32 possible sign flips under a symmetry assumption. The smallest attainable two-sided probability is .0625. The bootstrap intervals are descriptive at this replication count. We will not infer a general law of compute scaling.

Report calibration gain, exchange harm, absolute scores, competence counts, time to first observed competence, any subsequent deterioration, differences after 15 minutes, actual elapsed effort, numerical candidates, and variation across the independent searches. Keep short explicit sessions separate from milestones of the longer searches. The review question is whether an observed gain survives the numerical alternative and remains useful after conditioning on nominal and cold control.

**Accounting caution.** A corrected count changed one fixed comparator's eligibility. All affected raw measurements remain visible. No standalone or modular numerical-branch parent has a confirmed correction so far. The budget comparison remains provisional during the wider audit. [Correction](economic_analysis.md)

## Numerical effort and audit progress

The first completed long numerical branch changed only three eligible constants in its one-minute program. The verified history comprises 7,992 candidate evaluations, including 6,392 new proposals and 1,086 accepted updates. It executed 23,976,000 of 23,977,121 available incremental commands. The search and verification used 1,410 CPU seconds and 1,446 allocated core-seconds. The branch cannot add new observations or state. A second development comparison will allow a later, richer starting structure before restricting edits to numeric constants. Neither comparison isolates model reasoning alone. [All numerical archives](../tables/x24_numeric.csv) · [Spin audit](economic_analysis.md)

**Audit update.** The initial accounting replay is complete for successful requests. Neither confirmed correction affected an ancestor of the numerical branches. Distinct search effort and the original meter totals remain available in the [effort table](../tables/x24_effort.csv) and the [reconciliation](../tables/x24_accounting_audit.csv).

## A minute to submit or a minute to experiment?

Twenty independent solvers were told they had just 60 seconds. We compared their archives with the first minute of 20 independent five-minute sessions. All 40 had an eligible submission at 60 seconds. We counted commands whose requests completed by the final eligible submission and by the deadline. Completed work can include diagnostics, validation or rejected candidates. It gives an upper limit on fully returned evidence available to the solver. We cannot infer how much of it the agent used.

![First-minute simulator work](../figures/x24_first_minute.png)

| Task and contract | 1 min at selection | 1 min at cutoff | 5 min at submission by 60 s | 5 min at 60 s |
|---|---:|---:|---:|---:|
| Spin from scratch | 374,140 | 374,140 | 219,675 | 231,015 |
| Spin with motor | 107,120 | 157,120 | 61,296 | 261,635 |
| Tongs from scratch | 1,440 | 1,540 | 120 | 1,264 |
| Tongs with motor | 184 | 4,234 | 250 | 250 |

These are separate medians of five searches per column and row. In 6 of 20 explicit one-minute searches and 7 of 20 first-minute checkpoints of longer searches, more than half of the commands completed by 60 seconds came after the archive. No selected submission fell inside a simulator request. Eight requests spanned the first deadline. One out-of-time submission was excluded.

The explicit one-minute group used 2,422,622 commands in 87 requests. One final request timed out with 3,788 commands charged. It was still active when the solver signed off. That leaves 2,418,834 commands in requests completed by the deadline and 2,248,295 before selection. The 16 new searches within this group shared six allocations, using 236.5 CPU seconds and 3,626 allocated core-seconds. The four earlier attempts shared allocations already counted. No GPU or additional paid API service was used. Per-agent inference cost and token counts are unavailable.

This descriptive timing comparison uses exact archived counts for the selected sessions. The five-minute agents had a larger total command budget and no one-minute command cap. Advertised time, scheduling, search strategy and interaction volume may all differ. The first-minute archives do not establish comparable competence. The sealed numerical comparison still matches commands completed between deadlines. A question for review is whether a second comparison should match commands available at the selected submission. [All 40 timings](../tables/x24_first_minute.csv) · [Discovery denominators](../tables/x24_discovery.csv) · [Activity](../tables/x24_effort.csv)

## Can changing the starting structure rescue numerical search?

In a single Spin discovery trajectory, the one-minute program had three eligible numerical constants and never used sensor feedback. The five-minute program had 19 eligible constants and could act on observations and memory. We repeated the fixed-structure numerical continuation from this later point. Each branch received the interaction ceiling corresponding to the commands the agent completed after that branch point. We compared all choices on the identical 12 development devices, in six matched pairs with two fresh starts, following one support. The numerical search saw its own separate development cases.

| After one support | Minute 5 | Minute 15 | Minute 30 | Minute 60 |
|---|---:|---:|---:|---:|
| Agent can revise structure and numbers | .467 | .965 | .975 | .979 |
| Tune numbers from minute 1 | .143 | .141 | .140 | .177 |
| Tune numbers from minute 5 | .467 | .355 | .403 | .478 |

The later branch gained .302 [.278, .327] over the earlier numerical branch at the final deadline. It gained only .011 [−.006, .029] over leaving the five-minute selection unchanged, while the continuing agent gained .512 [.498, .526]. Yet the final gain from memory over reset was just .007 for the agent and .004 for the later numerical branch. Pointwise 95% intervals resample device pairs, conditional on this single path. The experiment demonstrates sensitivity to what is held fixed. The agent could also change its search objective, test suite and proposal distribution. These results do not isolate the contribution of structure or establish a scaling law.

The later continuation used 21,711,000 of 21,711,126 available commands in 7,237 evaluations, with 5,788 distinct proposals and zero invalid proposals. Matched evaluation added 529,000 commands. These additional jobs used 1,532 CPU seconds and 1,606 allocated core-seconds. No GPU or additional paid API use. Total agent inference cost remains unavailable. [All arms](../tables/x24_late.csv) · [Paired effects](../tables/x24_late_contrasts.csv) · [Search effort](../tables/x24_late_cost.csv)

## What did the hour buy?

Six independent one-hour paths now have eligible versions at each of the five deadlines. Across these paths the last selected program was archived between minutes 43.1 and 54.7. Simulator activity continued to minutes 55.0–59.2. Between 5.5% and 18.0% of each search's simulator commands returned after its final archive. The figure shows the six recorded paths. These are exact timings in a continuing study, with no inference about the population of future searches.

![Time of final selection and later work](../figures/x24_search_time.png)

The second wave added three paths. The Spin module used 23,998,781 commands and archived 19 versions. Standalone Spin used 23,999,889 and archived 21. Standalone tongs used 1,199,998 and archived 13, including one archive while a request was in progress. Their requests had 5, 3 and 0 failures. Masking numeric literals left 19, 21 and 11 distinct syntax trees respectively. A changed tree need not encode a different control algorithm. Search ended early on all three paths near the interaction limit.

**Counting correction.** We renamed the candidate field in the effort table to raw_mark_count_sum. Summing the annotations at submission can double-count candidates. One solver reported 1,910 cumulatively at the final mark but its annotations sum to 23,382. Other solvers reported phase counts or individual changes. The raw entries remain available as an audit trail. We cannot establish a reliable number of unique evaluated programs for unrestricted search. We use timestamps, metered commands, archive counts and file identity as separate measures.

**Numerical alternative.** In the first tongs pair, one-minute standalone and modular structures exposed 18 and 1 eligible floating-point constants. Their numerical continuations used 1,198,800 of 1,199,450 and 1,194,736 of 1,196,544 incremental commands. Separate replay verified 888 and 1,421 evaluations, 710 and 1,136 distinct proposed changes, 110 and 88 accepted changes, and zero invalid proposals. Changing just one constant can generate many proposals. The first sealed tongs comparison is under evaluation. We will keep performance masked until all five replication indices for the task are complete.

**Review question.** How much of the search cost should be attributed to validation when late comparisons could have changed the choice, but did not? We charge the whole search. A matched command ceiling addresses simulator work and leaves proposal design, model reasoning and stopping behavior unmatched.

[Search timing by cutoff](../tables/x24_search_clock.csv) · [All attempts](../tables/x24_discovery.csv) · [Archive audit](../tables/x24_effort.csv) · [Numerical audit](../tables/x24_numeric.csv) · [Resource ledger](economic_analysis.md)

## First paired tongs panel sealed

The first of five independent tongs evaluation panels completed all 832 blocks, combining 26 versions with 32 pairs of devices and two readouts per device. This used 29,951 CPU seconds and 31,176 allocated core-seconds. The instrumented status contains completion and error counts only. Performance will remain masked until all five tongs panels finish and the locked analyses run. Three more one-hour searches are in progress. No simulation time is counted as additional model reasoning.

## Nine extended searches have closed

Five Spin and four tongs hour-budget searches now have an eligible version at each requested deadline. The last three had 18, 29 and 11 archived selections. The two Spin searches used 23,999,820 and 23,999,118 of 24 million commands. The tongs search used 1,199,982 of 1.2 million, closing after 3,038.65 seconds. The numerical continuations have separate meters. Development validation continued after the last chosen change, so the final archived choices across all nine paths were made between 41.6 and 55.4 minutes. Session time does not measure continuous reasoning. The last allocation used 4,517 CPU seconds and 22,710 allocated core-seconds.

Two archived tongs versions triggered the static name filter. Inspection found a local numerical scalar with no callable use. Only the two exact reviewed source hashes received an exception. Negative tests still reject direct and member calls. No controller, request history or statistical rule changed. The held-out performance panels remain masked. [Timing](../tables/x24_search_clock.csv) · [All search archives](../tables/x24_effort.csv) · [Numerical continuations](../tables/x24_numeric.csv)

## Prospective prediction check for discovery curves

Before opening the panel outcomes, we committed to a second test of whether curve fitting helps predict a new search. For each task and scope we will withhold a complete search path and all observations from the future deadline. We will fit equal-weight monotone curves on earlier checkpoints from the other four paths, then predict the omitted path at 30 and 60 minutes separately. The score is post-support performance, counting missing versions as zero. The comparison includes the last training mean, the overall training mean, log time, inverse-square-root decay towards an asymptote and two fixed saturation curves with 5- and 15-minute half-times. Carrying forward the omitted path's own previous score uses extra information and will be labeled separately.

We will show signed bias, mean absolute error and root mean squared error. A shape must improve mean absolute error over the last training mean in all eight task, scope and deadline combinations for a consistent advantage. The five fits share training paths. They provide no independent significance test or universal law. Forty synthetic checks of fitting and held-out isolation passed. No measured search performance entered these checks. Protocol fingerprint `a1477e75da2971ab`.

## What does more discovery time improve?

A separate descriptive analysis was fixed before inspecting the scaling scores. Let N be nominal performance, C the cold score under a shift and H the score on that shift after one support. Then H = N + (C − N) + (H − C). We will report how all three terms change with discovery time, including cases where a larger memory benefit accompanies worse final performance. This decomposition is an accounting identity. Different nominal and shifted starts limit mechanistic interpretation.

We will count identical versions, changes in formatting or comments with the same syntax tree, changes that preserve the tree after masking numerical literals, and other revisions. These categories do not measure the number of algorithms considered. Consecutive measurements stay paired within each of five searches. The full set of 3,125 ordered path resamples supplies descriptive spread. No extra samples enter the original family. Protocol fingerprint `c52929c522a1b03d`.

## Initial deadline assignments

The first 15 of 60 assignments produced submissions at both one and five minutes. They used 28,714,056 simulator commands, 209,117 resets and 327 development requests, including six failed requests. No session exceeded its command limit. A local numerical list lookup triggered a conservative syntax rule. The unchanged archived file was reviewed, with five altered variants rejected. No evaluation data were opened. The current effort tables cover 109 completed discovery sessions across all designs.

## Four completed deadline blocks

All 24 independent searches in the first four blocks submitted versions at both cutoffs. The meter recorded 45,882,394 commands and 319,601 simulator resets in 522 requests, seven of which failed. Every attempt stayed within its ceiling. The [archive tables](../tables/x24_discovery.csv) now span 118 sessions from the full campaign. The second paired Spin panel completed all 1,664 blocks, for two of the intended five comparisons. No scaling outcomes have been inspected.

## Half of the deadline assignments have closed

The first 30 assignments comprise ten standalone, ten modular and ten fixed-policy searches across the two deadlines. All 30 archived candidates at one and five minutes. Development used 57,450,304 actions and 402,244 simulator resets in 649 requests, seven of which failed. No search exceeded its interaction ceiling. The ten shared allocations used 2,667 CPU seconds and 26,268 allocated core-seconds. Agent inference costs and per-search token counts are unknown. Across all designs, the [checkpoint archive](../tables/x24_discovery.csv) now covers 124 closed sessions.

These are completion and measurement results. The independent ranking and outcome trials require all 60 sessions. The next group consists of three separate one-hour searches, two on tongs and one on Spin. The first three paired scaling panels remain masked. Should efficient discovery be compared by time, simulator opportunities or measured work? Each gives a different denominator, so we retain all three.

### Why a numerical search can spend its budget without finishing trials

In one closed tongs development search, 49 of 708 proposed mutations produced invalid orientation quaternions and nine exceeded action bounds. All 58 consumed their full reservation. Including incumbent evaluations, the search made 887 evaluations, executing 1,122,300 commands and charging 1,197,450 against a ceiling of 1,198,398. This distinguishes reserved interactions from completed ones. The invalid proposals were retained in the failure ledger. No repair or re-ranking of this search was allowed. Held-out scaling comparisons remain masked until their groups and independent checks are complete.

## Twelve extended trajectories now archived

Three further one-hour assignments ended after 3,567.8 to 3,587.0 seconds. The Spin module used 23,999,650 actions. Standalone tongs used 900,329 and a tongs module used 1,015,354. Five failed development requests were retained. Each search supplied an eligible candidate by every deadline. Total measured interactions exceeded the exposures available at selection, as some development work continued after the candidate was chosen. A static screen flagged a local arithmetic variable with the name of a forbidden operation. Review confirmed four local arithmetic uses and no call or imported attribute. An exception is bound to that exact unchanged program. All other checks remain in place.

This brings the extended factorial study to three searches per task and role of a planned five. Three more are under way. Development anecdotes do not enter the locked performance analysis. Numerical continuation has begun for all three newly archived paths. The [search clock](../tables/x24_search_clock.csv), [archive](../tables/x24_discovery.csv), [effort](../tables/x24_effort.csv) and [numeric budgets](../tables/x24_numeric.csv) carry timing and failure details. Discovery-specific model tokens and prices remain unknown.

### Discovery breadth and discovery duration are different interventions

On a separate test, the development-selected fixed program from five short searches gained 19.07 points over a uniform draw from those five. One unusually strong program accounts for most of the gain. The comparison is conditional on a finite roster. It provides no evidence about what happens when the same model continues revising one discovery for an hour. [Complete ranking analysis](economic_analysis.md)

### Masked progress at 12:49 UTC

Three of five independent Spin panels and two of five tongs panels have completed execution. Their scores remain sealed. Twelve hour-long attempts had reached their full deadline in the previous archive. Three more are running. Thirty short deadline-specific attempts remain scheduled in the protocol after the extended cohort. The review requires all five panels for a task before opening its comparisons.

## Fifteen of twenty extended searches archived

All fifteen submitted an eligible program at all five deadlines. The latest standalone Spin, modular Spin and standalone tongs searches ended at 3,457, 3,548 and 3,582 seconds. They issued 23,999,854, 23,999,996 and 828,942 simulation commands. The first two had almost exhausted the cap and made their last selected submission at 3,231 and 3,390 seconds. Respectively 781,175 and 2,084 commanded actions returned after those selections. We preserved all three failed requests in this wave. Each search had one task and one role. A solver's internal development checks do not count as independent test performance.

The following medians summarize the eight Spin and seven tongs long searches available at this cutoff. A distinct source file can differ only numerically. A distinct syntax tree after masking numbers is also an imperfect measure of structural change. It can count refactorings or miss behavioral changes. We have no direct measure of the number of reasoning steps.

| Minute | Spin files | Spin masked trees | Spin commands available at selection | Tongs files | Tongs masked trees | Tongs commands available at selection |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 2 | 2 | 77,226 | 1 | 1 | 150 |
| 5 | 4 | 4 | 2,741,109 | 3 | 3 | 53,343 |
| 15 | 9.5 | 9.5 | 7,268,847 | 7 | 6 | 229,159 |
| 30 | 15 | 14.5 | 12,971,296 | 10 | 9 | 547,377 |
| 60 | 24.5 | 24 | 22,734,141 | 13 | 11 | 983,422 |

Median command counts are rounded to the nearest whole action. The same calendar time permits quite different simulator exposure across tasks. The new three-session allocation used 7,419 CPU seconds and 22,554 reserved core-seconds. No GPU or paid API. Per-session model cost remains unknown. Numerical-only branches are running under the same simulator-command ceilings. Completed test panels remain sealed pending five verified panels for each task.

[Time and exposure](../tables/x24_search_clock.csv) · [Archived candidates](../tables/x24_discovery.csv) · [Program revisions](../tables/x24_effort.csv) · [Numerical search](../tables/x24_numeric.csv)

### Fourth Spin panel sealed

At 13:50 UTC the fourth independent Spin panel had completed all 1,664 paired program-by-device blocks with no recorded execution errors. We have kept outcomes masked until all five panels and the independent analyses for this task finish.

Two completed one-hour numerical branches for this replication used 22,904,555 and 23,427,002 actual development actions under limits of 23,945,726 and 23,777,767. The branches generated 6,384 and 6,341 new candidate programs, including 348 and 119 invalid proposals respectively. With full charges for invalid attempts, total debits were 23,943,000 and 23,776,500 actions. Neither branch received coding-agent updates after the first minute. The two searches shared an allocation of 4,780 core-seconds and used 4,596 CPU seconds. Their matched command ceilings do not imply equal wall or model computation.

## How much of an equal simulator allowance reaches a new candidate?

**Development accounting pilot.** Two numerical searches on DexJoCo pinch_tongs received ceilings differing by 684 commands out of almost 1.2 million. One attempted 708 new proposals. The other attempted 1,170. Early completion in the second search saved 781,649 commands across valid trials. Equal command ceilings can support different numbers of opportunities to improve, even with the same numerical search rule.

![Command allowance used for proposals, incumbent checks and failed attempts](../figures/x24_search_use.png)

We checked four branches continued from a one-minute program with the syntax held fixed. Only the development records were examined. The inherited module receives a frozen motor that has an unmatched acquisition cost. Within each numerical round, proposals compete against the current best program on identical new physical draws. One scored Spin trial runs a 500-command support and a 1,000-command readout per condition. Tongs uses 350 commands of support and up to 1,000 more commands, stopping at task completion. A failed trial is charged at its full planned length. The second accounting implementation regrouped all 18,263 evaluations independently.

| Starting program | Command ceiling | Valid new proposals / attempts | Ceiling spent scoring proposals | Tied incumbent among scored proposals | Accepted rounds |
|---|---:|---:|---:|---:|---:|
| Spin standalone | 23,945,726 | 6,036 / 6,384 | 75.6% | 33.6% | 1,009 / 1,598 |
| Spin module | 23,777,767 | 6,222 / 6,341 | 78.5% | 7.4% | 1,117 / 1,587 |
| Tongs standalone | 1,198,398 | 650 / 708 | 73.2% | 29.1% | 115 / 179 |
| Tongs module | 1,199,082 | 1,170 / 1,170 | 81.0% | 58.8% | 82 / 296 |

On tongs, 1,016 readouts in the modular branch ended early. In the standalone branch none ended early and 58 proposals failed. The larger number of candidates in the module came with more ties. In 89 of its 296 rounds every scored proposal equaled the incumbent. The standalone count was 25 of 179 rounds. A tie is on the entire development criterion, which includes physical progress. It need not indicate identical actions or memory.

The four limits total 50,120,973 commands. Valid new proposals used 38,616,515 and checking the incumbent on the same conditions used 10,018,586. Another 16,207 commands ran in failed trials. The remaining failed-trial debit was 1,463,093 unexecuted commands. The balance of 6,572 commands could not fund another round. Early completion is already reflected in the executed counts. It must not be added to them.

These are exact counts for four trajectories chosen for a software check, with one observation per task and role. There is no defensible between-search confidence interval from this pilot. We will repeat the audit across all 40 planned numerical branches and report per-path ratios as well as pooled counts. No scores from the masked comparison entered this accounting. The numerical alternatives sought improvements using supervisor-defined criteria. Agents chose their own measurements. The ability to evaluate more alternatives can depend on a strong starting motor. Could success-dependent stopping itself amplify an initial competence gap?

This pilot reused existing simulations. The new checks took 3.15 CPU seconds and 15 reserved core-seconds. The underlying searches used 20,249 CPU seconds and 20,581 reserved core-seconds. No new inference calls by the policies, GPU time or paid API. Offline model costs remain unknown.

[Additional expenditure in each interval](../tables/x24_num_v_window.csv) · [Complete cumulative accounts](../tables/x24_num_v_cumulative.csv) · [Fractions and denominators](../tables/x24_num_v_shares.csv)

## Eighteen completed long searches at 14:07 UTC

The first 18 independent attempts with a one-hour allowance produced 90 time-stamped selections. All had an eligible file. The [search clocks](../tables/x24_search_clock.csv) now include five standalone attempts per task and four inherited-motor attempts per task. The additional fixed controls will be identified separately. A path contributes five correlated files. A mark records a submission and may repeat an earlier file.

| Newly archived search | Actual seconds | Submissions | Distinct files | Commands | Commands completed after last selection | Failed requests |
|---|---:|---:|---:|---:|---:|---:|
| Spin standalone | 3,583 | 29 | 28 | 23,999,960 | 5,400 | 0 |
| Tongs standalone | 3,406 | 16 | 16 | 1,199,732 | 238,390 | 1 |
| Tongs inherited | 3,494 | 10 | 10 | 1,199,998 | 245,887 | 1 |

The last selected tongs versions in these two searches were both submitted around minute 39. About one fifth of the total commands returned later. Selections can persist during validation or unsuccessful revisions. Equating all work done before a deadline with information available to the selected program would overstate its development exposure. The number of proposals reported by the solvers also uses different counting conventions. We use metered commands for the numerical comparisons.

An automated check rejected the name of a local scalar in three tongs versions. The only uses were assigning a measured value and multiplying by a number. Review was restricted to those three exact file digests. No access to a file, imported function or simulator was involved. All policies were retained byte for byte. No masked outcomes were used in this decision.

The third tongs panel is sealed and submitted. Four Spin panels and two tongs panels have completed simulation. Each task requires five panels plus independent checks before interpretation. These are process counts, so there is no sample estimate of policy quality here. [Full development ledger](../tables/x24_discovery.csv) · [Version counts](../tables/x24_effort.csv) · [Matched numerical branches](../tables/x24_numeric.csv)

## A numerical program lost eligibility after a successful change

**What failed.** On a fourth long tongs module, the fixed-structure numerical alternative accepted a joint update to a calibration value and a lower action limit. The previous program missed the official objective on that comparison. The update succeeded both on the support and the readout. On the very next device it issued commands outside the permitted range, first on command 32 of the support. Under the frozen rule an invalid incumbent ends the search. The failed branch stopped after 50 evaluations in ten rounds, including 13 invalid evaluations. It executed 29,802 commands and was charged for 42,802. Its later filings are unavailable. No new policy can be substituted into the primary comparison.

![Physical completion and valid success after separating two edits](../figures/x24_limits.png)

The automatic search protected explicit array clipping bounds and named limit definitions. A scalar bound expressed differently remained eligible. X107 reproduced the original acceptance and failure, then crossed the two changes independently at fixed motor structure. Each variant had a separate 350-command support and a fresh readout of up to 1,000 commands on each of the 39 original varied development devices with new matched starts. Physical completion was measured after normal simulator clipping, even if a command failed the action contract. Any invalid support or readout disqualified that paired success. No changes reached the original program or evaluation.

| Development variant | Valid pairs | Physical completions | Valid successes |
|---|---:|---:|---:|
| First-minute program | 39 | 34 | 34 |
| Preceding incumbent | 39 | 22 | 22 |
| Calibration change only | 39 | 34 | 34 |
| Lower limit change only | 15 | 22 | 0 |
| Both changes as accepted | 16 | 34 | 14 |

The calibration change alone rescued 14 successes and lost two versus the preceding incumbent, +.308 [.128, .487]. Adding the changed limit caused 20 losses of credit, −.513 [−.667, −.359], with no change in which tasks physically completed. All violations were on a single action coordinate. The first-minute program also achieved 34 valid successes. This case shows how a control constraint can drive reliability and how little can be inferred about the need for structural invention from a failed numerical branch. It cannot estimate the rate of such failures in other searches.

We rechecked 98 stored action traces including the original pair of conditions. Estimates use pointwise 95% paired bootstrap intervals on the 39 development profiles. This diagnostic consumed 410 episodes, 158,235 commands, 680.4 CPU seconds and 763 reserved core-seconds. Zero GPU time or new paid API. Original discovery cost is separate. [Acceptance and failure](../tables/x24_limits_rounds.csv) · [All variants](../tables/x24_limits_profiles.csv) · [Paired differences](../tables/x24_limits_differences.csv)

### Locked sensitivity to missing alternatives

Before opening the aggregate test results, we fixed a supplementary analysis under commitment **707340b8bb3a17cc**. Retain each primary zero. Separately ask what happens when an unavailable numerical outcome falls back to the first minute, to the latest available numerical checkpoint, or when reporting only pairs with two eligible results. A conditional subset can be selective. We will show path-level estimates, empirical whole-path bootstrap intervals and logical bounds that leave the missing counterfactual unspecified. This sensitivity analysis uses no new held-out scores or extra search. It changes no frozen stopping rule. Should a comparison of search methods emphasize delivered programs, quality conditional on delivery or both?

### A proposed test of time and simulation access

Early standalones on Spin used about 1.89 to 2.00 million commands within five minutes, versus roughly 35 to 67 thousand on tongs. This motivates a separate design, **eb43905629dfb6b2**, which independently assigns five or fifteen minutes and a small or large command cap. The proposed complete design has nine four-way blocks per task. All four searches in a block would face the same set of development devices. Only the available time, allowed commands and archive deadlines would differ in the instructions. Randomization and task balance checks passed. No such session has started. The twelve-hour review will decide whether to invest the additional search time. The intervention measures resource availability. It cannot isolate internal model reasoning time.

### Would a reduced design support the planned inference?

We verified the proposed two-factor analysis using synthetic outcomes. The checks recovered 276 contrasts or uncertainty diagnostics across two tasks and both proposed sizes. With six blocks, the smallest possible two-sided sign probability is 2/64, giving a first Holm threshold comparison of .1875 after adjustment across six primary tests. With nine blocks, these values are 2/512 and .02344. Six blocks therefore cannot meet the prespecified family criterion. Even nine require very consistent signs. Replicating devices alone does not fix that limitation. The check used 7.0 CPU seconds with zero agent runs, GPU seconds or paid API cost. Whether to run the full study will turn on resource availability and the importance of this specific contrast at the twelve-hour review.

## Verification before the compute intervention

The existing command-limited stationary driver was tested with four previously frozen discovery attempts and six versions on each task. These are fixtures outside the proposed experiment. Two device pairs per task were sufficient to exercise the measurement paths. We ran the first pair again without sharing responses to identical inputs. Across tasks, all 408 replay episodes matched in action digest and raw outcome, and support states agreed. A separate reconstruction checked 384 scored readouts and 132 computed contrasts on numerical fixtures. The Spin velocity event and tongs pinch and lift rule were recomputed from physical trajectories. No software disagreement occurred. There is no efficacy estimate or statistical interval from this check. It used 751,825 simulated commands in 836 physical executions, 1,230.7 CPU seconds and 1,491 reserved core seconds. No GPU or new paid API. The additional agent study remains conditional on the twelve-hour review.

### When is a valid readout insufficient?

X111 was set before the first analysis of any five-panel results, fingerprint **f260f3cd0661a2e7**. The existing scaling outcome credits valid readouts after support. An invalid action during support could still have produced a record. Without changing the primary outcome, we will check whether requiring validity of both support and readout changes either original comparison, using the donor's support in exchanged conditions. Missing executables receive zero credit in both definitions. We will show counts of invalid supports, lost positive outcomes, effects for all five paths and pointwise 95% sensitivity intervals enumerating the 3,125 ordered whole-path resamples. The extra audit offers no new way to pass the original test. The proposed crossed resource study would use the stricter definition from the start.

## All 20 long adaptive discovery paths have closed

All five from-scratch and five modular adaptive attempts per task had an eligible filing by each of the five deadlines. This supplies 100 correlated selections across 20 adaptive trajectories. The first hour-budget robust control also filed at all five cutoffs. Three more fixed Spin attempts are underway. These are observations about discovery and availability. Held-out quality requires the remaining numerical controls, full panels and independent checks.

| Newly archived role | Time observed in seconds | Marks | Distinct syntax after masking numbers | Commands | Last filing in seconds | Last request returned in seconds | Failed requests |
|---|---:|---:|---:|---:|---:|---:|---:|
| Spin module | 3,573.77 | 24 | 24 | 23,999,171 | 3,313.89 | 3,528.10 | 2 |
| Tongs module | 3,584.32 | 11 | 10 | 883,175 | 2,887.45 | 3,571.43 | 1 |
| Fixed Spin | 3,567.12 | 20 | 18 | 23,999,213 | 3,165.51 | 3,543.82 | 2 |

The newly closed allocation used 7,701 CPU seconds and 22,254 reserved core seconds. Combined observations from all 21 hour-budget searches total 274,820,259 commands and 5,037,199 resets across 3,127 simulator requests, of which 29 failed. Syntax counts are proxies. A validation after the last mark may inform a decision to stop without changing the filed code. We cannot measure the separate reasoning fraction or price per filing. GPU use and additional paid API spending were zero.

**A second numerical edge case.** The first-minute file in the fifth long tongs module had no eligible numerical constants under the original rule. We verified the unchanged file and absence of proposals. The numerical control uses the first-minute version at every later cutoff with zero executed commands in the branch. The unused ceiling remains reported. This differs from the earlier branch that became unavailable after a permitted update produced a bad command. Including all attempts can estimate what the prespecified optimization procedure delivers. It cannot reveal how a parameterization chosen for easier tuning would fare.

[Search clock](../tables/x24_search_clock.csv) · [All 136 attempts with archives](../tables/x24_discovery.csv) · [Revisions](../tables/x24_effort.csv) · [Checked numerical branches](../tables/x24_numeric.csv)

## Can the prior episode still change an action after the next one?

A program may keep a running record yet use only the most recent measurement. It may also overwrite every field at the end of a job, while its prior record has already changed which observations it receives. X113 separates these possibilities in development. This is a test of how an executable uses information. It cannot establish learning or task utility.

Call two fresh support starts on a device A and B. Record the full sensor stream for B when starting cold. Next compare experiencing B directly after A with receiving that exact original B stream after A. During the latter intervention we record intended commands without using them to move the simulator. The program may use its own commands during the update. Holding observations fixed therefore still allows a path through those internal decisions. Finally, compare the resulting programs on a third identical, non-updating 100-action observation prefix.

| Comparison | Question |
|---|---|
| A or B alone versus cold | Can a single support affect action? |
| A then B versus B alone | Can an earlier experience influence action after the latest job? |
| A then the recorded B stream versus B alone | Does earlier influence persist given identical latest sensor inputs? |
| Natural versus recorded B after A | Does the changed stream matter? |

The sample includes both the minute-one and final hour selections of five standalone and five modular discoveries per task. Each task uses 24 new stationary development devices with common starts across discoveries. A change is material for this diagnostic if a component differs by more than 0.0001 in any command on the prefix. We also report two other thresholds, changed fractions, first difference, state differences without action differences, unavailable programs and invalid sequences. Actions are in native units and magnitudes cannot be compared directly between tasks. Invalid histories do not count as demonstrated changes. The planned descriptive 95% intervals use joint bootstrap draws of whole discovery paths and independent devices. All other studies retain their locked criteria.

**Fixture test.** Two unrelated five-minute archive files per task on four development devices exercised 22,000 physical commands and 21,600 replay actions in the completed fixtures. Raw action arrays and sensor prefixes passed an independent check. The first tongs check failed because it assumed independent layouts must have different first hand observations. We replaced this assumption with a check of distinct start identifiers and reran the identical bank. All eight tongs comparisons began with the same sensed hand posture across the two starts. The fixture sequence used 52.4 CPU seconds including the failed attempt, whose unfinished command count is unavailable, with zero GPU or paid API. Model discovery charges are separate and unknown. These checks do not estimate efficacy. Can extra discovery time change how long a past observation remains actionable?

## Keeping an earlier record can look like learning from two episodes

**All ten final Spin controllers kept the exact record from their first support after the second support.** Earlier experience changed actions relative to using only the latest episode on 40.0% of standalone and 19.2% of modular prefixes, yet no action changed relative to keeping the first record. A history can therefore influence behavior even when a second experience adds nothing to memory.

X113 used five independent hour-budget paths per task and role, each measured at two correlated cutoffs. All 40 files were available. We used 24 fresh stationary development devices per task and three independent starts per device. After one or two 500-command Spin or 350-command tongs supports, a fresh 100-command observation prefix was shared across interventions. We count a material action change when any component differs by more than 0.0001 in its native units. No task reward is inferred from open-loop replay.

![Effect of earlier experience with and without fixed recent observations](../figures/x24_history_input.png)

| Final program family | Latest support versus cold | Both supports versus latest alone | Earlier history with latest observations fixed | Both supports versus first alone |
|---|---:|---:|---:|---:|
| Spin standalone | 93.3% | 40.0% [0, 80.0] | 40.0% | 0% |
| Spin module | 90.8% | 19.2% [0, 60.0] | 19.2% | 0% |
| Tongs standalone | 100% | 0% | 100% | 13.3% [0, 42.5] |
| Tongs module | 100% | 0% | 0% | 0% |

Pointwise 95% intervals resample five whole discoveries within group and 24 whole devices in 50,000 draws. The 120 prefixes per cell are crossed observations, not 120 discoveries. Ceiling and floor observations yield degenerate bootstrap intervals. Identical records in the Spin group occurred in all 240 final discovery and device combinations. On the latest-only contrast, two standalone paths accounted for all 48 material action changes. One modular path accounted for all 23. Raising the threshold to .01 left just four standalone and one modular changes. These findings concern static calibration tasks. Remembering an accurate early measurement can be sensible.

### Forced replay reverses the tongs result

When earlier support was allowed to change the hand's real motion, none of the 120 final standalone tongs comparisons changed a later action above 0.0001 relative to a latest-only record. Exact numerical differences occurred and 40% exceeded 0.000001. Feeding back the same latest readings recorded from a cold execution instead produced material differences in all 120 cases. Even at .01, 91.7% remained. Holding inputs constant is an intervention on the sensor stream. A robot changing its commands would ordinarily change those readings too.

X114 explored this discrepancy after inspecting the original records. For these five programs, replayed records resembled counting the same correction twice. The average absolute distance from a bounded sum of the two cold estimates was 0.0000105 radian, versus 0.04562 from the latest cold estimate. The corresponding natural record was just 0.0000022 radian from the latest estimate. Relative to the true offset, the natural error was 0.000103 [0.00000006, 0.000306] radian. Forced replay error was 0.04562 [0.03661, 0.05421]. All comparisons to physical truth were made offline by the evaluator. These retrospective descriptions do not prove an internal algorithm or a task improvement.

Against the first record alone, one of the five standalone programs accounted for all 16 changes above the threshold. Every final tongs module left exactly the same scalar as either cold episode. This stationary comparison cannot distinguish keeping a prior from writing an identical new value. We have therefore started a separate development stress test with a real actuator change between supports. We will compare live memory with the first record held fixed, reset, an independent donor, calibration on the new setting alone and the forced replay diagnostic. The programs were developed for a constant device. A negative result under a remount would qualify their deployment scope.

**Checks and costs.** All 960 history comparisons were valid. We reconstructed action changes directly from archived arrays and verified 80 sampled trajectory bundles. Replaying the cold latest stream reproduced every checked action and updated record. A separate check reproduced the exact record comparisons and scalar error means. These studies used 1,320,000 physical commands, 1,296,000 replay commands, 1,710.4 CPU seconds and 2,006 reserved core seconds. The earlier software fixtures are separate. No GPU or paid API. Discovery inference prices are unavailable.

[Per-path control effects](../tables/x24_history_input_cells.csv) · [Intervals and thresholds](../tables/x24_history_input_effects.csv) · [Record matches by discovery](../tables/x24_record_identity_paths.csv) · [Record uncertainty](../tables/x24_record_identity_effects.csv) · [Calibration errors](../tables/x24_record_identity_scalars.csv)

## Was an hour of search actually used?

The late part of the search can contain new controllers, new tests of an existing program, or neither. We audited timestamps and content changes before opening the performance panels. X118 is descriptive. We expected later effort to include revision and testing on both tasks. A deadline alone is insufficient evidence of either.

![Last distinct submissions and final tests on every discovery path](../figures/x24_occupancy.png)

**Coverage.** Twenty independent one-hour adaptive attempts, five in each task and role, generated 2,916 simulator requests. Two implementations reconstructed the 80 quarter-hour records. Every attempt first submitted its eventual final source after minute 30. The earliest such appearance was at 36.3 minutes and the latest at 58.0 minutes. Actual sessions lasted 50.6 to 59.8 minutes. The fact that the final file was submitted late does not establish improvement.

| Observed work | Spin | Tongs |
|---|---:|---:|
| Complete paths | 10 | 10 |
| Median minute when the final source first appeared | 54.4 | 43.9 |
| Mean session time inside a simulator request | 16.8% | 80.1% |
| Successful physical requests returned after minute 30 | 551 | 261 |
| Commands in those requests | 96,792,239 | 4,779,711 |
| First appearances of distinct submitted files after minute 30 | 97 | 30 |
| First appearances after masking numerical constants | 93 | 22 |
| Paths with a new controller file in the last 15 minutes | 10 | 5 |
| Paths with a new experiment script in the last 15 minutes | 10 | 10 |

Mean request occupancy had descriptive 95% intervals of 14.8–19.0% for Spin and 76.0–83.4% for tongs. We averaged the two roles within each of the five replication indices and enumerated all 3,125 whole-index bootstrap samples per task. There are only five such indices. The intervals describe timing in this campaign. The tasks differ in more than simulator speed.

**How to read the records.** Returns are assigned to the quarter in which the response arrived. Service time is split across quarter boundaries. A physical request had to complete successfully and report at least one simulated command. All attempts completed such a request and ran an experiment with previously unseen numeric-masked syntax during the final quarter. Only 14 of 20 submitted new controller syntax then. A syntax change can be cosmetic, while a single unchanged experiment can test many numerical alternatives. A controller present in a snapshot may never be called. New syntax counts therefore measure observable editing, with no claim about the number of distinct algorithms.

**Why this matters.** On tongs much more of the wall clock overlapped a simulator request. A solver may also reason or edit concurrently. Subtraction cannot recover inference time. The timing evidence supports a comparison that independently varies the time and interaction allowances. Does more time change the controller's cold performance, the incremental value of its record, or both? Held-out comparisons remain separate.

The audit itself took 14.7 CPU seconds and 27 reserved core seconds without simulations or model calls. Original discovery costs appear in the [effort table](../tables/x24_discovery.csv). Per-session model cost is unknown.

[All late contributions](../tables/x24_search_late.csv) · [Quarterly accounting](../tables/x24_search_quarters.csv) · [Time-budget literature](literature_review.md)

## What did the Spin numerical control actually get to try?

The numerical branch continued each first-minute program using an allowance matched to the later development commands of its source trajectory. A recently acquired incumbent still had to be retested on fresh development conditions. The question was how much of the allowance reached new, valid proposals.

![How the matched command allowance was used in Spin](../figures/x24_num_a_exposure.png)

An independent reconstruction of 15,447 rounds covered 20 branches, five per scope at both advertised budgets. Out of 256,696,886 offered commands, 183,469,500 evaluated valid new proposals and 46,314,000 reevaluated valid incumbents. Invalid trials consumed 19,154 commands before termination and incurred a further 1,612,846 commands of unused but charged allowance. Another 25,281,386 remained unspent. These quantities sum to the offer. The 229,802,654 physically executed commands include the invalid prefixes. No model generated additional changes during the numerical continuation.

**Search quality.** Of 61,710 attempted proposals, 542 were invalid, 13,126 tied the incumbent and 17,674 strictly improved the development criterion. Only 9,132 proposals were selected because several could improve on the same incumbent. Two incumbents failed on a subsequent device, ending those searches. Four of the five hour-budget module continuations spent almost the entire allowance. The fifth failed in round five. A five-minute module failed in round 22. These stopped paths remain in the original reliability comparison.

At five minutes the mean fraction spent on valid new proposals was 11.7 percentage points higher for standalone than modular paths [−5.1, 40.3]. At one hour the difference was 15.4 [−1.7, 47.9]. These are descriptive paired 95% intervals enumerating the 3,125 whole-index resamples of five matched indices. The chart pools commands and the [ratios table](../tables/x24_num_a_shares.csv) also shows equal-path summaries. The chart uses all attempted proposals for tie and improvement fractions. The table conditions on being scored. Neither comparison isolates an inherent property of a motor interface.

**Cost.** Dedicated numerical search and verification for the ten long Spin branches used 17,182.2 CPU seconds and 19,494 reserved core seconds. Across both tasks the five short numerical allocations and checks used 4,406.1 CPU seconds and 7,912 reserved core seconds. We do not assign their shared overhead to Spin. The new accounting used 9.6 CPU seconds and 42 reserved core seconds. There was no paid API or GPU. The costs of discovering each first-minute file and of subsequent coding-agent work belong to separate entries. Token prices remain unknown.

**Question for review.** A program that passed on one development start could issue an invalid action on another. How much of any agent advantage arises from surviving this rule? We will examine the two failures on development conditions and report the previously locked alternative conventions on the full comparison. No version will be retroactively repaired for that comparison.

[Incremental exposure](../tables/x24_num_a_window.csv) · [Cumulative accounting](../tables/x24_num_a_cumulative.csv) · [Ratios and ranges](../tables/x24_num_a_shares.csv)

## Does a new file change how the robot acts?

Before opening the scaling panels we fixed X119L, commitment a71bf1b47a234328. This is a supplementary description of the same two masked samples. It has no effect on selection, scoring, inclusion or primary comparisons. Our question is whether late source changes alter closed-loop actions, and whether changes to the actions affect the endpoint.

Use all ten one-hour adaptive paths per task. Compare each adjacent pair of submitted versions and each final program with its first-minute and 15-minute versions. Compare nominal starts, fresh shifted starts after reset and fresh shifted starts after a matched support. Within each version also compare retained control with reset and with exchanged memory. Require exactly matched physical starts and current settings for each comparison. Every program executes on its own trajectory with its own support. A different first action is evidence before any within-job feedback arrives. Later differences may include feedback amplification.

For every comparison count exact changes in requested actions, an initial component change above 0.0001, differences in score and in time to first event, gains, losses and tied scores. The threshold is a within-task check because tongs action units differ. Exact byte changes can be tiny. Score ties can hide different completion times. Separate failures in the preceding support and retain missing comparisons as unavailable. Report all five paths per task and role with pointwise intervals over whole paths. Focus on the final half hour. Two independent computations will check the counts. Earlier instrumentation fixtures passed 84 comparisons covering 1,568 paired visits. No additional simulations or model calls are needed.

## A small action violation can stop a long search

Why did two Spin numerical continuations end with an invalid incumbent? The hypothesis in X120 was that a change to one numerical coefficient produced legal actions on the selection layouts but could exceed the public actuator limit on another start. We replayed each successful comparison, the subsequent failure and a fresh layout pair for each of that path’s 39 development settings. Each pair comprised a 500-command support and a 1,000-command readout. Neither branch was used to select a controller for an independent test.

| Development comparison | Five-minute branch AM03 | Hour-budget branch AM81 |
|---|---:|---:|
| Earlier versus selected development objective | 2.628 → 2.694 | 2.643 → 2.653 |
| First rejected command on the next failing support | 1 | 5 |
| Prior version, settings with any violation | 0/39 | 0/39 |
| Selected version, settings with any violation | 12/39 | 17/39 |
| Peak excess over the unit limit | 0.000040 | 0.001221 |
| Mean retained score with zero credit for a violation | .634 | .520 |
| Mean retained score with an added output projection | .916 | .931 |
| Original one-minute program | .944 | .932 |

The development objective is a sum across two conditions, each weighting the support fraction by one half and the readout fraction by one. It can reach three. All first violations were negative commands on the first actuator in the first 50 steps. The same coefficient change alone reproduced all 17 failures on the hour-budget branch. Its accompanying change alone produced none. In the five-minute branch only that coefficient changed in the last accepted update. Reverting it in isolation reduced failures by 30.8 points [17.9, 46.2] and 43.6 points [28.2, 59.0], respectively. These are pointwise 95% intervals from 50,000 paired resamples of 39 development settings per branch.

Limiting only illegal commands externally allowed the trajectory to continue. Compared with the version without the suspect change, projected retained performance changed by +.0017 [−.0121, .0162] and +.0179 [−.0038, .0458]. Neither point estimate surpassed the original one-minute file. This is a small, selected diagnostic of two interrupted searches. The projection is a researcher intervention. Both original failures stand in the main results.

The first verification expected a completed first pair’s action hashes to be retained when the next pair failed. The archive had only a command count for that interrupted evaluation. Direct execution without projection then reproduced every request up to and including the rejected command, and the original stop after 1,500 or four completed commands. The study used 516,000 commands and 1,504 further successful replay steps, 42.0 measured CPU seconds and 73 reserved core seconds including the failed check. No paid API or GPU.

[All variants](../tables/x24_spin_bounds_arms.csv) · [Paired effects](../tables/x24_spin_bounds_effects.csv)

## A stronger counterfactual for the failed branches

X121P, design commitment 805895592004ecd9, was recorded before the scaling scores were inspected. Enroll every terminal numerical branch stopped by an invalid incumbent in the original 40-path roster. Compare spending no additional search effort beyond protecting the last incumbent with continuing the same numerical search under the public action constraints. Charge the failed rounds and preserve the remaining interaction ceilings. Include the original agent, the first file and the last saved valid numerical alternative. Test on a new paired sample after the full roster and software checks, with 128 Spin and 64 tongs devices or more. Compare post-support success against falling back to the first file, using whole-device-pair uncertainty for each affected path. The central question is whether unused search capacity can buy anything beyond the earlier valid controller. Any benefit is conditional on these particular interrupted paths.

## A validation reserve for numerical search

X126P, commitment 3a184ba09c81d782, followed the Spin regression study while the tongs discovery scores remained masked. Enroll all 20 one-hour path origins. Reconstruct the original numerical search until reserving enough of its remaining command ceiling for five options on all 39 development settings. Compare available early files, the original minute-one file and the last affordable valid incumbent using fresh paired support and readout starts. Rank by mean post-support work, then support work, then earlier submission. Disqualify any file returning an invalid action and charge its failed reservation. Keep every path, including absent or unchanged submissions. A later independent evaluation compares this supervised alternative with the unrestricted agent, original numerical endpoint, last valid fallback and first controller. This study keeps the original performance panels closed. Is a more careful numerical selection rule enough, or is the early structure itself limiting?

## Tongs discovery closed the motor gap

![Independent tongs success by search deadline](../figures/x24_scale_d_curves.png)

**Question.** Did five-minute standalone agents lack an effective learning rule or an effective motor? We evaluated all 30 tongs discovery attempts, five per combination of motor provision and advertised deadline of one, five or sixty minutes. The ten one-hour searches offered the agent repeated opportunities to diagnose trajectories, rewrite its algorithm and tune it. Checkpoints from a common session share a development history. A supervisor's numerical continuation preserves the first minute's structure and caps later simulation commands at the matched agent's allowance. Objectives, realized consumption and reasoning remain unmatched.

**Independent test.** Five replication indices each have 64 new devices, shared across scopes, durations and continuations within the index. Each device has one hidden common finger offset uniform within ±.15 radians, two independent nominal starts, one 350-action support and two new shifted starts per record condition. The official event requires three qualifying closures and a sustained lift within 1,000 commands. No test outcome reaches a solver. Four of 130 opportunities were unavailable at later numerical checkpoints of one stopped branch and contribute zero. Checks covered 8,064 available device-version assignments, 71,414 executed episodes and 42,470,262 simulator commands. No invalid action appeared in this evaluation. Charging invalid support against dependent readouts left all four primary effects unchanged.

| Mean success after support | 1 min | 5 min | 15 min | 30 min | 60 min |
|---|---:|---:|---:|---:|---:|
| Standalone, hour trajectory | .000 | .472 | .977 | .997 | .997 |
| Standalone meeting .50 | 0/5 | 3/5 | 5/5 | 5/5 | 5/5 |
| With motor, hour trajectory | .819 | .930 | .992 | .997 | .998 |
| With motor meeting .50 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| Standalone, advertised short deadline | .000 | .277 | | | |
| With motor, advertised short deadline | .881 | .939 | | | |

After five minutes standalone results varied widely. Three of five paths reached the competency threshold, compared with one of five explicitly short searches. The checkpoint advantage was .1953 [−.1656, .5094]. The last 45 minutes added .0203 [.0031, .0375] standalone and .0063 [.0000, .0156] with the motor. Terminal standalone success ranged from .9844 to 1.0000 with median 1 and sample standard deviation .0070. With the motor the range was .9922 to 1.0000, median 1 and standard deviation .0035.

| One-hour gain after support | Mean | Whole path interval | Conditional device interval |
|---|---:|---:|---:|
| Standalone over own first minute | +.9969 | [.9875, 1.0000] | [.9906, 1.0000] |
| Standalone over numerical continuation | +.9922 | [.9688, 1.0000] | [.9797, 1.0000] |
| Module over own first minute | +.1797 | [.1469, .2281] | [.1344, .2266] |
| Module over numerical continuation | +.3734 | [.1531, .8406] | [.3328, .4172] |

Each primary row improved in all five paths, exceeded .10 and had a positive lower limit in 50,000 simultaneous bootstrap draws. Resample complete indices or intact exchange pairs within index. Bonferroni coverage was 99.375% for eight comparisons across tasks. The exact whole-index sign-flip probability was .0625 in each row, the smallest two-sided value possible with five indices. The intervals describe the limited observed set of searches. Other intervals are pointwise 95%.

**The numerical baseline matters.** Keeping the original structure scored .0047 standalone and .6250 with the motor. One modular continuation stopped before all four deadlines. Carrying the valid first file forward reduces the terminal module gap to .2063 [.1578, .2781]. This leaves an appreciable difference in every path. It does not isolate structural change from objective choice or verification effort. No stopped branch was dropped.

| Terminal version | Nominal | Reset | Retain | Peer | Retain minus reset | Retain minus peer |
|---|---:|---:|---:|---:|---:|---:|
| Standalone | .9953 | .9984 | .9969 | .9984 | −.0016 [−.0047, .0000] | −.0016 [−.0094, .0047] |
| With motor | 1.0000 | .9953 | .9984 | .2453 | +.0031 [.0000, .0094] | +.7531 [.7219, .7766] |

**Action and task effects.** The correct record changed the first action and full command stream on every final matched comparison with reset. It repaired one failure and introduced two in 640 standalone jobs. Modules repaired two and introduced none. Relative to a peer record, modules rescued 482 starts and lost none. The standalone group was essentially insensitive to the donor at the success threshold. In the last half hour every standalone command sequence changed, with two gains and two losses. Among modules 80.78% changed and one additional trial succeeded. At ceiling, timing is more informative than the success indicator. In 61.25% of standalone readouts and 53.75% with a motor, retention changed first event timing while leaving success tied. Scoring a timeout at action 1,001, retention moved the mean first event by +1.04 actions standalone and −2.44 in modules. The last half hour of discovery brought the standalone mean forward by 36.43 actions [0.05, 82.56] despite zero net additional successes. This timing result is descriptive.

**Interpretation.** A short search greatly understated achievable standalone competence. A strong inherited motor was most valuable early. Final success was similar in both groups, yet they responded very differently to exchanged state. The [matched remount study](continual_adaptation.md) isolates the corresponding stale-record risk on other devices. A single support provides no evidence of continual learning. Four curve families tied at mean absolute forecast errors of .0031 and .0016 when predicting the final score out of path. Ceiling effects make a general scaling law indefensible. The opposite directions of the five-minute comparisons across tasks motivate separately randomizing interaction ceilings and search time.

**Resources and review.** Simulation and checks used 130,003.1 CPU seconds and 135,349 allocated core seconds. Terminal code including inherited files ranged from 3,200 to 6,147 bytes. Each stored eight bytes and average action latency ranged from 23.86 to 47.72 microseconds. Discovery costs are in the [effort record](../tables/x24_discovery.csv). No paid API or GPU, inference cost unknown. Would delaying or interrupting a job reveal a practical benefit obscured by the long terminal deadline? We will keep that question separate from interpreting memory as necessary for success.

[Individual versions](../tables/x24_scale_d_individual.csv) · [Distributions](../tables/x24_scale_d_distribution.csv) · [Paired effects](../tables/x24_scale_d_effects.csv) · [Thresholds](../tables/x24_scale_d_crossing.csv) · [Support audit](../tables/x24_support_d_effects.csv) · [Fallback](../tables/x24_fallback_d_means.csv) · [Forecasts](../tables/x24_forecast_d_errors.csv) · [Changed actions](../tables/x24_action_d_rates.csv)

## Can validation protect a numerical search against regression?

The first comparison could penalize a numerical optimizer for keeping an invalid or degraded candidate. We now examine two supervisor-designed alternatives without changing any previous outcome or consulting a new agent.

**Validation under a command ceiling (X126).** Start with each minute-one version from the twenty adaptive hour-budget paths. Reserve capacity for five files on 39 development devices, each with one support and one independently drawn readout. Take the longest affordable prefix of the original search. Compare the starting file, eligible five-, fifteen- and thirty-minute numerical archives and the last valid prefix incumbent. Do not duplicate exact copies. Select by post-support work, then support work, then the earlier file. All failed cost remains charged. Search reuse is a counterfactual accounting exercise. Only validation adds new search simulations.

| Task | Development files evaluated | Paired cases | New commands | Chose starting file | Total debit / offer |
|---|---:|---:|---:|---:|---:|
| Spin | 46 | 1,794 | 2,691,000 | 4/10 | 215,073,000 / 238,934,148 |
| Tongs | 35 | 1,365 | 1,466,231 | 8/10 | 8,115,022 / 10,808,351 |

Every delivered file passed these new development trials. A path with no tunable parameter carries the original forward without spending the reserve. Among the two development fixtures per task, the stopped Spin module regained a score of .9255 by reverting to minute one. The checked standalone Spin choice scored .1701 versus .1650 without the reserve. A tongs module rose from .625 to .750 and the standalone remained at zero. The corresponding agent versions achieved .978, .981, 1 and 1 on these fixtures. The four-device panels contain only two exchange pairs. Resampling them cannot quantify the variability of discovering new programs.

**Guarded rescue (X122).** An independent four-device executable check on one interrupted Spin path obtained .8774 after continuing with a command guard, below its saved fallback at .9165. An early feasibility version for one tongs path tied the original fallback at .875. The tongs continuation remains separate from that preliminary version. The guarded programs change execution, while validation changes only election among original files.

**Prospective independent assessment.** X126L, commitment **d0c9db683b56cc1a**, freezes 50 assessment slots on each task before sampling. All ten paths per task remain. Compare validation with unrestricted numerical continuation, a last valid fallback, minute one and the final coding agent. Use a common bank of 128 new Spin devices or 64 new tongs devices, each with two nominal and two shifted evaluation starts, one distinct support and a peer device. Reports will include within-path changes, harm and pointwise 95% intervals over 50,000 intact pair resamples, with a second analysis resampling all five discovery indices per role. Missing versions score zero. This is a descriptive follow-up to earlier findings. It cannot replace the original primary comparison. Does a selected fallback explain the gap for modules while motor discovery still limits the standalone search?

**Costs.** Validation, both validation pilots and checks added 6,265.0 CPU seconds and 7,427 reserved core seconds. Both guarded assessment fixtures used a further 439.2 CPU seconds and 754 reserved core seconds. Reused numerical search effort is counted once. No paid API or GPU, inference cost unavailable.

[Spin validation](../tables/x24_validation_a_pilot_outcomes.csv) · [Tongs validation](../tables/x24_validation_d_pilot_outcomes.csv) · [Spin guard](../tables/x24_rescue_a_pilot_outcomes.csv) · [Tongs guard](../tables/x24_rescue_d_pilot_outcomes.csv)

## How tongs searches improved

From minute one to sixty, post-support standalone success increased by 99.69 percentage points. Nominal success accounted for +99.53, the change in reset minus nominal for +.31, and the change in retention minus reset for −.16 [−.47, .00]. With a motor, +17.97 points separated into +7.19 nominal, +10.94 in shifted performance relative to nominal, and −.16 [−2.03, +1.41] in the retention increment. The corresponding changes in shifted performance with no record were +99.84 and +18.13. This identity separates score differences, without identifying a causal effect of a particular program edit.

The same five development paths per role and 320 devices from the original hourly comparison enter these estimates. Pointwise intervals enumerate all 3,125 resamples of five whole paths. No new test or selection. The arithmetic audit consumed 2.4 CPU seconds and 6 reserved core seconds. This result strengthens the case for measuring search progress with memory disabled. Should deployment time saved by a new motor count as the main benefit once success saturates?

[Decomposition](../tables/x24_components_d_parts.csv) · [Every pairing](../tables/x24_components_d_versions.csv)

## Halfway decision on independent resource offers

Proceed conditionally with X106L **e9be50b3c538becc**, three balanced rounds with nine development blocks per task. Compare 300 versus 900 seconds and two independent command limits per task. All 72 assignments get fresh standalone contexts. The independent variable is the offered resource, including the deadline announcement. Actual command counts and model reasoning are distinct. Earlier design and inference rules remain unchanged. No block may be dropped after inspection. We will defer the entire study if the full design and verification cannot fit before the stop or first activation would be at or after 21:40 UTC. Analyze shared timing rounds in addition to the nine blocks. All comparisons stay masked until the final receipts pass. The two roles in the preceding recurring-start study that can use memory are separate assignments from this time comparison.

## When late discovery buys speed

![Cumulative tongs completions at each earlier deadline](../figures/x24_service_deadlines.png)

**Does the second half hour matter at a shorter deadline?** The original terminal comparison suggested substantial changes in timing. This exploratory analysis uses all five one-hour tongs searches per role at 15, 30 and 60 minutes, with the original 320 devices, two new starts per device and every memory control. We compared each algorithm with its own earlier versions. The evaluator charges elapsed commands through the first qualifying completion or 1,000 on a timeout. An independent event reconstruction matched 11,520 readouts and all 18,000 aggregate deadline counts. We checked paired gains and reversals separately for all 12,000 potential comparisons. The displayed extrema were chosen retrospectively and have no confirmatory significance.

| Change from 30 to 60 minutes | Standalone | Module |
|---|---:|---:|
| Successes with retained state at 1,000 | 638 to 638 | 638 to 639 |
| Faster / slower, counting failures last | 352 / 81 | 251 / 188 |
| Commands saved per attempt | 36.43 [0.05, 82.57] | 0.33 [−0.82, 1.69] |
| Saved with the record reset | 37.50 [1.18, 84.72] | −0.87 [−7.99, 5.27] |
| Per-search range, retained | −0.09 to 115.39 | −1.54 to 2.74 |

**A shorter deadline can reverse the ranking.** In the pooled standalone cohort every deadline favored the later file or tied. Only two individual searches showed that pattern. By action 276 there were 135 gains and one loss. One search supplied 128 of these gains. Modules gained 80 and lost 13 at command 229. By command 255 they gained two and lost 96. All 96 losses came from the same search. Across those delayed jobs the interval from first to third pinch expanded by 832 commands in total, accounting for most of the net 1,000-command delay. The final 1,000-action criterion hides this reversal.

**What shortened execution?** The standalone programs saved 28.16 actions before the first pinch, 3.01 from first to third, 5.27 from third to first attainment of both the pinch and height milestones and zero in the remaining phase. These phase differences are means including failed jobs. Of 36.43 actions saved, 35.90 came from the 636 jobs in which both versions succeeded, measured against the full 640 denominator. For modules, the later version was slightly slower on the 638 joint successes. The two jobs involving a failure account for the apparent mean saving. The last phase includes any interruption before the mandatory hold completes. The timing pattern cannot identify which program edit produced the effect.

**Uncertainty and next test.** Pointwise 95% intervals enumerate all 3,125 resamples of the five complete paths. Removing any one standalone search leaves a pooled saving of 16.70 to 45.57 actions. Two paths account for almost all of it. A fresh study could compare a predefined deadline and mean cost with memory cleared. Does the application need fast completion, or only reliable completion by a long deadline? The answer changes the value of the search. [Cost analysis](economic_analysis.md). Analysis and checks took 7.9 CPU seconds and 20 allocated core seconds, with no further simulator calls, GPU time or paid services.

[Timing](../tables/x24_service_comparisons.csv) · [All deadlines](../tables/x24_service_curves.csv) · [Gains and losses](../tables/x24_service_switches.csv) · [Search paths](../tables/x24_service_paths.csv) · [Dominance](../tables/x24_service_directions.csv) · [Milestones](../tables/x24_phase_absolute.csv) · [Paired phases](../tables/x24_phase_deltas.csv) · [Extreme deadlines](../tables/x24_phase_switches.csv)

## A validation reserve helped one modular path most

We tested all ten Spin paths with a common block of 128 new devices. The numerical search starts at the agent's first minute. One alternative sets aside commands to independently score earlier files on development settings and keeps the chosen incumbent. A second simply uses the last available file. Neither sees these new starts. The audit covered 50 assignments including 14 exact repeat copies and 280 paired estimates. All comparisons remain descriptive.

| Post-support Spin work | Minute 1 | Last numerical | Last available | Validation | Hour agent |
|---|---:|---:|---:|---:|---:|
| Standalone | .1113 | .1726 | .1726 | .1713 | .9800 |
| Module | .9277 | .5495 | .7349 | .9301 | .9725 |

The standalone validation result differed from the last available file by −.0013 [−.0295, .0283]. Three of five searches became worse. The module difference was +.1951 [.0032, .5623]. One search supplied .9263 of the summed .9756 gain across five paths. Omitting it reduces the mean difference to .0123. Validation restored the performance of a competent starting motor after an extreme regression. Its improvement over that original motor was only .0023 [.0000, .0078].

All five hour-agent files in each role beat validation. Their advantages were .8087 [.7523, .8787] standalone and .0424 [.0342, .0510] modular. The validated standalone versions had the same mean performance with matched and peer records, while validated modules fell from .9301 to .1025 on exchange. The differences in offline motor quality should be separated from the benefit of storing information.

Intervals use 50,000 paired resamples of discovery indices and device pairs, preserving starts. This was an independent panel for a follow-up prompted by a previous failure. Selection cannot add a motor strategy absent from the candidate pool. It also changes who receives simulation time. Evaluation and verification used 1,171.0 CPU seconds and 1,480 allocated core seconds. No new discovery agent, GPU or paid service. The matched tongs assessment is underway. How much of the advantage over local tuning comes from avoiding a regression rather than finding a new motor?

[Every file](../tables/x24_validation_a_outcomes.csv) · [Contrasts and harm](../tables/x24_validation_a_effects.csv) · [Whole groups](../tables/x24_validation_a_groups.csv)

## Selecting numerical alternatives on tongs

We asked whether the coding-agent advantage over numerical tuning arose because the numerical search sometimes lost its best motor. Each of ten one-hour paths supplied a first-minute file. At a common numerical simulation ceiling we compared unrestricted numerical continuation, its last available fallback and a development validation reserve. The reserve uses fewer search rounds to score alternatives on 39 development devices. New evaluation cases were drawn only after roster and rule commitment. The validation condition combines reduced search with deliberate election. It does not isolate either change.

All methods shared 64 unseen devices with uniform common finger command offset within ±.15 rad. Each device supplied two fresh nominal and two shifted starts after a separate 350-action support. Score official completion within 1,000 actions. Count every assignment, including a missing numerical file as zero. Exchange records within 32 device pairs. Descriptive 95% intervals use 50,000 draws of whole searches and pairs with all starts together. The experimental units are five searches in each role. The 640 jobs per cell repeat both devices and programs.

| Tongs success after support | First minute | Last numerical | Last available | Validation reserve | Hour agent |
|---|---:|---:|---:|---:|---:|
| Standalone | 0/640 | 0/640 | 0/640 | 0/640 | 636/640 |
| Module | 528/640 | 409/640 | 516/640 | 541/640 | 639/640 |

![Differences between numerical alternatives and hour-long search across both tasks](../figures/x24_validation.png)

**Validation could not recover a motor absent from the pool.** All five standalone validation paths failed every nominal and retained job. The full search gained 99.38 points [98.13, 100] over validation and achieved the identical 636/640 after clearing its record. A program can still use state, but the aggregate advantage here is motor competence. This experiment compares particular search procedures. It cannot exclude other numerical representations or optimizers.

**Missing programs change the answer.** For modules, validation beat the final numerical choice by 20.63 points [.94, 53.28]. One missing final file accounted for 107 of the net 132 extra completions. Against last available, the difference fell to 3.91 points [−.31, 9.84]. Three paths improved, two tied. Across jobs, 38 improved and 13 regressed. Conditional on these files alone the 95% interval [1.88, 5.78] excludes zero. The wider crossed interval shows why the number of independent searches matters. Validation beat minute one by 2.03 points [0, 5.78]. All five full searches beat their own validated alternative, averaging +15.31 points [8.59, 22.97].

The validated modules scored 84.53% with correct, 84.22% with reset and 27.19% with exchanged records. A strong reaction to exchange again coexisted with little advantage over reset. The independent audit checked 50 slots, 20 repeated file comparisons, 280 paired estimates and 1,568 uncached readouts. Main and verification used 10,057,028 commands and 33,647.08 CPU seconds on 34,917 reserved core seconds. No new model calls were required to score the frozen files. The inherited motor and original search remain chargeable.

[All 50 assignments](../tables/x24_validation_d_outcomes.csv) · [Individual contrasts](../tables/x24_validation_d_effects.csv) · [Role estimates](../tables/x24_validation_d_groups.csv)

**Review question.** Would a simulator-only baseline with its structure frozen at a later point close more of the gap? The guarded numerical experiment separately considers the cost of recovering from invalid actions.

## Which part of the tongs task was missing?

Did the unsuccessful numerical searches ever operate the tool? X140 decomposes the already scored X126 tongs cohort. This question arose after seeing aggregate completion. We froze the stage definitions before counting them. No candidate changed and no new test episodes were drawn.

![First closure, repeated closure, height and full completion by program choice](../figures/x24_numeric_stages.png)

**A zero can conceal useful movement.** Standalone searches restricted to the first-minute structure made one or two pinches on 71/640 retained starts with the last available parameters. They reached the height threshold on 252, including 214 with no pinch. No start reached a third pinch. The validation choice preserved zero finishes but reduced the height rate by 39.22 percentage points [−67.34, −11.25] and removed all 71 partial closures. Brief elevation alone cannot establish a stable grasp. In one paired motion record the last available program registered one pinch and a peak rise of 47 mm. Its hour counterpart registered three and rose 164 mm. The validation choice had no closure and almost no vertical movement. These are illustrations from one common start.

**With the inherited motor, repetition was the more prominent difference.** Among 99 failed validated starts, 78 reached height and registered one or two pinches. Three more reached both criteria but missed the official sustained finish. Relative to validation, the hour agent gained 1.25 points [0, 3.13] in first pinch, 1.56 [.16, 3.44] in height, 13.75 [7.03, 21.41] in third pinch and 15.31 [8.59, 22.81] in completion. It recovered 98 starts with no reverse losses. Whether better timing, object retention or another change enabled repeated closure remains open.

All rates count five searches per role, 32 device pairs and two retained starts per device. The terminal numerical column in the linked tables includes 128 unavailable modular starts. Last available and validation have no missing files. Intervals here are exploratory pointwise 95% crossed bootstraps over searches and pairs, with 50,000 fresh resamples. They may differ slightly from the initial success analysis. A second calculation reconstructed the 50 slots, ten grouped rows and 20 contrasts. Hinge crossings agreed on all 49 prespecified available examples. Independent absolute elevation checks need table height, absent from the saved motion samples.

[Failure categories by search](../tables/x24_stage_numeric_files.csv) · [Totals](../tables/x24_stage_numeric_group.csv) · [Paired changes](../tables/x24_stage_numeric_effects.csv)

**Review question.** Should a future development objective credit partial closure when no complete success occurs? Counting lift by itself could instead reward accidental movement. A fair test needs a fresh development choice and fresh devices.

## Does a short discovery objective buy useful work?

We closed all sixty five-minute Spin searches. Each of ten development banks supplied six separate sessions, crossing a 100- or 500-action objective with standalone learning, an inherited motor plus memory, or fixed feedback. Each had two cores and a ceiling of two million commands. The inherited motor has additional historical cost. Changing job length can change the number of starts seen during search.

Sixteen separate development devices yielded these rankings. Entries are percentages of all available actions earning reward across 50 consecutive jobs per law. A short assignment raised average work on short jobs in each role. On longer jobs the two groups without an inherited motor lost work. The standalone short-job change was +18.27 points in the first five blocks and −3.57 in the last five, a warning against drawing conclusions from the first batch.

| Family | Job length | Assigned 100 | Assigned 500 | Difference in points, exploratory 95% CI | Blocks worse |
|---|---|---|---|---|---|
| Standalone | 100 | 41.87 | 34.52 | +7.35 [−4.57, 19.27] | 4/10 |
| Standalone | 500 | 59.23 | 76.49 | −17.26 [−29.73, −4.79] | 8/10 |
| Module | 100 | 49.04 | 41.48 | +7.57 [−0.67, 15.80] | 3/10 |
| Module | 500 | 84.57 | 84.72 | −0.15 [−2.90, 2.60] | 5/10 |
| Fixed | 100 | 33.19 | 31.63 | +1.55 [−7.91, 11.01] | 4/10 |
| Fixed | 500 | 55.09 | 77.36 | −22.27 [−39.16, −5.38] | 8/10 |

Pointwise paired t intervals use ten complete discovery blocks and condition on the development devices. These raw work comparisons mix motor ability and memory. The fresh deployment comparison isolates retention within each program. Inspect the [development rankings](../tables/x24_horizon_rank.csv) for both batches and pooled choices. Every search supplied an eligible final version. We selected by mean work, then fewer jobs below 20% reward, smaller complete executable, and earlier block. Each assignment and job length has its own choice. All-attempt estimates remain primary.

The independent reconstruction agreed on all ranks and the maximum pair standard deviation of 0.03203 over the twelve planned contrasts. The projected physical-only half-width at 64 pairs is 0.01147, below 0.02. That fixes **128 new devices**. More devices cannot replace additional independent searches. The frozen decision has digest **d1cd4116f8faa806**, the rankings **aebef961861efd6f**, and the separate return study **9e7bdf8c77a1e4d0**. No hidden outcomes entered these choices.

### Paired deployment and pulse tests

The full roster compares standalone adaptation, adding memory to a frozen historical motor, and robust fixed control. Ten independent development banks supplied all six combinations of these roles with 100- or 500-action discovery objectives. The test uses separate devices, pairing all arms, starts and noise. Every controller is scored at both lengths over 50 consecutive jobs and on fresh non-updating starts after 0, 1, 2, 5, 10, 20 and 50 jobs. The two equally weighted laws include drift and combined changes. All work spent measuring or exploring counts. Every attempt stays in the assigned denominator.

At 100 actions per job compare both short-trained adaptive roles with reset, frozen after the first job, same-time peer, matched robust fixed and erasure before every fifth job. Also compare the retention advantage over reset between the two discovery objectives. These twelve primary comparisons use crossed 50,000-draw intervals at 99.5833% apiece over whole search blocks and complete physical pairs. Require more than one point in the estimate and a positive adjusted lower bound. Report exact whole-block signs with Holm adjustment under symmetry, batch stability, conditional bounds, misses, downsides and timing. A coherent advantage over the first four baselines is required for a deployment claim. Clearing less often than five jobs must also help before claiming longer history is valuable.

A separate test puts one intervening 100-action job on another device between warm use and return. Across 256 independent physical triples and all sixty programs, pair the benefit of a familiar earlier history on return with the advantage of resetting on both short jobs versus carrying the matched record. Test the joint pattern in each of two adaptive roles and two discovery contracts. Require both gains above two points with positive 99.375% lower limits, using 50,000 whole-block and triple draws for eight comparisons. This is a stress scenario. A gain on return can coexist with a net loss over the whole switch. Neither study can authorize transfer.

### What can a public action safeguard rescue?

All three interrupted numerical paths have now used the feasible remainder of their original allowances under a researcher-supplied action safeguard. They consumed 1,737,000, 23,923,500 and 1,192,433 commands in total, including the original attempts. Resuming added 469, 7,951 and 1,206 trial evaluations. The guard intervened on 336, 6,983 and 373 of those trials respectively. Conversion into valid commands alone is insufficient evidence of control competence.

Commitment **80aa57eb0436b386** fixes the test on 128 fresh Spin devices and 64 for tongs. Compare each stopped file with a guard, its continued guarded variant, the one-minute version, the last available fallback and the final agent submission. Include two nominal starts and two shifted starts with one paid support, reset, matched and exchanged records. Report retained work after continued search minus the one-minute score, with pointwise 95% intervals over 50,000 resamples of whole exchange pairs. Repeated files retain their slots. Every comparison conditions on the interrupted path. Inspect the stopped guarded alternative before crediting further search. No original score changes.

[Cost and failure accounting](../COSTS.md)

**For review.** Does a controller that has to be corrected on most development trials belong in a separate deployment category? How should results at the intended horizon and at the other horizon be weighted for an operator facing a mixture of job lengths?

## A legal command can still be a poor command

The guarded search comparison was restricted to numerical branches whose final incumbent had stopped on an invalid command. A supervisor-provided safeguard enforces the published action limits. We distinguish projecting only the stopped file from also spending the remaining numerical search allowance with that safeguard. Both alternatives use exactly the original parameterization. The archived outcomes retain their initial scores.

### Spin

On 128 fresh devices in 64 exchange pairs, both interrupted trajectories produced usable controllers when their stopped files were simply projected. Further search reduced work on both paths. Each value below averages two new 1,000-action readouts after a paid 500-action support. The last column is continued minus first, in points, with 95% pointwise intervals over 50,000 whole-pair draws.

| Path | First minute | Last fallback | Stopped with guard | Continued with guard | Final agent | Change from first |
|---|---|---|---|---|---|---|
| AM03 | .9372 | .9372 | .9120 | .8967 | .9432 | −4.05 [−5.07, −3.12] |
| AM81 | .9330 | .9330 | .9307 | .2376 | .9735 | −69.54 [−74.72, −63.95] |

On each path the first and fallback files were identical. Continued search lowered the device average relative to the first file on 105/128 and 128/128 devices. The second loss also appeared under reset, from .9057 to .2298. Swapping records still reduced the continued score to .1543. The guard altered 30,720 of 1,088,000 commands for the continued AM81 file, affecting 640 of 1,152 assigned jobs. Its first and terminal guarded versions came from one discovery path. The paired intervals generalize across physical settings, not across independent optimizers.

One interpretation is that numerical continuation damaged the stored estimate. A second is that control acts differently even when given the same estimate. A separate exploratory test will exchange the two available records within each device and apply both frozen readers, including mixed-coordinate checks. We retained every unsuccessful original discovery. The new tests can explain those failures without changing their scores.

[All Spin outcomes](../tables/x24_rescue_a_outcomes.csv) · [All paired Spin differences](../tables/x24_rescue_a_effects.csv) · [Cost accounting](../COSTS.md)

### Tongs

On 64 new devices in 32 exchange pairs, with two production starts per setting after a 350-action support, the final agent file completed 128/128 jobs with memory and the same number from reset. The earlier first-minute and fallback versions were identical. They completed 101/128 retained jobs. Projecting the stopped version recovered 103/128, but further numerical tuning cut this to 62/128. The preassigned continued-minus-first contrast was **−30.47 points [−43.75, −17.19]**. Nine starts improved and 48 worsened. Twenty-seven devices had lower mean performance over the two starts.

The continued version still completed 120/128 nominal jobs but just 58/128 shifted jobs from reset. Its guard intervened on 144,769 of 336,712 requests. At least part of the loss concerns control under shift. Clearing the record did not remove the deficit. The agent file's 128/128 retained versus 34/128 exchanged and 128/128 reset again shows that sensitivity to a foreign record can coexist with zero measured benefit from a matched record.

All three continuations lost ground on the retained endpoint. These paths were selected for failed validity, so the result cannot estimate the average effect of more optimization. A useful competing explanation is that the numerical comparison rewards the winner on very few starts. We will re-evaluate completed Spin choices with new calibration starts, execution starts and physical settings separately. Should model and numerical search be compared with a validation reserve at both ends, in addition to a common command budget?

[All tongs outcomes](../tables/x24_rescue_d_outcomes.csv) · [Paired tongs differences](../tables/x24_rescue_d_effects.csv) · [Cost accounting](../COSTS.md)

## How repeated local wins lost a useful calibration

Two numerical searches had stopped at command violations. We continued both with the previously described command projection while keeping all historical files unchanged. These are deliberately selected failure cases, AM03 and AM81. The following three exploratory studies ask where the loss occurred, when it arose, and which part of each small development comparison it depended on. We made no new candidate selection.

### Does the program write a bad record or act badly on a good record?

We ran both the first-minute and final calibration procedures on the same 64 new development devices with a common support start on each. Each reader then received each entire record or a record with one of the two coordinates replaced. Two fresh 1,000-command starts were paired within device. The estimated quantities have the same units across versions. The reader saw only its ordinary inputs. Combining coordinates from different episodes requires two 500-command supports and is a diagnostic only. Pointwise 95% intervals use 20,000 resamples of whole devices.

| Path | Absolute offset error, early to late, rad | Final reader with late record | Final reader with early record | Gain in points | Harmed devices |
|---|---:|---:|---:|---:|---:|
| AM03 | .00030 to .02883 | .8871 | .9236 | +3.65 [2.09, 5.31] | 14/64 |
| AM81 | .00065 to .15102 | .2755 | .9268 | +65.13 [57.46, 72.45] | 4/64 |

For AM81 the second coordinate took one value across all 64 devices after continuation, down from 64 distinct values. With the same record, **both readers issued identical commands on all 512 comparisons**. Restoring the second coordinate alone recovered 43.38 points [34.99, 51.80]. Restoring the first alone changed work by −1.65 [−9.36, 5.84]. The joint intervention exceeded the sum of the single effects by 23.40 points [14.52, 32.27]. These components interact. A record that lost device information allowed 20 of 128 readouts to finish without reaching the spin velocity threshold. The older record eliminated those misses.

The result narrows the failure to acquiring a useful record in this example. The same statement would be too strong for AM03. Its two readers changed at least one command in every comparison with a common record. The difference in work with both earlier coordinates was only +0.55 points for the early reader [−0.20, 1.34]. Command differences alone say little about practical importance.

[Record properties](../tables/x24_rescue_record_writers.csv) · [Early performance and misses](../tables/x24_rescue_record_cells.csv) · [All paired interventions](../tables/x24_rescue_record_effects.csv)

### How did the search get there?

![Reward fraction and calibration error for each accepted update on independent development devices](../figures/x24_numerical_path.png)

We reconstructed all 1,686 rounds and all 855 distinct path positions including both initial programs. We evaluated every accepted revision on the same 32 fresh devices with a separate start for each 500-action support and 1,000-action readout. Paid work gives both tasks their actual share of actions. Every change in this panel is paired by device. Endpoint intervals resample the 32 devices 20,000 times. The steps of one path are dependent.

| Search | Rounds | Revisions | Better / worse on common panel | Initial to final work | Change in points |
|---|---:|---:|---:|---:|---:|
| AM03 | 94 | 60 | 30 / 30 | .8750 to .8213 | −5.37 [−9.99, −1.54] |
| AM81 | 1,592 | 793 | 406 / 387 | .8907 to .2936 | −59.71 [−70.05, −48.72] |

AM81 improved on more steps than it deteriorated. The magnitudes mattered. The positive increments summed to 12.158 and negative ones to −12.755 on this fixed scale. These are cumulative changes across a fluctuating path. Their difference equals the endpoint change on each device. At round 188 a local gain of .109 coincided with a .509 drop on the common panel. The first quarter lost .565 overall. Some later recoveries were also large. The final version lost work on 31 of 32 devices. One accepted change tied in integer reward counts despite a floating-point advantage. We retained the actual decision. The large early fall and subsequent oscillations offer little support for a simple monotone relationship between numerical search effort and generalization.

[Paths by round](../tables/x24_update_trajectory.csv) · [Gain and loss accounting](../tables/x24_update_changes.csv) · [Prespecified quarter contrasts](../tables/x24_update_quarters.csv)

### Which part of a local win carried over?

A device, a calibration start and a production start all changed in the fixed-panel comparison. To isolate their roles, we reconstructed every accepted step in order, keeping its losing incumbent and winning candidate frozen. For both we crossed the original device, a different device in the same development bank and a new draw with original or new calibration and production starts. Each job used only its own measurements. This test was specified before examining the common panel or the record intervention.

| Mean change per accepted step in paid work, points | AM03 | AM81 |
|---|---:|---:|
| Original contest | +3.26 | +6.38 |
| Only support start changed | +1.11 | +3.00 |
| Only production start changed | +2.51 | +3.49 |
| Both starts changed, original device | −0.19 | +1.85 |
| Only device changed, same development pool | +2.32 | −0.16 |
| Only device changed, independent draw | +2.14 | +0.42 |
| All three changed, independent draw | +1.92 | −0.37 |

For AM81, merely switching to another development device removed the average advantage. Changing both starts on the same device left 1.85 points. Replacing only the support start cost 3.33 points on the subsequent readout even with the original production start. The calibration job therefore matters through what it writes, in addition to its direct one-third weight. AM03 gives a different ordering, and on fully new draws its positive mean coexists with 31 losses, 28 gains and one tie.

Each step received one matched replacement set. These are conditional descriptive means across two search histories. There is no independent replication interval for the replacement draws. We kept two invalid episodes and reproduced 6,824 exact original episode matches. A second driver reran 432 episodes at the first, middle and final accepted steps for both paths. Future search should test whether reserving a second device to veto a proposed revision is worth more than generating another proposal at equal cost.

[Crossed comparisons](../tables/x24_match_comparison.csv) · [Replacement effects](../tables/x24_match_factors.csv) · [Record and command changes](../tables/x24_match_mechanism.csv)

[Resource accounting](../COSTS.md)

## Does the best development choice owe its performance to memory?

The independent [short-deadline study](continual_adaptation.md) tested all 60 assignments from ten development banks on 128 new devices. Work is the share of useful actions over 50 paid Spin jobs, with smooth drift and abrupt return sequences weighted equally. All programs were designed within five minutes, with two cores and two million allowed commands. A module receives an additional inherited motor. The 100-action deadline changes which behaviors pay off.

| Discovery job length | Deployment length | Standalone mean | With A4 mean | Fixed mean |
|---:|---:|---:|---:|---:|
| 100 | 100 | .4254 | .4983 | .3359 |
| 500 | 100 | .3490 | .4235 | .3248 |
| 100 | 500 | .5998 | .8550 | .5511 |
| 500 | 500 | .7705 | .8555 | .7802 |

Assignments tailored to 100 actions achieved higher mean work on short deployments. However, the gain **over each program's own reset** changed by just +0.73 points [−5.83, 7.74] from scratch and +0.39 [−4.48, 5.84] with A4. These are two of twelve primary comparisons using jointly resampled discovery blocks and physical pairs, with a 5% family error rate. The short objective may aid quick motor control even when its effect on the value of memory is uncertain. When deployed for 500 steps, standalone short specialists scored .5998 with updating versus .6539 after reset. A stronger short-deadline mean is insufficient to recommend the same program for longer deployments.

### Choosing one program changes the comparison

Before receiving independent outcomes we selected one of the ten programs in each cell for the specified horizon on 16 separate development devices. On short delivery, the two short-contract choices reached .6021 (AS44) and .6015 (AM45). Their own resets reached .5976 and .5897, leaving gains of just .45 and 1.18 points. The fixed choice AR42 reached .4636. The winning standalone file was already effective without a persistent record. A single selected file does not estimate the expected gain from repeating the selection procedure. In particular, each single-file comparison conditions on ten discovery attempts and all ranking work.

[All precommitted choices including each temporal batch](../tables/x24_horizon_selected.csv) · [Roster and runtime](../tables/x24_horizon_programs.csv) · [Primary uncertainty](../tables/x24_horizon_primary.csv) · [Costs](../COSTS.md)

For scientific review, should the paper target the average available discovery, the result of paying for ten and choosing on held-out development starts, or both? Their memory contributions differ even when both show useful overall capability.

### Interruption before the tenth recurring-start block

Twenty-seven of the thirty offered 15-minute sessions have finished. The three sessions in the last block were unavailable before their clocks started. We verified that no actions, requests or policy files were produced and that the original task and simulator assignments remain unchanged. The interruption occurred before deployment scoring. It gives no information about algorithm quality.

Recovery rule 51a0eda9b7307369 preserves those exact three assignments and their full budgets. If the service is unavailable by 21:40 UTC on December 31 we will close the roster and apply the previously specified unavailable-file rule. The service-level analysis assigns zero work to unserved opportunities. Any such cases will remain visibly missing for controller-quality claims. We will report results for the nine fully served blocks separately and show worst-case sensitivity to the missing block. The independent study still requires all time, deployment, eligibility and reproducibility checks. A later discovery would require fresh testing. We will not compress the planned 72-session resource experiment to meet the deadline.
