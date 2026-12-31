# What does an executable controller cost?

## A good record can have a short useful life

![Break-even record mismatch rates against cold starts](../figures/x24_risk.png)

**Question.** How reliable must record identity be to justify reusing one calibration? X117 is a prespecified secondary calculation on the [128-device tongs interruption study](modular_adaptation.md). It uses only published aggregate successes and command counts from the eight frozen programs. This is a sensitivity analysis. Neither incident rate was measured.

Let p be the probability of losing the first twelve updated finger packets and q the probability of receiving an independent device's record. A wrong record and a change on the original device may have different consequences. Let dᵢⱼ denote the observed success advantage of loading over resetting for each outage and record combination. With independent incidents, the four weights are (1−p)(1−q), p(1−q), (1−p)q and pq. The crossing is the q at which the weighted advantage reaches zero.

| Assumed early outage rate | Maximum wrong-record rate before losing success, standalone | With D4 | Equal mixture | Jobs to repay a perfect match in the mixture |
|---|---:|---:|---:|---:|
| Never | 33.33% | 0.13% | 0.26% | 344 |
| 1% | 63.27% | 0.42% | 0.87% | 107 |
| 10% | 92.14% | 2.98% | 6.15% | 15 |
| Always | 98.42% | 28.59% | 46.05% | 2 |

The high standalone crossing at zero outages comes from dividing small effects. The actual matched benefit there was just 0.098 percentage points. Module behavior dominates the mixture's sensitivity to unrelated records. There is substantial variation within both groups.

**Worked scenario.** If outages affect 10% of jobs and 5% of records are unrelated, the estimated mixture benefit is +.44 percentage points. With those same rates, allowing the joint event to vary between its probability limits moves the effect between −.11 and +.50 points. The sign depends on incident dependence. At 1% for both incidents, the independent-case estimate is already negative, −.049 points.

**Cost.** Let s, h be expected successes and command count per job with the supplied record, and s₀, h₀ with reset. Charge 350 commands for healthy support, with no support output credited. Only if s ≥ s₀ and s h₀ − s₀ h > 0 can reuse improve this measure of throughput. The first qualifying integer J satisfies J(s h₀ − s₀ h) > 350 s₀. At the 10% outage and 5% wrong-record example it is 89 jobs. This calculation assumes no retries, one preparation, the measured termination rule and a stationary mix. It omits model costs, evolving risk, recovery, alternative controllers, latency outside simulation and monetary valuations.

**Limits.** The four empirical corners share 64 device pairs. With only cell means, simultaneous distribution-free uncertainty across 12 differences has a radius of 43.92 percentage points. The narrower paired intervals in the original study answer questions about the experimentally measured corners. Scenario thresholds are illustrative and inadequate for deployment guidance. Across 168 mixture settings, 101 passed the point-estimate quality and throughput criteria. This count gives no probability of economic benefit. Independent arithmetic checks cost less than one CPU second. No new simulations, model calls, GPU or paid service. Which incident rates can actually be measured on a robot, and what is a missed job worth?

[Input corners](../tables/x24_risk_cells.csv) · [Thresholds](../tables/x24_risk_threshold.csv) · [All rates and opportunity costs](../tables/x24_risk_grid.csv)

The comparison separates one-time motor discovery, additional module discovery, calibration on a new device, runtime, and failures. The first four simulation studies were CPU-only. These figures describe work inside the experiment workers. Queue time, idle reserved capacity, model reasoning and program construction are separate.

| Development study | Trials | Commands | Worker CPU seconds | Elapsed seconds |
|---|---:|---:|---:|---:|
| X01 Spin uncertainty screen | 672 | 672,000 | 10.5 | 3.3 |
| X02 Tongs failure screen | 168 | 136,144 | 403.6 | 52.3 |
| X04 Tongs replay intervention | 396 | 178,245 | 577.5 | 70.0 |
| X05 Height and position crossing | 640 | 280,795 | 803.3 | 69.3 |

Additional paid API and cloud spend is $0. GPU allocation is zero. Institutional computing has opportunity cost. Model tokens, subscription allocation and inference dollars are unknown. The table excludes historical discovery and new coding-agent sessions. Reusing a controller requires reporting its historical acquisition separately.

For methods meeting a common quality threshold, compare total cost for N deployments as discovery cost plus N times per-deployment cost. The latter includes amortized startup time, ordinary control and expected losses per failure. Relative to repeated rediscovery, a break-even volume exists only when the executable saves enough per deployment to cover any extra fixed cost. Repeated changes may trigger additional calibration or new discovery. No numerical payback claim is justified yet. The next analysis should vary both failure penalties and the number of restarts per device.

## Resource checkpoint after the first evaluations

The ten initial five-minute discoveries consumed 10,210,587 actions in total. The first four discovery allocations also hosted two follow-on replications. Together these allocations consumed 1,591.6 measured CPU seconds and 10,800 reserved core seconds. The accounting system groups concurrent agents. These numbers cannot be assigned entirely to the first ten or divided into per-candidate reasoning prices.

| Additional work | Measured CPU seconds | Reserved core seconds |
|---|---:|---:|
| Native parity on both tasks | 51.6 | 58 |
| Tongs pilot | 602.6 | 1,104 |
| Spin pilot | 59.1 | 108 |
| Noisy calibration screen | 95.4 | 140 |

Cumulative through these closed allocations and all earlier development and infrastructure checks, 4,206.3 CPU seconds and 14,718 reserved core seconds were recorded. Worker timers in individual reports exclude scheduling and auxiliary processes. Use allocation accounting for the overall total. A whole-campaign reasoning counter was visible at 783,667 tokens roughly 25 minutes after launch. Its coverage of input reuse, supervising work and the individual solvers is unclear. It is neither a per-program usage measurement nor an invoice. No additional spending was incurred.

## Restart economics from the independent study

One support takes 500 commands, or ten seconds of simulated time. Let h be the deadline in actions, R the average reward count with retained state, F the fixed controller's reward count, and Q the credited work during support. K repeated starts have useful rate (Q + KR) / (500 + Kh), compared with F / h. When R exceeds F and no support work is credited, the strict crossover requires K greater than 500F / [h(R − F)]. This is a conditional throughput calculation. It omits discovery expense and assumes that long setup is feasible.

For a deadline of 100 actions we observed R = 43.41 and F = 29.35. The mean-rate comparison favors retention starting at 11 restarts. At 1,000 actions the point estimate requires 29 restarts. The latter gain over the robust alternative is uncertain across discoveries. Relative to reset, the corresponding values are eight and 23. Frequent device switches or drift can erase this advantage. [Observed rates and opportunity costs](startup_memory.md) · [All modeled restart schedules](../tables/x24_startup_work.csv)

## The cost of retaining a stale estimate

On the 128-device prospective remount stream, an average episode had 500 actions. Across 50 episodes, clearing state gained 7,260 rewarded actions per simulated device over keeping it, with a familywise interval of about 6,713 to 7,806. The mean number of episodes below .20 work fell from 16.98 to .34. These outcomes already charge reacquisition time. Combining this work loss with a separately monetized failure penalty would double count unless the penalty represents an additional expense. Under equal non-task costs, retaining these programs is dominated by reset on this schedule. The conclusion depends on how frequently hardware changes. [All methods](../tables/x24_timing_work.csv)

## Discovery accounting correction

One five-minute second-stage Spin search flagged a discrepancy. Its archived sweep has 60 combinations, 22 starts and 250 actions per start, or 330,000 commands. The original counter logged 34,939. We replayed the exact request in a separate simulator process on local storage. It produced byte-identical output and counted 1,320 starts and 330,000 commands. An independent exit tally agreed. This revises that session's total from 1,674,414 to 1,969,475. It remains under its two-million limit. The selected program is unchanged. This role has no associated numerical branch. The anomaly concerns development accounting. Held-out scoring counts actions directly within each episode.

The original counters are preserved. We have begun an audit of the other archived sessions, including the numerical branches' parent budgets. Until it closes, treat the original usage and matched-command comparisons as provisional. Earlier releases remain available. Future discovery uses local counters and a separate exit tally when the worker exits normally. A complete explanation of the earlier discrepancy is unresolved.

## Correction to one fixed comparator

The audit has now identified a second undercount. A saved development sweep of fixed Spin discovery AR01 recorded 151,618 commands. Replaying the original request produced byte-identical output with 448,800 commands. Its revised session total is 2,295,267. The last program was submitted at 2,275,267 commands, above the two-million ceiling. The last eligible selection had already been archived at 236.364 seconds with 1,916,887 commands charged. We froze that earlier version under the original rule for the upcoming prospective study. Neither corrected search has a numerical-control branch. The first corrected search, AT03, remained eligible.

Earlier pilot scores for fixed program one and means containing it describe a program with excess development interaction. They do not support an equal-budget comparison. This affects the pilot's fixed-control aggregate, the reference means in the development streams, and secondary comparisons involving the fixed mean in the prospective remount study. The four primary remount contrasts compare six other policies against their own interventions. They do not depend on AR01. The historical startup replication used an entirely separate fixed set. No earlier outcome was rewritten or reassessed on its closed bank.

[Original and revised counts](../tables/x24_counter_corrections.csv). The discovery ledger preserves the initial measurements. We are preparing a new-device sensitivity comparison with both sealed versions. The broader audit still has requests with missing auxiliary input snapshots. A failed accounting replay is an unresolved record, never evidence of a zero-cost search.

## What the Spin audit changed

All 550 previously successful requests from the original 19 Spin contexts were replayed in isolation. Forty-five required original auxiliary data that predated the request. All 45 succeeded after those inputs were made available. In total 549 outputs matched byte for byte, 548 counts matched and the two known discrepancies were confirmed. The other six original requests ended with an error and remain separate. The revised aggregate is 56,543,897 recorded commands, including the original charges for those failed requests. The accounting replays consumed 980 CPU seconds and 2,196 allocated core-seconds in addition to discovery. No GPU or paid API was used. Tongs accounting is tracked separately. [Session audit](../tables/x24_accounting_audit.csv) · [Confirmed adjustments](../tables/x24_counter_corrections.csv)

We compared both archived versions of the affected fixed discovery on 64 fresh devices across three laws. Each work rate includes all 50 episodes of 500 actions. The pointwise 95% intervals resample devices. No prior evaluation bank was reopened. The lower-cost selection was slightly stronger on average in all three settings.

| Setting | Eligible | Over budget | Eligible minus later | Change to mean of two fixed programs |
|---|---:|---:|---:|---:|
| Clean stationary | .834 | .827 | +.0068 [.0030, .0106] | +.0034 |
| Drift | .779 | .766 | +.0135 [.0087, .0185] | +.0067 |
| Remount | .779 | .767 | +.0123 [.0075, .0174] | +.0062 |

On remounts the eligible version was worse on 31.25% of devices. The slight improvement in the aggregate does not remove the original budget mismatch. These are sensitivity estimates on a separate sample. The sensitivity study used 34,302 episodes, 19,902,000 commands, 533 CPU seconds and 600 allocated core-seconds. [Fixed control sensitivity](../tables/x24_fixed_sensitivity.csv)

**Unexpected result.** The second fixed discovery gave identical reward counts on all 3,200 paired episodes under drift and remounts. Its action digests differed on 3,198 of them. This may reflect cancellation of a per-episode offset during early closed-loop operation. A new development intervention should test whether the invariance persists when the offset changes while the robot is already working. An external review should distinguish fixed program state across restarts from inference within a single execution.

## Metering audit closed for successful requests on the original 39 sessions

The original set contained 995 requests. Seven exited unsuccessfully during discovery and remain charged at their recorded values. Of the 988 that succeeded, all were replayed. On tongs all 438 reset and action tallies matched, including the 63 replays that required their earlier noncode inputs. The two Spin corrections already disclosed were the only confirmed count changes across both tasks. The total over those sessions increases from 59,185,222 to 59,777,465 commands. Preserve the original discovery ledger alongside [the reconciliation](../tables/x24_accounting_audit.csv).

Of 988 printed outputs, 931 were identical byte for byte. Forty-eight further outputs had identical lines in a different order and six agreed after excluding elapsed time and allowing reordered lines. Three had matching character counts but different strings consistent with interleaved worker output. We cannot certify trajectory identity from matching counts or printed summaries. This is an accounting check. Tongs replay and input recovery consumed another 9,887.7 CPU seconds and 12,188 allocated core-seconds. The intervention proposed above has now [tested the sensitivity to the timing of a shift](continual_adaptation.md).

## What does the first support buy on the independent Spin devices?

For a device used K times, we estimated delivered work as rewarded readout actions plus either all or none of the rewarded support actions. We divide by every executed action including preparation, and multiply by 1,000. The estimand is a ratio of mean work to mean exposure. Variability is assessed by 10,000 paired resamples of device pairs and searches, preserving the two-stage links. These are secondary scenarios derived from the same evaluation. We did not perform K extra physical restarts.

Consider one 500-action support followed by ten 1,000-action executions. Mean work per 1,000 actions for S was 880.7 with no credit for preparation and 919.0 if all preparation counted. Relative to fixed feedback, these differences were −27.0 [−57.7, 4.3] and +11.3 [−22.1, 44.9]. The corresponding module differences were −6.7 [−30.9, 17.4] and +35.2 [10.9, 59.4]. The two-stage differences were −12.1 [−48.4, 20.3] and +29.5 [−8.7, 63.2]. These intervals are pointwise. No extra support above one changed any of the generated controllers' future readout scores.

Only M versus its own reset passed the descriptive quality screen among the generated methods and their reset or robust fixed alternatives. We required both means to reach .80 and differ by at most .01. This screen cannot demonstrate equivalence. The modular mean increased from .9392 to .9461. Using the point estimates, keeping the first record would surpass its own reset in useful work per action at 68 repeats if preparation earns no credit, or five if the 439.7 rewarded support actions count. In 96.8% of bootstrap samples its asymptotic work rate exceeded reset. The adjusted primary interval for the quality gain still includes zero. The implied crossing is therefore uncertain and can be absent. A modular readout used about 4.28 ms in the program across 1,000 commands versus 4.25 ms at reset. This application-time estimate excludes the simulator, transport and externally applied reference arithmetic.

The table of crossings also lists unmatched-quality comparisons for diagnostic purposes. Empty cells indicate no persistent advantage as the number of repeats increases. A monetary break-even against rediscovery still requires model, labor, and failure prices and a measured quality-matched alternative. We have no such price observation. [Support and output accounting](../tables/x24_work_a_units.csv) · [Rates by reuse count](../tables/x24_work_a_rate.csv) · [Crossover sensitivity](../tables/x24_work_a_crossover.csv)

## Does tongs memory repay preparation time?

The 128-device [D4 module experiment](modular_adaptation.md) had almost matched terminal quality, .9086 from reset and .9070 with memory. For one requested job, reset delivered 3.035 [2.626, 3.469] successes per 1,000 commands across repeated deployments. Ten supports plus one readout yielded .239 [.227, .249] if supports were discarded and 2.650 [2.561, 2.723] if each successful support delivered a unit. These are ratios of expected successes to expected commands with crossed pointwise 95% intervals. Early termination on success allows a rate above one.

Ten supports consumed 3,500 commands, 108.9 ms of measured controller time and .84 unsuccessful support episodes on average. The readout used 300.5 commands versus 299.3 from reset. The modules used eight numerical bytes of persistent state and averaged 29.3–33.2 microseconds per action by program. Every positive support budget gave the same measured readout. None had a higher long-run rate than resetting on the point estimates. Only 38.0% of resampled sets favored the retained asymptote. There is no stable positive crossover at the estimated rates. The much weaker robust fixed family fails our quality screen. No monetary saving can be inferred.

[Per-job accounting](../tables/x24_work_d_units.csv) · [Repeated volume scenarios](../tables/x24_work_d_rate.csv) · [Crossover checks](../tables/x24_work_d_crossover.csv)

## Fifty-job deployment under drift and remounts

S gained 240 rewarded actions in 25,000 over its own reset, averaging .62 fewer failures. M lost 38 actions and avoided .018 failures. Both comparisons are uncertain across discoveries. The cost of a failure can affect a choice even when the total reward is similar. In a purely illustrative loss function with a separate charge per job below .20 reward, the M point estimates trade about 2,100 rewarded actions per additional failure avoided. At this level the charge is over four complete job horizons. A penalty for a safety incident would need external justification. This calculation is not a dollar saving.

In the three changing regimes, the adaptive programs took 1.52–3.21 microseconds per action and .60–2.02 microseconds per update on average by program. Their maximum numerical record size was 16–32 bytes. Warm-up actions count in the 25,000 commanded actions. The independent fresh-start tests are a research expense. Model-assisted rediscovery would incur new model and development costs. Unknown model prices and the absence of repeated rediscovery at matched quality preclude a dollar crossover. [Individual records](../tables/x24_continual_programs.csv)

## Repeated short deadlines

On the [100-action study](startup_memory.md), every hard-deadline program spent 5,000 actions per 50 jobs. Giving extra time to jobs below .20 reward used 5,478 actions for standalone programs and 5,522 for modules, versus 7,000 when every job received extra time. The timing control consumed exactly the same number of extra actions per device and program. Its average reward per action exceeded that of the triggered rule in both roles. A deadline extension changes the resource contract. The trigger cost cannot be absorbed into the ordinary short-job comparison.

At the hard limit, retained state increased both total reward and mean number of missed jobs relative to resetting. A separate sensitivity analysis will account for an additional loss per failure. The observed difference in missed jobs alone is not a safety guarantee.

## How much would a missed job have to cost?

We reanalyzed the [100-action study](startup_memory.md) after observing its primary results. Let net value be total rewarded actions minus an additional charge per job below 20 rewarded actions. The charge is in action equivalents. The simulation does not measure a monetary price. We used the same 128 devices and all five searches per role with 20,000 crossed bootstrap resamples, verifying the original work differences first.

| Full memory minus reset over 50 jobs | Additional rewarded actions | Additional failures | Crossover charge per failure |
|---|---:|---:|---:|
| From scratch | +251.5 [45.6, 491.5] | +1.66 [−.84, 4.00] | 152 |
| Module | +143.2 [41.0, 251.9] | +1.08 [−1.47, 3.37] | 132 |

Intervals are pointwise 95%. The mean number of failed jobs increased on 82.0% and 70.3% of devices respectively after averaging over programs. The intervals on failures include zero, so the point crossovers are unstable. Only 89.7% and 80.9% of resamples respectively had both positive additional work and positive additional failures. At an illustrative charge of 100 per missed job, the net benefits were +86 [−289, 540] and +35 [−230, 376]. At 200 the point estimates turned negative. Neither is a measured deployment saving. Five-job clearing had higher mean work and fewer mean failures than full retention in both roles, with substantial uncertainty. This calculation consumed 2.67 CPU seconds, no new simulation or model inference.

[All failure contrasts](../tables/x24_deadline_failure.csv) · [Forty scenarios](../tables/x24_deadline_equivalent.csv)

## Distinguishing search time from selection time

The most recent three hour-budget searches used 4,547 CPU seconds and 21,570 allocated core-seconds combined. These shared reservations hosted coding-agent interaction and simulation. The first two long numerical tongs continuations with independent review used 16,927 CPU seconds and 17,864 allocated core-seconds. Their search stages took 4,668 and 3,824 elapsed seconds, without any additional agent reasoning. We charge the initial discovery separately. A matched command limit leaves distinct work per step, process overhead and elapsed time. [Search and verification](hl_scaling.md)

At 09:17 UTC, 171 closed or terminated allocations accounted for 258,047 CPU seconds and 365,204 allocated core-seconds, excluding ongoing allocations. No GPU or additional paid API service was used. Solver-level tokens, model cost and the opportunity cost of institutional compute remain unpriced.

## Charge the setting in between

On 24 development triples the mean change versus resetting twice was −13.7 and −16.1 rewarded actions out of 200 for the two adaptive groups. All ten program means were negative despite an apparent familiarity gain on return. A deployment with frequent alternation cannot be costed solely on its performance in the familiar setting. Charging one job in each setting is a scenario with equal durations, not an estimate of switching rates in service. [History experiment](continual_adaptation.md)

## A production calibration and a dedicated probe

On the new guided tongs study, an estimate obtained during production occupied eight numerical bytes. The 350-action episode produced 60 successes in 64 opportunities. A dedicated 350-action calibration achieved none. Stored and current observations led to the same aggregate 122/128 subsequent successes. The dedicated calibration reached 124/128 with the movement change. A comparison of readouts alone would omit a substantial initial difference. The guided and autonomous programs have unmatched design costs. The uncertainty around two extra successes precludes a matched-quality monetary crossover. [Costs and comparisons](modular_adaptation.md)

## Cost of an intervening change

For AS32, the 100 actions under changed dynamics produced 21.91 fewer rewarded actions than reset. Returning earned 12.70 extra actions. Its net loss was 9.21 [4.59, 13.88] rewarded actions out of 200. AM34 lost 19.84 and regained 9.74 for a net loss of 10.10 [5.99, 14.29]. Confidence limits convert the eight-test-adjusted work comparisons to action equivalents. The longer intervention consumes 400 additional commands and cannot count as cost-free recovery. The comparison is conditional on one intervening job followed by a familiar job. It supplies no switching frequency or monetary price. [Independent result](continual_adaptation.md)

## When does measuring a previous grasp pay?

In the four-fold friction screen, the fixed choice averaged .729 successes per start in 436.3 commands. A selector using measurements from a previous 350-action start averaged .804 in 396.0 commands on the following start. Suppose those rates recur on future jobs on the same setting. With K production starts and no credit for setup, expected completions per 1,000 actions are 1,000 × K × .804 / (350 + K × 396.0). The corresponding observed-moment estimate is 1.08 for one production start, 1.72 for five and 1.94 for twenty. The global fixed choice gives 1.67.

This crossover concerns throughput under the equal-weight development grid. Counting a support completion adds .771 expected successes to the numerator before scaling. The support has a 350-action limit, whereas production allows up to 1,000. Ending failed attempts earlier can itself change throughput. A valid production comparison should match cutoff and charge for resetting the tool, sensing, downstream failures, selector execution and rediscovery. None of those external prices is measured here. Even the sign of the success difference changed when the lowest level was omitted from the evaluation summary. Do not interpret five jobs as a monetary break-even point. [Scenarios](../tables/x24_contact_rates.csv) · [Grasp results](modular_adaptation.md)

## Equivalent tongs success and the price of calibration

In the 256-device study, current measurement with conditional movement used 296.49 commands per production start. Reusing an estimate used 294.25. The paired difference was −2.24 [−9.00, +4.54] commands. A 350-action dedicated setup would need about 157 starts to offset the point estimate of the action savings alone. The interval includes no savings, so there is no reliable finite break-even estimate. A productive 350-command support completed 232 of 256 attempts. A dedicated classical hold completed none. Both used one eight-byte estimate, and neither cost should be silently dropped.

Conditional current measurement used 29.02 microseconds per action on average, compared with 29.67 for the stored arm. The paired difference was +.65 [.59, .71] microseconds for stored. Timing is specific to the shared CPU experiment and excludes the simulator and model discovery. Early termination and score both influence command totals. The equivalence finding concerns aggregate success, while matched individual losses and longer failure recovery remain operational concerns. [Primary decisions](modular_adaptation.md) · [Latency and commands](../tables/x24_wrist_secondary.csv)

## Cost of one prior grasp under continuous friction

The measured selector stored one eight-byte motor choice and used a 710,388-byte frozen example bank. The mean measured lookup time was 90.66 microseconds per device when evaluated second, after the early placebo lookup. Selector-guided control averaged 18.00 microseconds per command, compared with 19.07 for fixed D4. These estimates include different motor mixtures and ordering effects.

A dedicated 350-command setup with no credit yields 1.20 expected completions per 1,000 commands at one subsequent job, 1.98 at five and 2.25 at twenty. The fixed choice with no setup gives 2.23. The earlier grid-based crossover at five jobs does not carry over. The productive support itself completed 213 of 256 starts. Crediting it for either policy changes the one-job estimate to 2.37 for the selector and 2.30 for fixed. These are scenarios based on observed means with no physical reset cost. A separate analysis fixed before the results were opened will compare the same production starts at both cutoffs. No price or monetary break-even follows. [All scenarios](../tables/x24_continuous_cost.csv)

## Shorter failures or better selection?

We froze this secondary cost comparison while the continuous-contact results were still masked. The question was whether a shorter cutoff could improve apparent throughput even when the program never changes. We used the official first completion time on each of the same 768 production starts, imposing either 350 or 1,000 actions. The actor received no deadline signal. This is a prefix calculation. It is exact for these programs when an operator aborts at the cutoff. It does not measure the behavior of an agent that knows its deadline in advance.

![Completion rates with matched stopping rules](../figures/x24_cutoff.png)

**All observed successes occurred by action 350.** D4 had 629 completions and 139 failures at either deadline. The prior-grasp selector had 651 completions and 117 failures. Shortening the deadline removed 90,350 wasted commands for D4 and 76,050 for the selector. It changed no observed success label. Unseen late successes remain possible.

| Difference in completions per 1,000 actions | Estimate | Pointwise 95% interval |
|---|---:|---:|
| Fixed motor, 350 minus 1,000 | +1.054 | [+.978, +1.103] |
| Prior grasp, 350 minus 1,000 | +.903 | [+.801, +.978] |
| Prior grasp minus fixed, both 1,000 | +.132 | [−.059, +.319] |
| Prior grasp minus fixed, both 350 | −.020 | [−.158, +.112] |
| Prior grasp at 350 minus fixed at 1,000 | +1.034 | [+.849, +1.194] |

The last row gives the selector a shorter cutoff. Comparing both at 350 removes that apparent throughput advantage. These rates pool completions and total actions, stopping early at success, with no setup or reset charge. The intervals use 20,000 paired resamples of the 64 independent blocks, conditional on these frozen programs. The study does not change the primary success result or the simultaneous intervals in [the friction study](modular_adaptation.md).

**Opportunity cost.** With three subsequent 350-action grasps, a 350-action setup reduced the difference to −1.033 [−1.168, −.899] if no setup completion counted. Crediting all 213 successful supports gave −.296 [−.428, −.169]. The support always ran for 350 actions to obtain its readings. In a separate steady-state scenario, adding 100 or 500 command equivalents of reset time per start moved the matched 350-action difference to +.013 [−.078, +.100] or +.023 [−.015, +.059]. Holding every slot for its full 350 actions instead of ending at success changed the steady-state difference to +.082 [+.011, +.153]. These are operational assumptions with unknown physical costs.

Independent integer counts verified all 72 rate rows and 90 contrasts. The analysis and check together used 1.29 CPU seconds and four allocated core-seconds. There were no additional controller or model calls. The next question is whether shorter stopping deadlines generalize to independent motion programs and surfaces. A matched commercial cost comparison would also need actual prices for resets and failures.

[All rates](../tables/x24_cutoff_rates.csv) · [All paired differences](../tables/x24_cutoff_pairs.csv)

## A deployment decision depends on the history of replacements

With stable dynamics, retention from scratch earned 8.35 additional rewarded actions per 100 on repeated short jobs after charging the first job. At a 50% chance of a replacement, the same programs lost 8.55 actions and incurred 5.27 additional misses in 21 jobs relative to clearing. Modules went from +5.62 to −8.16 actions and incurred 4.49 additional misses at 50% risk. Both means favor clearing in the latter case even before assigning a separate cost to failures. These are measured opportunity differences. They exclude any cost of an external signal that could identify remounts. At equal implementation cost, a strategy with both less work and more failures cannot recover its disadvantage through a nonnegative penalty for failure.

A break-even calculation must use the state distribution at the deployment frequency. The gain on a continuing device after a stable history was a poor estimate of the gain on a continuing device after many replacements. See [all risk levels and uncertainty](continual_adaptation.md). The study fixes no dollar value for a successful action and does not establish a field replacement rate.

## Separating the cost of retention from the benefit of deciding when

A wrong clearance decision and a missed job can each have a cost. We used the previously frozen [three-component comparison](continual_adaptation.md) on 128 pairs under nine replacement probabilities. These are additional analyses on the same histories. They add no new trials. An independent reconstruction using the underlying reports checked every one of 23,040 early decisions, 144 component estimates, 324 utility rows and 48 comparator rows. Intervals here are pointwise 95% from 20,000 whole-pair draws, conditional on the ten programs. Separate tables also resample independent discoveries within role.

| Work contribution over clearing every job, percentage points | Wide | Interior | Same risk for all |
|---|---:|---:|---:|
| Retain at the same frequency without matching risk | −1.65 | −1.82 | −2.05 |
| Match the rate of replacement | +2.99 | +2.14 | 0.00 |
| Use the local decision within that rate | +0.08 | +0.04 | +0.03 |
| Total | +1.42 | +0.35 | −2.03 |

In the widest mixture the rate contribution was +2.99 points [2.90, 3.09]. It more than offset the cost of retaining at random. For a given rate the local decision added only .08 [−.005, .17]. Between-rate benefit must be zero when the rate never varies between histories. In this population the monitor retained records on 37.0% of histories, losing work and incurring more misses than reset. Sharing the decision never transfers another device's numerical values.

![Estimated advantage after an additional charge for a missed job](../figures/x24_penalty.png)

For 21 jobs, let W be observed work fraction and F the number of jobs earning fewer than 20 rewarded actions. Define net value as W − cF/21, where c is an additional cost measured in fully productive jobs. A penalty adds to work already lost. It might represent rework or a missed delivery window. We have no field estimate of c. No score went back to an operating program.

| Additional cost | Wide, monitor minus clearing | Interior | Same risk for all |
|---|---:|---:|---:|
| None | +1.42 | +0.35 | −2.03 |
| One full job | −0.56 | −2.92 | −8.24 |
| Two full jobs | −2.53 | −6.19 | −14.46 |

The estimated crossing with clearing was .72 jobs per miss for the wide mixture and .11 for the interior mixture. Under uniform risk the point estimates favored clearing at all nonnegative prices. At one job per miss, the wide difference was −.56 [−1.14, +.02] points. The point estimates for the crossings are sensitive to discovery, and extra fees, labor, hardware wear and acquisition costs are absent. A dollar break-even claim is unsupported. Among the tested portfolio averages the highest net score switched from monitoring to clearing. The strongest individual fixed candidate could change this decision.

Analysis including the pilot cost 16.7 CPU seconds and 43 allocated core-seconds. No further simulator, GPU or paid API calls. [Contributions](../tables/x24_allocation.csv) · [Program contributions](../tables/x24_allocation_programs.csv) · [All utility scenarios](../tables/x24_penalty.csv) · [Crossings](../tables/x24_penalty_pairs.csv)

## Five ordinary searches versus one strong incumbent

On separate development histories, we compared five frozen programs from each role. Each original search had five minutes on two CPU cores and up to two million commands. An extra engineer-designed decision rule on the adaptive programs and a historical motor for the modules carry additional development cost. All searches remain in the evidence. We chose one candidate per role by work and separately by work minus the cost of one additional productive job per miss. Matched ranking used 268,800 commands per candidate. The pilot was excluded.

| Ranking objective | Standalone | Module | Robust fixed |
|---|---:|---:|---:|
| Work | .4230 | .4354 | .5023 |
| Value with an extra job lost per miss | .3107 | .2431 | .3587 |

The independent rank reconstruction checked 800,040 pairwise ordering conditions. For work the winning standalone program was selected in 66.3% of 20,000 whole-block resamples. The same fixed program and the same module won all 20,000 times, for both objectives. These are rankings on 16 new pairs. No program was selected using an old test score. The motivation for running this follow-up did come from an unusually high individual score on the preceding study.

The twelve primary contrasts compare each adaptive winner with the fixed winner at each cost and in each of the three fresh risk populations. The selected program stays the same across all three. We chose 128 pairs before evaluation. Planning half-widths derived from wide-mixture development variation range from .55 to 1.59 points. A 95% family uses a two-sided 99.5833% interval for each contrast. The entire adjusted interval must exceed +1 or lie below −1 point before assigning a practically meaningful advantage. Also report the effect of resampling the development histories and repeating selection within the roster.

This study cannot infer the value of independently generating a new set of five. To describe what happens with fewer of these candidates, we average the development winner's test performance over all equally sized subsets. Reusing the same five programs introduces dependence. None of these subsets counts as an independent discovery.

The selection and analysis fingerprint is `817596cb2e2dc5a5`. The two-pair software pilot used the four ranking rates. Its role was to test scoring and calculations, including remapping existing columns to exercise all evaluation shapes. It supplies no evidence about the new conditions. Independent recomputation covered 960,000 bootstrap comparisons and 930 subset contributions. The pilot and ranking, with all checks and both cold controls, used 7,560,000 commands, 298.1 CPU seconds and 391 allocated core-seconds, without a GPU or paid API. [Every candidate](../tables/x24_ranking.csv) · [Sample size planning](../tables/x24_ranking_size.csv)

## A single fixed discovery reversed the comparison

On 128 fresh pairs the development-selected robust motor beat both selected adaptive programs in all twelve prespecified contrasts. Every adjusted interval cleared the one-point margin in favor of fixed feedback. Repeating the ranking on resampled development histories gave the same decisions. This fits the hypothesis that the control available for deployment can differ sharply from the average over independent attempts.

![Deployment performance after development selection](../figures/x24_ranked.png)

The wide mixture equally weights replacement probabilities 0, .10, .50 and 1. The interior mixture uses .04, .16, .56 and .84. The homogeneous population uses .40 throughout. Replacement can occur between jobs. Within each population we averaged the rates on both members of a pair, keeping the entire pair together in each of 40,000 bootstrap draws. Each alternative faced the same starts and underlying innovations. The estimates below compare selected adaptive minus selected fixed in percentage points. The intervals adjust for all twelve contrasts. The two objectives have independently locked selections.

| Population | Added charge per miss | Standalone | Module |
|---|---|---:|---:|
| Wide | None | −8.23 [−9.03, −7.44] | −6.68 [−7.37, −5.99] |
| Interior | None | −9.57 [−10.50, −8.68] | −6.77 [−7.47, −6.08] |
| Same risk | None | −12.93 [−14.39, −11.54] | −6.68 [−7.43, −5.94] |
| Wide | One job | −5.05 [−7.19, −2.86] | −11.85 [−13.87, −9.83] |
| Interior | One job | −5.39 [−7.52, −3.24] | −12.03 [−14.07, −9.99] |
| Same risk | One job | −5.53 [−7.97, −3.18] | −11.57 [−13.89, −9.28] |

In the widest mixture, work was .4191 for the standalone winner, .4346 for the module and .5014 for fixed feedback. The adaptive work winners lost to the fixed one on 95.7% and 95.3% of paired members after averaging rates. Their own clearing controls gave .4257 and .4331. Retention changed these selected programs by −.66 [−1.07, −.28] and +.15 [+.04, +.27] points with pointwise 95% intervals. The selected standalone changed under the additional miss charge. It missed only 1.65 jobs per 21, against 3.06 for the fixed winner, yet lost more work than these avoided misses were worth at this price.

The winner is a feedback controller with rapid within-job calibration and no persistent state. The adaptive contenders have an additional engineered monitor. None received test outcomes or simulator parameters. All 277,776 jobs required to reproduce cold execution matched. An independent calculation from the raw outcomes reproduced 24 interval pairs, 960,000 draws and 930 subset contributions. The held-out comparison used 120,960,000 commands, 4,092.4 CPU seconds and 4,604 allocated core-seconds. No GPU or paid API was used.

[All tests and re-ranking](../tables/x24_rank_test.csv) · [Individual outcomes and latency](../tables/x24_rank_programs.csv) · [Clearing controls](../tables/x24_rank_control.csv) · [All subset sizes](../tables/x24_rank_subsets.csv) · [Selection probabilities](../tables/x24_rank_selection.csv)

### What another search could buy

For work in the wide mixture a uniformly chosen fixed program scored .3107 against .3696 and .3647 in the adaptive groups. Moving from one to five ranked attempts gained 19.07 points [18.76, 19.38] for fixed control. The gains for standalone and modular programs were 4.95 [4.59, 5.29] and 6.99 [6.64, 7.34] points. These intervals quantify physical sampling on the same roster. With two candidates the expected winning fixed score was .3660, with three .4129, with four .4581. A large part of that trend is the probability of including one exceptional solution.

A post hoc check dropped each matched discovery index in turn and followed the original development order. Omitting the second index reversed the wide work comparison. The standalone led by 13.43 points and the module by 14.99. Omitting any other single index left the fixed winner ahead. The next experiment should repeat the selection comparison across independently generated rosters and explicitly matched task horizons.

Our economic scenario, set before reading these test scores, requires expected work of at least .35 and at most five misses per 21 jobs. None of the single-draw expectations qualified. Thus a matched-service payback volume against one random attempt is unavailable, even when a larger pool would perform better. The service rule applies to an expectation over possible acquisitions. It offers no individual deployment guarantee.

**Marginal sensitivity after the failed one-search comparison.** We compared four versus five attempts under the same service rule. For a uniformly drawn subset of four, only one of the five omissions loses the development winner. Therefore the expected incremental utility for one 21-job sequence is 21 times the difference in test utility of the first two programs in development order divided by five. If the fifth discovery and ranking cost K fully productive jobs, repayment requires strictly more than K divided by that positive gain in sequences. K includes unmeasured inference and the additional ranking pass. These values describe a scenario and carry no measured dollar conversion.

| Wide population | Extra jobs earned per sequence | Sequences if K equals 10 | With one additional job lost per miss |
|---|---:|---:|---:|
| Standalone | −.008 | No point crossing | 24 |
| Module | +.152 | 66 | 19 |
| Fixed | +.910 | 11 | 5 |

For fixed work the gain interval from the two marginal estimates is [.858, .961] jobs, giving 11 to 12 sequences at the assumed price. The union bound on the two pointwise 95% limits gives nominal coverage of at least 90% per gain under the bootstrap assumptions. With an extra miss charge, four marginal intervals give only 80%. These exploratory intervals omit uncertainty over future program pools, market prices, maintenance and deployment transfer. An unseen independent search could find a weaker solution. Estimating the cost of repeated model-assisted rediscovery still requires a comparable service level and an actual inference price.

**Resources.** The 15 original searches consumed 29,588,088 commands, 139,026 resets and 311 requests including one failure. Across the five shared reservations they used 1,056.0 CPU seconds and 11,262 allocated core-seconds. This historical charge already appears in discovery accounting. No division of shared compute by role is implied. Ranking the 15 primary programs required 4,032,000 commands. Ten separate cold checks added 2,688,000. The earlier pilot and the deployment test are research expenses. Mean internal decision time per 100-action job, including setup and updates, was 161 microseconds for the selected standalone, 283 for the module and 138 for fixed feedback, excluding communication and simulation. Persistent numerical payload was 48, 48 and 0 bytes respectively. Economic reanalysis added 1.7 CPU seconds and 10 allocated core-seconds including a failed verification due to decimal export precision. Full-precision export passed 648 integer-crossing checks. No GPU, paid API or new simulator calls were used for this reanalysis.

[Discovery accounting](../tables/x24_acquisition_cost.csv) · [Service and cost frontier](../tables/x24_acquisition.csv) · [Ineligible comparisons](../tables/x24_payback.csv) · [Fifth search](../tables/x24_fifth.csv) · [All price scenarios](../tables/x24_fifth_cost.csv) · [Omission sensitivity](../tables/x24_fifth_omit.csv)

## What the offline table buys

A minimal collection scenario charges one 100-action calibration plus three 100-action executions at each of 16 starts per grid. At 64 grids this is 313,600 commands, equivalent to 3,136 short jobs. The original physical investigation used additional interventions. Production prices and the feasibility of exact resets on real equipment remain open. The numerical array alone would occupy 49,152 bytes as double precision values. Its serialized source uses 71,738 bytes inside 76,582 bytes of program source. Persistent state uses at most 664 bytes.

Relative to the same updating rule with no initial table, work rose by .0461 on independent starts and .0189 on tight starts. The latter also reduced misses from 5.77 to 5.42 per 51 jobs. The no-table rule still has a preselected motor and researcher-designed learning rule. These are performance differences, so we have no quality-matched payback estimate. A small initial table actually reduced performance. [Subset sensitivity and credit controls](continual_adaptation.md)

## Cost of continued local learning

The independent comparison charged every 100-action job including the initial calibration. At .01 radian start variability, keeping outcome records gained the equivalent of 1.66 fully productive jobs per 51 and prevented 2.20 misses versus retaining only the first calibration and the table. On independent starts the corresponding work difference was −.009 fully productive jobs. The full updating rule and the comparison share the initial table cost. At tight starts the action time rose from 3.13 to 3.28 microseconds and the end-of-job computation rose from 5.29 to 11.39 microseconds. Execution timing describes the local simulator, with transport and real hardware costs unresolved. [Evidence](continual_adaptation.md)

## Opportunity cost within numerical discovery

On the [four-path audit](hl_scaling.md), 38.62 million of the 50.12 million available commands contributed to scored new proposals. A further 10.02 million were needed to evaluate the current program under the same conditions. Budget charged to a failed run can exceed actual execution. Early success can make another trial possible under the original ceiling. Both mechanisms change the number of new proposals per million commands.

We will retain three quantities separately when comparing the numerical alternative with open-ended coding. The ceiling constrains exposure, metered execution measures simulation, and candidate count describes the opportunities to compete against the current program. Neither supplies a price for model reasoning. A successful inherited controller can alter all three parts of this accounting. [Command allocation](../figures/x24_search_use.png)

## A short wait and a saved calibration on tongs

For one inspected controller on the negative side of the [packet experiment](modular_adaptation.md), an extra tick at the calibration decision completed all 24 jobs with a twelve-update interruption. Mean commands to termination were 256.4 for the wait and 257.9 for retention, plus a separate 350-command support for the latter. For one subsequent order, dividing aggregate successes by aggregate command cost gave 3.90 [3.86, 3.94] successes per 1,000 commands for waiting and 1.64 [1.64, 1.65] for the retained record. If every successful support also counts as production, retention rose to 3.29 [3.28, 3.30]. Under the same marginal rates with ten orders, the retained alternatives project to 3.41 and 3.76 while waiting remains at 3.90. The observed point estimates give no positive finite workload where paying for the record is better under this specific short fault.

When the initial hold lengthened to 18 updates, waiting achieved 17/24 and retention 24/24. Completion rates on one subsequent job per setting were 1.51 [.80, 2.53] and 1.64 [1.64, 1.65] per 1,000 commands with discarded support. The programs have unequal success rates. This does not establish a matched-quality break-even volume.

These are pointwise 95% layout bootstrap intervals for ratios of totals, conditional on a single inspected program. The horizon projections duplicate the empirical rates and omit physical reset costs, downstream harm, variable outage durations and the cost of designing the monitor. The support is assumed to have healthy sensing. No business profitability is inferred. [All deployment scenarios](../tables/x24_packet_wait_cost.csv)

## How many jobs pay for an earlier support?

X109 compared two ways to handle 18 missing readings at startup. Across 20 new negative-offset layout blocks, retention and holding the sensed wrist position both succeeded 20 times. Retention took 256.25 commands per job after a 350-command support. The position hold took 273.55 with no support, an extra 17.30 [16.75, 17.90] commands by paired 95% block bootstrap. Waiting before moving took 275.30.

Assume K repetitions at those mean rates with the same fault and device. If calibration is unproductive, compare K / (350 + 256.25 K) with 1 / 273.55. Retention first exceeds the position hold at K = 21. If the successful support counts as one completed production job, replace the first numerator with K + 1. The crossing is then five subsequent jobs. Against waiting before moving, the two crossings are 19 and four. At one subsequent job, charging the support gives 1.65 completions per thousand commands with no credit, or 3.30 with credit, versus 3.66 for the position hold.

These are conditional throughput scenarios from a reused sample. Actual repeated work, offset persistence, equal future success, support availability and pricing remain uncertain. The experiment provides no financial break-even estimate. A fair comparison should include a supervisor-designed alternative that operates without a support as well as a reset program. [Scenarios](../tables/x24_pose_rates.csv) · [Methods and failure analysis](modular_adaptation.md)

## When does a support save work if most jobs start normally?

An evaluation with a fault on every job may overvalue retention. X112 reweights the 16 matched layout blocks from X110. It asks how often startup loss would need to occur before a retained record beats an observation-only wait. The comparison uses the fresh and output-jitter rows, with the same random interruption durations and negative actuator offsets. The wait uses a tolerance to avoid treating a tiny fluctuation as a fresh reading. In these data both methods succeeded on every job. One other option, a fixed 25-command wait, assumes a known maximum interruption length. We also report cold control and the positive sign in the tables.

![Throughput advantage of one support over waiting as fault prevalence varies](../figures/x24_fault.png)

If p is the affected fraction of subsequent jobs, the sample mean command saving per job is 0.875 + 19.1875 p. This follows from averaging the observed saving of 0.875 with fresh sensing and 20.0625 with output jitter. With K follow-up jobs and no credit for the 350-command support, retention is faster when K times the saving exceeds 350. If the support produces a usable job, compare completions per command with one additional completion in the numerator.

| Assumed affected fraction | Commands saved per job | First subsequent job count favoring retention, no credit | With support credit |
|---|---:|---:|---:|
| 0% | 0.88 | 401 | 111 |
| 1% | 1.07 | 329 | 91 |
| 5% | 1.83 | 191 | 52 |
| 10% | 2.79 | 126 | 34 |
| 25% | 5.67 | 62 | 17 |
| 50% | 10.47 | 34 | 9 |
| 100% | 20.06 | 18 | 4 |

With 50 jobs and an unproductive support, at 25% faults retention lost 0.020 completions per 1,000 commands [−0.028, −0.011]. At 50% it gained 0.051 [0.036, 0.065]. These pointwise 95% paired layout intervals use 50,000 bootstrap draws, conditional on the assumed rate, uniform weighting of the sampled device settings and a single program. They omit uncertainty in fault prevalence and between-program variation. For the other sign, cold control completed all trials even under interruption. There is no reason to assume that a support is the best investment across devices.

We report strict integer crossings only when observed completion matches within blocks and there is a crossover. Blanks include incomparable quality and no crossing. A separate decimal calculation checked 58 crossings and all 588 scenario values. This analysis used 1.93 CPU seconds, seven reserved core seconds and no new simulation, GPU or paid API. The original controller cost remains unpriced. This is a scenario analysis, with no empirical estimate of how often failures occur or how long a record stays useful. Should a real calibration be credited, and how often does a device need recalibration? [Thresholds and cost intervals](../tables/x24_fault_threshold.csv) · [Job rates and expected misses](../tables/x24_fault_volume.csv) · [Paired experiment](modular_adaptation.md)

## How reliable must a saved record be?

The prior [development intervention](continual_adaptation.md) showed large losses after an unknown change. Separate [sensor interruptions](modular_adaptation.md) could make an accurate saved record useful. X117L, commitment 8e2c78659359364a, fixes this secondary analysis before the eight-program sensor comparison is opened. It uses only published aggregate cells from that same experiment. It will add no independent trials and no controller selection.

Consider always loading the offered record versus always clearing it. Let p be the chance of a startup hold, q the chance of receiving a record from an independent device, and x the chance of both. The four gains in official success for no incident, hold only, unrelated record only and both are a, b, c and d. The expected gain is

> (1 − p − q + x)a + (p − x)b + (q − x)c + xd.

We show x = pq for independent incidents. Without that assumption the sharp range at the measured cell means comes from x = max(0, p + q − 1) and x = min(p, q). It describes uncertainty about incident overlap. Sampling uncertainty is separate. No incident rate has been measured on hardware. The sampled device and start distributions must be representative conditional on incidents for this calculation to apply. An exchange models independent reassignment, with no claim about gradual drift or faults concentrated on difficult devices.

Use p of 0, 1, 5, 10, 25, 50 and 100 percent and q of 0, 0.1, 1, 5, 10, 25, 50 and 100 percent. Show all eight programs, four per role, and three equal-weight summaries. Report the sign boundary under independence. For a conservative simultaneous 95% envelope on the four gains in each summary, bound the 64 independent exchange-pair contributions in [−1,1]. The Hoeffding radius is √(2 log(480)/64), about .439. This will often leave the decision unresolved. The original paired intervals answer the narrower measured comparisons more precisely.

For J jobs sharing one paid 350-command support compare the retained rate Js/(350 + Jh) to the reset rate s₀/h₀, where s denotes mean successes per job and h mean commands. Credit no useful work on the dedicated calibration. Under independence require s ≥ s₀ and g = sh₀ − s₀h > 0. Only then is the first strictly better whole job count floor(350s₀/g) + 1. This is a ratio of totals over an installation mix without retries. A particular device could still fail indefinitely. Show adverse and unreachable cases. These calculations cannot price model inference or establish a financial saving. Is there enough evidence of the two incident rates and their dependence to recommend retaining a record?

On earlier pilot cells the first independent check failed because a nine-significant-digit output rounded a command mean by more than the check allowed. Retaining sixteen digits resolved the discrepancy without changing the estimator or weakening the check. Verification covered all 168 summary scenarios. The arithmetic preflight used 1.4 CPU seconds and 11 reserved core seconds including the failure.

## Marginal Spin work after long discovery

At the hour checkpoint the average correct-record advantage over reset was 5.69 useful actions per 1,000 standalone and 2.89 with the inherited motor. If a 500-action calibration prevents other work at reset productivity, loses its entire output and remains valid indefinitely, dividing the lost output by these point estimates requires about 86 or 168 subsequent full jobs to repay it. These illustrative ratios omit uncertainty, discovery costs and outages. Free retention of a productive first job changes the accounting. A peer record had a much larger downside. See the [measured contrasts](hl_scaling.md).

## Calibration insurance depends on what failed

Across eight long-search tongs controllers, a healthy support bought 466 additional successful jobs in 2,048 early-interruption starts. It bought only two in 2,048 intact starts. If the support itself suffered the same early interruption, its net gain on interrupted jobs was zero. Healthy calibration took 350 commands per device and policy and completed 981 of 1,024 supports. A support can produce useful work. Equating every support with a full lost job is a separate assumption. These counts do not measure fault prevalence. We will vary the hypothetical chance of a wrong record separately from the chance of losing startup packets. [Sensor study](modular_adaptation.md)

## How much was an extra half hour worth?

In the [tongs discovery panel](hl_scaling.md), later structural revisions changed all 640 standalone command sequences. Two starts improved and two deteriorated by the official deadline. The mean first event, counting failures at action 1,001, moved 36.43 commands earlier. A change in throughput can matter even when final success is unchanged. Experiment X130 (53184c5345ff21b0) will summarize the full completion curves and the effect of charging for reset, failure and calibration. The planned scenario compares equal service floors of .95, pricing the extra serialized half hour explicitly in simulated-time equivalents. This is exploratory analysis of opened outcomes. Actual inference price and the economic conversion between robot time and search delay remain unknown.

Measuring tongs checkpoints and auditing all interventions used 130,003.1 CPU seconds and 135,349 reserved core seconds. The two validation searches, their pilots and checks added 6,265.0 CPU seconds. The guarded comparison pilots used 439.2. These exclude original acquisition and execution of the numerical search prefixes, which already appear in the discovery ledger.

**Measured use through 16:54:04 UTC.** The scheduler had closed 604 allocations, with 566 completed, 25 failed and 13 cancelled. They used 737,090.2 CPU seconds (204.75 hours) and reserved 1,003,031 core seconds (278.62 hours) with zero GPU seconds. Active allocations were excluded. Failures include checks, infrastructure and replaced measurement attempts. These are scheduler states, not a count of failed robot discoveries.

The current [discovery ledger](../tables/x24_discovery.csv) covers 139 concluded sessions. They were offered 32.25 agent hours in parallel and used 31.34 hours between activation and closure, including experiment time. They issued 5,645 requests with 52 failures. Sum each session only once for 487,068,113 recorded commands. Counts include realized requests. The previously corrected budget overrun remains in the [audit](hl_scaling.md). Receipt before activation, aggregate supervisor work and the service's own scheduling are outside each search clock. Token attribution, model cost by discovery, hardware depreciation and institutional prices are unavailable. No new paid service was used.

## What would repay an extra half hour of tongs discovery?

Use a stable device, independent fresh starts and a fixed record from one measurement. Require terminal success of at least 95% on each side. At 50 commands per simulated second, the expected charged seconds per success equal the sum of mean capped duration, reset overhead and expected failure penalty in commands divided by 50 times success probability. In this scenario a serialized second of discovery costs the same as a simulated second of operation. For incremental setup time F and a saving s per expected success, the strict crossover is the first integer greater than F/s when s is positive. A 350-command calibration costs seven seconds before any overhead. In the search comparison this initial cost is common. Price, energy, idle capacity, physical wear and actual inference bills remain unknown.

| Change | Seconds saved per success [95%] | Extra seconds | Successful jobs to repay |
|---|---:|---:|---:|
| Standalone 30 to 60 min, retained | .731 [.001, 1.642] | 1,800 | 2,463 |
| Standalone 30 to 60 min, reset | .761 [.032, 1.702] | 1,800 | 2,366 |
| Module 30 to 60 min, retained | .014 [.002, .035] | 1,800 | 128,438 |
| Module 30 to 60 min, reset | −.018 [−.186, .127] | 1,800 | None |
| Standalone at 60 min, keep versus reset | −.029 [−.093, .001] | 7 | None |
| Module at 60 min, keep versus reset | .064 [.001, .190] | 7 | 110 |

Baseline here means no extra charge per reset or failure. The [completion study](hl_scaling.md) uses five discovery paths per role. Columns summarize ratios of expectations in that mixture. They do not predict the experience of a particular robot. Of 3,125 whole-path resamples, only 31 repaid the standalone extension with retained state by 1,000 successful jobs, versus 2,882 by 10,000. For module calibration, 821 crossed by 100 and 2,101 by 1,000. Resampling frequencies describe sensitivity to this limited roster. With 500 reset and 1,000 failure commands added, the module calibration point estimate moved to 108 completions. Standalone calibration had no crossover in any of the six point scenarios. Offline delay could be amortized across a fleet. Calibration may recur separately per device. When devices change, obsolete records can sharply raise failure cost and invalidate these projections.

[All 36 scenarios](../tables/x24_service_value.csv) · [Uncertainty and volume sensitivity](../tables/x24_service_sensitivity.csv) · [Search costs](../tables/x24_discovery.csv)

### Spending through December 31 at 17:44 UTC

A single accounting pass counted 635 closed allocations. Of these 596 completed, 26 failed and 13 were cancelled. They used 811,708.4 CPU seconds and reserved 1,107,005 core seconds. The 39 unsuccessful or cancelled allocations contributed 697.6 CPU seconds. Sixteen queued or unsettled allocations are excluded. The 54 discovery allocations alone used 71,332.7 CPU seconds against 291,994 core seconds reserved. Their gap includes the time spent writing and diagnosing programs while simulation capacity was available.

The [159 closed search sessions](../tables/x24_discovery.csv) had 35.75 offered hours and 34.77 elapsed agent hours including concurrent searches. Their 6,456 development requests included 64 failures, with 570,669,432 measured commands and 7,781,926 resets. These are summed costs of the search process. Calendar time, model calls, and independent evaluation sample sizes have different units. [Archive effort](../tables/x24_effort.csv) records checkpoint eligibility and revision counts. Allocated GPU seconds and additional paid API spend are both zero. Attribution of inference cost to individual searches is unavailable.

## When is a saved calibration worth more than a known wait?

In the [long interruption test](modular_adaptation.md), all 256 matched jobs on the development-selected DM83 completed with either a stored record or a 31-action pause. Total execution used 58,050 actions with the record and 65,943 with the pause. The stored record thus saved 30.83 actions per subsequent job at equal observed completion. If a single 350-action support produces no useful work and the same device remains available, the mean action count favors retention from the twelfth subsequent job. This is conditional arithmetic. Each of the 128 supports actually reached success, so crediting that work changes the comparison. The interruption was imposed on every production job. This is neither a field frequency nor a price estimate.

Across all eight files at the same outage length the informed wait achieved 95.95% success in 313.69 actions per attempt. Retention gave 76.90% in 422.77 actions plus its support. Cold performance was 18.31% in 861.50 actions. Failures cost the full 1,000 actions. Quality differs substantially, so pooling these programs into a single equal-quality break-even volume would be misleading. The pause kept the measured initial pose as its target and benefited from knowledge of the longest interruption. A 31-action wait costs 620 ms on every job, even when sensor readings are healthy.

## When is it worth waiting for a healthy reading?

The independent interruption test showed that a fixed delay could be more dependable than memory when every job lost its first 30 finger updates. What if only some jobs are interrupted? In this post-result calculation a production job draws a fault with probability $p$. A fraction $q$ of faults hold 30 extra readings and the rest hold 18. The distribution is an assumption. No field failure rate was measured.

For each of the eight fixed programs, use the observed paired success and capped action counts on 128 devices, two starts per device. Mix the three conditions with weights $1-p$, $p(1-q)$ and $pq$. Let $s$ and $a$ be the resulting mean successes and actions per job. With $N$ production jobs the rate per 1,000 actions is $1000(Ns+b)/(Na+c)$. Retention pays $c=350$ for one healthy support. The other methods pay zero setup actions. The informed wait spends 31 commands at each start and knows the maximum interruption. Failure costs 1,000 commands. Set $b=0$ below. The [full table](../tables/x24_wait_value.csv) also gives the sensitivity case with actual successes during support credited.

![Success and throughput against the assumed chance of a long fault](../figures/x24_wait_risk.png)

### Expected workload across all eight programs

For 50 jobs, with every fault long, pooling successes and actions equally across the eight discoveries gives the following projections. Intervals in the last two columns are pointwise 95% paired intervals for throughput differences, using 10,000 draws of whole devices with replacement. The gross success probabilities matter because throughput alone can reward completing easy jobs quickly.

| Risk | Success, reset / retain / wait | Throughput, reset / retain / wait | Retain minus reset | Retain minus wait |
|---|---|---|---|---|
| 0% | .998 / .998 / .959 | 3.917 / 3.820 / 3.059 | −.097 [−.139, −.055] | +.761 [.665, .860] |
| 1% | .989 / .996 / .959 | 3.795 / 3.787 / 3.059 | −.008 [−.048, .032] | +.728 [.631, .827] |
| 10% | .916 / .975 / .959 | 2.905 / 3.506 / 3.059 | +.601 [.568, .633] | +.448 [.349, .547] |
| 25% | .794 / .941 / .959 | 1.954 / 3.101 / 3.059 | +1.147 [1.112, 1.181] | +.042 [−.058, .144] |
| 50% | .590 / .884 / .959 | 1.058 / 2.557 / 3.059 | +1.499 [1.463, 1.534] | −.501 [−.605, −.397] |
| 100% | .183 / .769 / .959 | .213 / 1.789 / 3.059 | +1.577 [1.543, 1.611] | −1.269 [−1.377, −1.160] |

The first two reset and retention success rates at zero risk round to the same number. Retention has a measurable setup cost. At 25% risk, its point estimate for throughput is slightly higher than waiting, with lower completion probability. A service requirement needs to specify which matters.

### One matched comparison

On DM83 when every job has a long fault, retention and waiting each completed 256/256 production starts. The two methods consumed 58,050 and 65,943 commands respectively before charging support. Retention saved 30.83 [30.61, 31.05] actions per production job. Dividing 350 by the saving gives 11.35 [11.27, 11.44] jobs. **Job 12** is the first integer with a lower expected action total after setup. It remained 12 at both bootstrap limits. This is one program and one physical law. Identical empirical success does not guarantee equal reliability.

A separate calculation from the public [cell counts](../tables/x24_late_cells.csv) and [support totals](../tables/x24_late_supports.csv) reproduced all 10,584 point quantities in 1,512 rows. There were no new physical jobs. Scenario length adds no independent observations. Occupancy, elapsed time between jobs, correlation of faults, record corruption and the cost of identifying a healthy support remain outside this calculation. An external reviewer should decide whether an action or a missed deadline better represents a useful deployment. A prospective test with randomly arriving outages would check how much the static mixture misses.

### Measuring again at every launch

In the heterogeneous tongs pilot, prior calibration took 350 commands and subsequent production averaged 261.25 commands with failed jobs charged at 1,000. Probing each time cost 292.08 including measurement, with identical outcomes on the 24 paired jobs. If the measured means and a stable device persisted, a previous support would reduce command cost once the number of jobs exceeds 350 divided by 30.83, or 11.35. Twelve jobs is a scenario based on development selection. Differences in success, failure cost, remounts or correction drift could overturn it. The follow-up measures the two costs separately. [Pilot](modular_adaptation.md)

## When does an earlier calibration pay for itself?

An exchange failure establishes that a record must match the device. The economic decision is whether to pay for a setup on this device or measure it during each job. We compared four cases with the same D4 tongs motor. One study used two balanced sign patterns at fixed magnitude per hand. The other randomized each offset independently. Both used 128 new devices, 64 exchange pairs and two starts per hand and law. There are no common subjects across these studies.

The stored option incurs the full 350-command experimental setup, even when only its first measurement is used. Let $c$ be actual commands including 1,000 for an unfinished job, $f$ the failure indicator and $p$ an extra failure charge. For $J$ production jobs and extra setup cost $s$, the expected net saving from retaining calibration is

$$J\left[\mathbb{E}(c_{fresh}-c_{stored})+p\,\mathbb{E}(f_{fresh}-f_{stored})\right]-(350+s).$$

The scenarios assume one stationary mount and future starts distributed like the measured starts. They do not extrapolate a learning curve. With no extra charges the following are point estimates with paired 95% intervals.

| Physical errors and fresh procedure | Prior minus fresh success, points | Commands saved per job | Net saving after 20 jobs | First positive job at the mean |
|---|---:|---:|---:|---:|
| Balanced, residual at 32 | 0 [−1.17, 1.17] | 27.85 [18.06, 36.70] | 207 [11, 384] | 13 |
| Independent, response at 1 | +0.39 [−1.17, 2.34] | 3.91 [−8.25, 18.73] | −272 [−515, 25] | 90 |
| Independent, response at 8 | +1.56 [0.00, 3.52] | 19.09 [6.80, 33.99] | 32 [−214, 330] | 19 |
| Independent, residual at 32 | −0.78 [−3.91, 1.95] | 23.61 [0.69, 44.33] | 122 [−336, 537] | 15 |

All four pointwise intervals for quality lay within a prespecified secondary tolerance of five points. That screen permits approximate cost comparisons. It cannot establish formal equivalence. Intervals here are from 50,000 whole-pair draws in each study. They differ from the wider simultaneous intervals for the primary experiments.

The 90-job crossover has **no finite upper assurance** because the savings interval per job crosses zero. Even in the eight-command comparison, only 5 of 64 pairs had positive net savings at 20 jobs. Occasional avoided failures can make the mean positive while most pairs lose. With a 5,000-command additional cost per failure, the independent-offset comparison against 32 commands reverses to a mean loss of 15.46 per job [−141.99, 194.63] before setup. It is driven by two more failures using the prior, with considerable uncertainty.

These calculations use command equivalents. They exclude the cost of building the nominal response model, prior controller discovery, hardware resets common to both procedures and unavailable model charges. A one-command setup might be cheaper than the measured 350-command support. That counterfactual needs a separate operational test. No policy saw an economic label or test score.

[Balanced quality](../tables/x24_balanced_probe_quality.csv) · [Balanced scenarios](../tables/x24_balanced_probe_cost.csv) · [Independent quality](../tables/x24_independent_probe_quality.csv) · [Independent scenarios](../tables/x24_independent_probe_cost.csv) · [Physical results](modular_adaptation.md)
