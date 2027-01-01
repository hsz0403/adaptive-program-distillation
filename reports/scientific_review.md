# Scientific review log

## X24 final review

The experimental window closed on January 1, 2027 at 04:58 UTC. Reporting resumed after an interruption. The last recorded work before the interruption was on December 31 at approximately 20:50 UTC. This review uses only evidence collected before the deadline. No additional X24 discovery or evaluation was launched during closeout.

**Executive summary.** Generated robot programs can reuse calibration between runs. That reuse sometimes buys faster startup. For these tasks, a strong controller can also remove most of the need to carry information forward. A positive comparison against a mismatched device alone gives weak evidence for the value of memory. The strongest evidence for continued updating comes from changing dynamics, where the comparison depends critically on whether the alternative is stale memory or a fresh start.

### Motor competence and adaptation

In the five-minute tongs comparison, modules with the inherited motor controller reached 93.8% nominal success and standalone programs reached 26.3%. In the milestone audit, lift occurred on 1,056 of 1,280 trials and the final third pinch on only 375. Reaching and lifting do not resolve the full manipulation problem. In the longer search, standalone checkpoints at 30 and 60 minutes reached 99.69% after support and 99.84% with reset. Poor motor discovery can hide adaptation, and strong motor discovery can eliminate its apparent advantage. These are empirical comparisons under different discovery histories. Inherited controllers carry prior engineering costs.

A device swap cost the modules 75.31 percentage points and the standalone programs less than one point in the long-budget comparison. A separate remount comparison cost 71.48 points with a paired 95% interval of 63.13 to 79.38. In 399 of 640 cases all five jobs failed. A large swap penalty can reflect damage from applying an incorrect correction. It need not imply that an accurate stored estimate beats fresh calibration.

### An intervention on the value of previous information

In X162, 128 hands, two starts and 22 conditions yielded 5,632 trials. With 16 independent joint offsets, a single 20 ms movement and a known transient model gave 228 successes in 256 trials, compared with 45 without correction. With 5 mrad measurement noise the one-step method reached 177 and the eight-step method reached 224. At matched timing, prior and fresh first estimates produced identical actions on all 256 comparisons. A wrong prior reached only 39 successes. The known response is consequential. Performance fell when that assumption failed, and the guarded alternative missed its prespecified gate. This is an engineered identification diagnostic. It cannot be credited to autonomous discovery.

The distribution of calibration errors matters as well. At matched magnitude, moving from a common offset to digit and joint variation changed success from 2,043 of 2,048 to 751 and 731 respectively in X148. Conclusions about robustness to one scalar shift do not generalize to arbitrary joint errors.

### Startup and continued learning

The prospective Spin replication used 256 fresh devices. Mean performance rose from 0.8790 with reset to 0.8989 with memory. The first 100 actions accounted for 84.3% of the gain with a paired 95% interval of 71.6% to 102.9%. The ratio can exceed 100% if later gains reverse. On 63 of 256 devices the outcome worsened. First-event timing was unchanged on 87.3% of devices while the early stable-performance rate rose from 40.5% to 60.4%. These observations favor earlier stabilization. In the clean stationary test, 34,560 post-first transitions showed no further change.

In the 500-action changing sequence, standalone updating gained 5.97 points over freezing after one observation and 0.96 over resetting. The corresponding modular contrasts were +4.27 and −0.15 points. Avoiding stale information explains much of the improvement. The short-horizon observer pilot also warns against assuming that a second copy of the program can infer what it would have observed under its own actions. The standalone observer lost 9.20 points against normal operation and 10.74 against an extra physical run. The inherited comparison against normal operation was −0.18 points. This pilot covered 12 devices, 20 programs, 50 jobs, two laws and six conditions. It remains exploratory.

### Discovery budgets, independence and limitations

Longer discovery enabled major gains in tongs motor competence. Improvements were uneven and sometimes reversed. A post hoc development intervention on one failed selection isolated the estimator change while holding the movement fixed. Performance fell from 0.932 to 0.001 across 39 settings. A checkpoint from the same search is a repeated measurement. Neither the number of simulated jobs nor the number of checkpoints estimates the number of independent discoveries. Report independent attempts, paired device contrasts and exploratory diagnostics separately. The detailed study reports retain the prespecified comparisons, intervals and negative outcomes. This retrospective synthesis introduces no new significance tests.

An authentication failure prevented the last three short sessions from starting. The panel contains 27 of 30 sessions with all three cutoffs. The planned larger panel, gated follow-ups and late observer replications missed their launch windows. The final development batch X173D completed but lacked the required independent verification. Its outcomes remain unopened and excluded. No transfer gate was reopened. Missing observations are missing, including the three unstarted runs. No new test cases were drawn during closeout.

### Reproducibility and economics

The final accounting covers 803 settled allocations, 1,130,459.39 measured CPU seconds and 1,503,801 allocated core seconds with zero allocated GPU seconds. The last released interaction ledger covered 198 sessions, 750,509,958 metered commands, 10,055,719 resets and 94 failed requests. These totals have different scopes. Model inference prices and token counts remain unknown. Additional paid API expenditure was zero. In X159, stored and fresh 32-command calibration each scored 447 of 512, with five unique successes on each side. The estimated saving was 27.85 commands per job with a 95% interval of 13.67 to 40. A 350-command setup gives a point crossover at 13 jobs under those assumptions. In X172 the net estimate fell to 3.91 commands per job with an interval of −8 to 19. Neither result establishes a monetary advantage.

### Paper assessment and handoff

Weng’s Heuristic Learning motivates executable discovery. Code as Policies and CaP-X make broad claims of novelty for generated control programs difficult to defend. The narrower contribution is an experimental method for separating motor competence, harmful mismatch, startup savings and the value of continued updating. See [the literature review](literature_review.md) for the evidence and boundaries of that positioning.

**Proposed titles.** “When Does a Robot Program Need Memory?” or “Separating Motor Discovery from Persistent Adaptation in Executable Robot Policies”.

**Draft abstract.** We investigate whether robot programs discovered by coding agents improve across deployments without further model inference. We compare retained, reset, exchanged and frozen-after-one memory with robust feedback and classical calibration. On Finger Spin, a prospective study localizes most of the observed gain to startup. On dexterous tongs, inherited controllers confer a large short-budget motor advantage, while longer standalone discovery yields high competence even with reset. Matched interventions show that harmful memory swaps can coexist with identical actions under stored and fresh identification. Changing dynamics reward updating relative to stale estimates, with smaller and inconsistent gains over reset. These results motivate reporting motor competence and fresh-calibration costs alongside apparent adaptation.

**Recommended figures and tables.** Lead with nominal competence by discovery budget, paired startup windows, the reset versus frozen-after-one contrasts under drift and the matched prior versus fresh intervention. Tabulate individual sessions, incomplete runs, device-level uncertainty and cost assumptions. Keep diagnostics separate from confirmatory comparisons.

**Questions for review.** How much prior engineering should be charged to modular discovery? Which physical changes make current observations insufficient? Does improved manipulation competence remove opportunities for adaptation on harder tasks? The next campaign studies manipulation breadth across eleven tasks with an explicitly privileged object-state interface. It has a separate clock and fresh cohorts. Earlier proprioceptive results are historical controls only.

## Twelve-hour review · 16:58:20 UTC on December 31

The campaign started at 04:58:18 UTC. We will use the remaining time through January 1 at 04:58:18 UTC to test learning on recurring starts and separate the value of discovery time from the simulator allowance. The first 139 closed sessions include 24 hour-long searches. Two more are in progress. Feedback can substitute for saved calibration on both tasks. A new target campaign has lower priority because the required source and sensitivity tests have not passed together. [Allocation](../ROADMAP.md) · [Discovery record](../tables/x24_discovery.csv)

![Correct, reset and peer data on independent devices](../figures/x24_interim_memory.png)

## What the first twelve hours established

### A. Competent motion and valuable memory are different requirements

With five minutes per search, tongs modules completed 93.8% of nominal trials and standalone agents completed 26.3%. Lifts overstated competence. Among 1,280 standalone starts, only 375 completed a third pinch despite 1,056 lifts. In a separate hour-budget study, 30-minute and 60-minute standalone files both reached 99.69% after one support. Clearing the final state still yielded 99.84%. There was little remaining room for memory to raise success. These are [paired motor comparisons](modular_adaptation.md) and separate [search trajectories](hl_scaling.md), with different cohorts.

The apparently similar final controllers failed differently. Transplanting a record cost the modules 75.31 points, versus a change of less than one point for standalone policies. Under a matched physical remount, modules preserved the old calibration across five jobs, costing 71.48 points [63.13, 79.38] at the same current setting. In 399 of 640 histories they missed all five intervening jobs. This comparison rules out the new setting's inherent difficulty as the sole explanation. The controller design and exposure to changing devices still matter. No role was randomized to a particular update algorithm.

A clean earlier measurement can be valuable when current sensing fails. Two of eight tongs discoveries account for 464 of 466 net rescues under one early outage. If measurement during support also fails, the apparent insurance vanishes. A wait or selection of a robust cold program might provide comparable service more cheaply. The [independent protection test](modular_adaptation.md) is the relevant next control.

### B. A new measurement can help without sustained refinement

On stationary Spin, 34,560 post-first transitions left the record unchanged. A separate [prospective startup replication](startup_memory.md) found 84.3% of the gain in the first 100 actions on 256 new devices. The probability of a first event by that point stayed at 87.3%. A 20-action run rose from 40.5% to 60.4%. Startup affects stabilization, and one failed program showed that even accurate earlier calibration can skip useful positioning.

In the changing-device study the 500-action standalone cohort gained 5.97 work points over freezing the first record and .96 over resetting. For modules these effects were 4.27 and −.15. In a different 128-device comparison that charged every action across 50 short jobs, standalone discoveries gained 6.62 points over freezing and 5.03 over reset. Modules gained 6.96 and 2.86. Both sets had more low-work jobs on average. Neither established superiority to separate robust feedback. The short deployment also changed the schedule mix. Do not compare the two studies as a randomized effect of horizon.

[Development-based selection](continual_adaptation.md) reversed one ranking. A selected fixed motor reached .501 versus .419 and .435 for the selected alternatives under a wide turnover mixture. One exceptional discovery drove this reversal. On tightly repeated starts a researcher-designed learner improved by 3.26 work points relative to its first record, with little difference on independent starts. It was given a strong motor. Only the fully independent recurring-start discovery can establish whether agents discover this use of history on their own. Recurring layouts may enable a single measurement per position.

### C. Search time bought motor competence

Twenty independent adaptive hour-budget trajectories first submitted their eventual terminal files after minute 30. Their five checkpoints are repeated observations. All five standalone trajectories in each task met their task threshold by 15 minutes. Most of the large Spin improvement was already present with memory cleared. Task completion on tongs saturated, even as the last half hour changed every standalone action sequence. Missing numerical submissions and a severe regression without a validity error help explain some gains over local tuning. New protected controls test these explanations separately.

The first search study offered time and simulation capacity together. The [planned crossed design](hl_scaling.md) independently varies those offers. It does not manipulate model reasoning directly. With only five paired discovery indices in the first study, the smallest two-sided exact sign probability is .0625. More tests on the same motor would not repair this limitation.

### Claims to withhold

* There is no general result that storing any calibration beats fresh identification. Strong feedback can identify a setting within a job. A damaging swap can dominate the difference between the matched and swapped conditions.
* A gain over a frozen first estimate can measure recovery from an obsolete value. Avoid claiming that continued learning requires long-term storage. Every-five clearing remains competitive.
* The earlier [transfer criteria](transfer_followup.md) remain unsatisfied. A measure of gain-only matching fell below the practical threshold. Neither the remount loss nor the new record effects reopen a closed cohort.
* No measured dollar break-even follows from the [economic scenarios](economic_analysis.md). Offline search effort, institutional capacity, setup and latency are measured in different units. Current model prices by session are unknown.
* The [literature review](literature_review.md) places code generation, adaptive manipulation, episodic recall and state substitution among established methods. The paper's strongest contribution is the joint experimental separation of motor improvement, calibration, mismatch damage, deadlines and the value of later updates on fixed executable policies.

### Independent methods review

A second reviewer inspected prospective methods and code with no access to raw outcomes. The reviewer found no reversed primary contrast or donor assignment. The review identified risk from code rejection during eligibility checks, a missing check of paired outcome order, shared service conditions and incomplete accounting for downstream audit time. A new per-pair reconstruction matched all 42,688 individual work measurements in the recurring-task software trial. A separate procedure tested zero-credit records, rejection of three deliberately wrong identities and 800,000 synthetic resampling statistics. Clock checks now cover queue admission, processing and final review. A warning involving reconstructed sensor residuals stopped the first sparse-write preflight. The rerun kept exactly the same starts. It required identical initial conditions, used a tolerance of 10⁻¹² for residuals after subtracting different endpoints and passed 21,216 uncached job replays. These are measurement checks only. The combined checks and both preflight attempts used 256.1 CPU seconds and 353 reserved core seconds.

The main scientific question for external review is how much evidence should qualify as continued learning when an agent may store one initially useful response per recurring pose. Another is whether to compare the expected discovery or the separately selected best deployable policy. The manuscript should report both whenever feasible.

## Decision at the halfway review

**Recurring-start discovery.** Proceed with ten development banks and three independently initialized searches per bank. Each has 900 seconds, two cores and up to six million commands. Scope includes standalone adaptation, augmentation of a previously selected and frozen motor, and independent memoryless control. The previous researcher-designed positive example motivated this distribution. We withhold the example and earlier conclusions from the solvers. This is a capacity test on deliberately recurring starts. All 51 jobs count. Existing sample size and inference rules apply, with a separate feasibility check for the entire verification chain before testing. Assignment commitment X95L **e7731ed82b763293**.

**Does a first visit suffice?** A conditional follow-up, X127I **bc836d9051cd54c1**, requires at least one role to pass both the active versus reset and active versus frozen criteria in the full recurring-start comparison. Use 32 new independent physical groups and all 20 adaptive assignments only if there is time to verify them. Keep the whole returned record at every job, only at the initial job, on first visits, on an equal number of early visits, on alternating visits or on the first two visits per layout. Include an independent placebo schedule on fresh starts. Each branch evolves separately. The controller sees no layout or write labels. Compare full versus first and first two visits, and the recurrence interactions, separately for both roles. Require a one-point effect and a positive family-adjusted lower bound across eight contrasts. Use 50,000 crossed draws of complete discovery blocks and physical groups with exact block sign checks. Label and timing interventions are experimental controls. The conditional roster limits extrapolation. A later write can contain a counter, a refined estimate or a response to a pose. These mechanisms need separate evidence.

**Reliability.** X129L **45267311b7a49237** specifies handling of failed filings, code review and budget overruns before assignments. Preserve unavailable versions as zero, verify recorded eligibility and keep every attempt. Independently check any administrative exception before reading results. The discovery contexts share infrastructure and an account. Their instructions prohibit outside access. Deployed execution has additional restrictions. No claim of complete host isolation follows.

## Halfway decision on independent resource offers

Proceed conditionally with X106L **e9be50b3c538becc**, three balanced rounds with nine development blocks per task. Compare 300 versus 900 seconds and two independent command limits per task. All 72 assignments get fresh standalone contexts. The independent variable is the offered resource, including the deadline announcement. Actual command counts and model reasoning are distinct. Earlier design and inference rules remain unchanged. No block may be dropped after inspection. We will defer the entire study if the full design and verification cannot fit before the stop or first activation would be at or after 21:40 UTC. Analyze shared timing rounds in addition to the nine blocks. All comparisons stay masked until the final receipts pass. The two roles in the preceding recurring-start study that can use memory are separate assignments from this time comparison.

**Measured use through 16:54:04 UTC.** The scheduler had closed 604 allocations, with 566 completed, 25 failed and 13 cancelled. They used 737,090.2 CPU seconds (204.75 hours) and reserved 1,003,031 core seconds (278.62 hours) with zero GPU seconds. Active allocations were excluded. Failures include checks, infrastructure and replaced measurement attempts. These are scheduler states, not a count of failed robot discoveries.

The current [discovery ledger](../tables/x24_discovery.csv) covers 139 concluded sessions. They were offered 32.25 agent hours in parallel and used 31.34 hours between activation and closure, including experiment time. They issued 5,645 requests with 52 failures. Sum each session only once for 487,068,113 recorded commands. Counts include realized requests. The previously corrected budget overrun remains in the [audit](hl_scaling.md). Receipt before activation, aggregate supervisor work and the service's own scheduling are outside each search clock. Token attribution, model cost by discovery, hardware depreciation and institutional prices are unavailable. No new paid service was used.

## Opening review · December 31

The most useful early result is a specific failure mechanism. A frozen tongs motor reached 63 successes on 64 new nominal starts. Exchanging only its vertical trajectory across starts reduced this to 29. The own-trajectory control reproduced every milestone. A second intervention preserved lift but failed to complete three pinches. These observations support current-start feedback as a source of motor competence. They do not establish persistent learning or generalize across independently discovered motors.

The parallel Spin screen found that strong fixed controllers remain competitive under substantial additive sensor faults. An informed compensation can lose to ordinary feedback when gain and observation uncertainty are combined. The new claim worth testing is whether persistent updates improve useful work over both a single calibration and a strong fixed controller once support is charged.

Questions for review include how much height compensation alone restores, whether gain uncertainty is recoverable under bounded actions, and how many independent discoveries can support a reliability claim. Development comparisons are descriptive. Confirmatory conclusions require a separate lock and independent draws. A formal interim review is due at 16:58 UTC on December 31.

## Pilot review

The first module around D4 scored 11/12 with reset. Correct state did not add a success. The same program lost six successes when given another device's state. A high absolute score after adaptation is an unreliable measure of how much was learned. The standalone tongs program improved by two readouts beyond its first support. Both gains involved completing a third pinch with less than .002 radians of change in a stored scalar. This calls for a sensitivity check and independent discoveries.

All three new adaptive Spin programs retained their first estimates unchanged. Under mild noise, the classical average across five supports improved RMSE but reduced task reward. Test robust identification, quantify how calibration costs affect the result, and keep a strong feedback baseline. Independent evaluation remains necessary. No pilot constitutes a transfer trigger.

## Prospective startup review

The test replicated a large early effect for five frozen programs. The timing contrast was 16.41 additional rewarded actions per 100 [15.54, 17.29]. Across discoveries the corresponding interval was wider [8.64, 25.46]. Full-horizon robustness and sustained updating remain separate questions. The strongest next test compares the calibrated program with very fast current-episode identification that earns useful work from the first actions. Nominal tests already showed that changing how the robot probes can remove the rare large errors of the first reference. This weakens any claim of superiority over classical control.

For review, is a ten-second setup opportunity consistent with deployments that allow only two seconds of work at a time? If a device alternates across tasks or physical contexts, how frequently would a previously accurate calibration become harmful? These issues determine whether the prospective startup result has practical significance.

## Mechanisms to falsify

A perfect offset correction alone failed to rescue the fifth motor. A renewed preparatory movement helped on new development devices, but it changed timing too. A subsequent prospective test found a 46.96-step preparation effect versus equal waiting. Even after preparation the warm program only recovered cold performance. Equal-energy alternative movements remain a useful check. The noisy stream comparison also establishes a difficult alternative to continual learning. A last-sample rule scored .905 on gradual drift, versus .901 for a longer-memory rule. Their dedicated calibration actions incurred substantial cost. The next question is whether an autonomously generated program preserves useful work while refreshing stale memory.

## Reset is a practical comparator

The [online development test](continual_adaptation.md) provides a concrete failure case for using only a swap control. Under switching, matching beat swapping by .280 and lost to reset by .255. The six programs all preserved their original state. New independent synthesis sessions should face variation during development before concluding that continued updating is hard to discover. An observation-triggered reset and the best fixed alternative are especially important competitors.

## Better estimates and worse control

The tongs study rejects a simple monotonic account of information retention on the two development programs. The first one lowered mean absolute calibration error by more than half after a second support and lost six net successes on 48 paired starts. Tiny state perturbations produced changes in both directions. Replication on another allocation and explicit command precision checks have priority over attributing this sensitivity to contact mechanics. The [score and diagnostic tables](modular_adaptation.md) include the uninformative action-sequence hybrids.

## Decision after prospective hidden remounts

Retain two separate estimands. Matching versus a peer measures device specificity. Retention versus reset measures the incremental value of history. A third test against freezing after one measures continued updating. In the new 128-device experiment the first was positive, the second negative and the third exactly zero. This rules out a claim of adaptive deployment value for these six programs under the tested schedules. The immediate rebound on return is consistent with stale calibration. A fixed discovery and a short online classical measurement are necessary competitors for the next study. The main open question is what changes if a solver encounters nonstationarity during development. [Full comparisons](continual_adaptation.md)

## Early scaling interpretation

Each of two long standalone searches found a competent controller by minute 15. Their final development advantage over reset was .0073 on Spin and zero on tongs. We cannot estimate reliability or separate discovery time from interaction budget from a single path. The immediate priority is multiple independent trajectories with unselected attempts preserved. Even a perfect reset score is evidence about motor competence only. The role of memory needs a population with recoverable loss. [Development data](hl_scaling.md)

## Sample size and units of inference

Five searches each assessed on dozens of devices improve estimation of performance for fixed programs. Only five search clusters inform the variability of discovery. We will publish both sets of intervals and enumerate sign patterns for scaling. We will label these descriptive. An external advisor should assess whether the January manuscript should focus on precise conditional causal effects, treating discovery reliability as a second experimental question that needs more independent contexts. [New scaling design](hl_scaling.md)

## Accounting integrity

A closed fixed-feedback pilot result came from a discovery that exceeds its interaction ceiling when reconstructed from a deterministic replay. The four remount tests compare the six adaptive programs with their own controls. Their arithmetic does not use this program. The next independent comparison must use the earlier eligible archive and explicitly report the sensitivity on new devices. [Affected comparisons](economic_analysis.md)

## Limits of the stored-information result

An eight-device follow-up challenged the targeted sensor intervention. On sustained 40 ms delays the standalone program succeeded on seven of sixteen starts with or without memory. A transient startup interruption gave a larger observed advantage, but its paired interval includes zero. This places the burden on a larger independent replication and evidence about likely operating conditions. [Packet results](modular_adaptation.md)

The [new-device budget sensitivity](economic_analysis.md) shows that the earlier compliant program was slightly stronger on average in all three regimes. Treat it as an independent sensitivity check. It does not replace any score on a closed bank.

## What information does a frozen motor retain?

A program can reset perfectly on every new device yet remain vulnerable to changes while it acts. X32A found this failure and X33A showed that present observations alone can repair abrupt sensor shifts. The intervention also produced a negative result. Restarting after a short-lived disturbance left both programs worse off in every device pair. Physical velocity and angle together provide redundant information about bias. How much improvement would survive if the observation channels drifted together or if actuator dynamics changed? Testing this alternative matters before generalizing from simulated sensor changes. [Details](continual_adaptation.md)

## Sensor assumptions limit apparent adaptation

On two selected motors, coupling velocity and angle errors reversed most of the recovery from a discrepancy-based correction. The unmodified programs showed only small changes between these measurement models. We should specify how simulated velocity is observed whenever we report a calibration benefit. The next question is whether an actual change in actuator strength can be identified and usefully corrected when bounded control may be saturated. [Matched tests](continual_adaptation.md)

## A replicated failure to update

All 15 stationary adaptive discoveries wrote memory and used it. The ten-support evaluation reproduced the exact behavior of the one-support record across 11,520 readouts. The distinction between once-only identification and continued revision is now observable across three generation contracts. One limitation is fundamental. A noiseless stationary offset can be learned once. Failure to revise a correct estimate provides little evidence of a model's ability to discover a better procedure when the device changes. Prioritize the independent changing-task comparison. Should the paper's main endpoint be continued improvement over a frozen first record, with mismatch effects reported as a separate vulnerability?

## Is a gain distribution with an atom at nominal scientifically appropriate?

The same retry policy that beat a frozen decision under discrete strength changes lost under continuous changes. A separate perturbation of one motor suggests a numerical check delayed its calibration and made early rotation rare outside nominal conditions. Exact nominal settings may stand for a factory-calibrated device, but assigning substantial probability to exact analytical dynamics needs justification. Report both distributions and avoid extrapolating from the two selected controllers. The next falsification should vary support duration and test additional independent programs.

## When is a restart effect worth paying for?

A 66-action setup rescued short starts for one motor, but did not make that motor the strongest on the full episode. A deployment with a strict 50-action cap cannot collect that record in the first place. Compare an explicit setup period with a fixed controller that can use the same uninterrupted time for production. Replication must use fresh discoveries, because we chose this program after observing its sensitivity.

## Before opening the changing-device study

The difficult comparator is a motor that measures the current device again on each restart. A discovery that beats its own stale initial estimate can still lose to that comparator. The next test counts the measurement cost in every real episode. Exchanged state is an additional check for specificity. The primary decision requires an improvement over reset and the mean of independent fixed controllers too. With five independent searches in each role, uncertainty across searches will remain even if we can afford many devices. A scientific question for review is whether the same policy should have to satisfy a separate no-harm rule on stationary devices before being recommended for mixed use.

## What information could have informed a submission?

For 13 of 40 independent short searches, most completed first-minute work happened after the selected submission. Those calls can still test a policy and help an agent decide to retain it. They cannot change that version's executable behavior. Report both clocks and treat search effort, model reasoning and simulator work as distinct. A second emerging concern is how often a program can rewrite a record without altering its decisions. We will measure dependence on the latest calibration separately from dependence on a longer history.

## A narrower claim and a harder recovery check

RAX is a close precedent for robot discovery and exploration scaling. Recurrent Summary Memory already uses memory replacement in a frozen neural policy. The defensible question here concerns improved task work from a robot program's own updates after accounting for an opportunity to recalibrate. See the [closer novelty check](literature_review.md).

The shortened deployment study suggests a benefit over resetting each time and little clear benefit over keeping just a few recent episodes. It also exposes a failure mode that the original long interface could obscure. Would a deadline-aware reset preserve the startup benefit while removing long failure runs? A second question is whether a wrong record has lasting consequences if the recipient is allowed to repair it. We have committed to an independent single-event study. All of the shortened deployment effects are exploratory.

## What counts as a useful recovery intervention?

Longer jobs allowed some programs to replace an obsolete calibration on new physical starts. The controls include a reliable indicator of the exact moment of change. Its strength underscores why a deployable policy must detect trouble by itself. Even unconditional extensions can improve a work rate if effort shifts from a difficult startup to easier steady operation. A rotation of each agent's actual extension schedule matches the count and the time budget. The next study will test whether choosing the right jobs earns additional work. A strict deadline permits only the state-clearing intervention. Both additions are supervisor designs. Questions for review include how much scheduling flexibility is realistic and how to count a late completion under a service guarantee.

## Motor competence passed a test that retention failed

Across five searches per role, tongs modules beat from-scratch control by 67.6 points on nominal physics. Their shifted success with memory was 0.16 points lower than after reset, even though exchanging records lost over 70 points. The data reject an interpretation of the full exchange gap as useful retention. Historical D4 is a strong selected starting point. The comparison does not identify a pure effect of architectural decomposition. A prospective test could randomize availability of a base motor across several motors of matched nominal skill. Would a deployment claim require a gain over a memory-free wrapper of the same motor?

## Recovery is a separate estimand

A one-time exchange of stored state induced lasting losses in every five-minute stationary Spin discovery tested in the two adaptive roles. Programs developed under changing conditions recovered most of their performance. This intervention is closely related to prior memory-swapping experiments. What matters here is the comparison to a one-time clear, a frozen wrong state, repeated substitution and uninterrupted operation. Do the smaller discrepancies trigger less repair? A randomized distance intervention should test that hypothesis. [Controls and uncertainty](continual_adaptation.md)

## Is stale memory too weak a control?

Across 128 new devices in changing conditions, continued updating beat the first record held forever. Resetting eliminated most of the apparent gain. The strongest fixed-feedback run scored .884 versus an average .757 among five fixed discoveries. Whether an engineer can reliably select such a rival before deployment is an important missing comparison. We recommend a development-only selection procedure evaluated on fresh matched trajectories. An early action advantage and a reduction in rare outright failures could be valuable even with small total reward differences. A decision model would need to specify the penalty for a missed job.

## Short deadlines as a possible boundary condition

The first positive reset and frozen-record comparisons in the new changing-task series occur under a 100-action deadline. The underlying searches were trained on longer episodes, the fixed comparison remains unresolved and a simple five-job erasure did at least as well on the point estimates. Failures increased with retention. Two interpretations are plausible. Prior experience may save repeated setup work, or early terminations may systematically handicap programs that did not anticipate them. The next independent discovery experiment varies the task horizon and includes fixed control in each condition. A strong claim about continued memory requires a stronger comparison than keeping an obsolete record. [Evidence](startup_memory.md)

## Why repeat independent discovery?

The device cohorts often estimate conditional effects much more precisely than the distribution of new programs. We increased the planned deadline experiment from five to ten independent six-program blocks before any attempt. Whether time-constrained discovery finds a strong fixed feedback policy is central. A new controlled intervention did not clearly reproduce the apparent persistence of smaller errors, despite an observable response in record writes. [Mechanism](continual_adaptation.md) · [Discovery replication](startup_memory.md)

## A limit of the informed reference

In tongs, the arithmetic inverse can demand an infeasible command. With positive bias, physically restoring the thumb while keeping all other shifts increased third pinch completions with no change in lift frequency. These observations localize an effect of feasible motion. They leave the contribution of initial contact sensing versus later grip unresolved. A sensing intervention could test whether a deployable estimator can bridge any of the remaining gap. [Experiment](modular_adaptation.md)

**How should we match search effort?** Raw candidate annotations mix cumulative and incremental units. We retained those counts for transparency. All six one-hour searches continued simulator work after selecting their final version. This activity represents a real cost even when it fails to replace the incumbent. Compare the archived programs at fixed deadlines, with the full interaction ledger available. [Reconciliation](hl_scaling.md)

**Mechanism question.** Direct early thumb restoration helped on positive shifts. Advancing the contact signal by changing measured angles improved one intermediate event and degraded another. The eight originally successful trials broken by that change matter as much as its ten rescues. Should the next intervention target approach height, finger posture, or a coupled constraint? [Paired failures](modular_adaptation.md)

**What is the right comparison after a return?** If a robot performs better on a familiar setting only because it failed to update during an intervening one, the return gain may come at a net cost. We will compare crossed histories, work through the intervening phase and reuse of a saved record under an informed selector. The latter establishes possible value conditional on knowing which setting returned. [Design](continual_adaptation.md)

**Recall or failure to overwrite?** A matched history can raise work relative to an alternative history when neither beats an empty record. Most of the apparent short-job familiarity advantage came from trials in which the previous record was unchanged. Those trials are defined after treatment. An independent duration intervention will test the proposed explanation in two designated case studies. [History evidence](continual_adaptation.md) · [Costs](economic_analysis.md)

**Decision rule for the return mechanism.** The proposed stale-record explanation requires a reduction in unchanged records and a reduction in the familiarity advantage when the intervening opportunity is longer. The further claim of a material cost must pass a two-job comparison with reset. A selective failure of the economic prediction will be visible separately. [Eight-test commitment](continual_adaptation.md)

**Can we distinguish low incremental value from an imprecise null?** In new tongs development cases storing the offset gave zero net improvement, but the 95% interval still allows more than two points either way. We will use a 2-point practical margin, widen for the three primary questions and expose rare-disagreement uncertainty. The guided rule inherited ideas and development costs from earlier discoveries. [Comparison](modular_adaptation.md)

**Strongest new result.** Two development-selected programs retained their earlier record through most short intervening jobs. On 256 independent triples, all four prespecified predictions held for each. The result explains one way an apparent recall advantage can arise. It cannot establish how prevalent this behavior is in new discoveries. A separate all-attempt replication was fixed before starting new deadline-specific searches. [Design and numbers](continual_adaptation.md)

## Which failure should an adaptive program avoid?

For both selected Spin cases, changing only the recovery timing could shorten some failure streaks. Maximizing mean work across three development schedules still selected the latest option. The mean implicitly assigns the same value to every rewarded action and no separate cost to blocking a sequence of jobs. An external application would need to justify a penalty before selecting a different operating point. The tongs study similarly specifies its practical margin in completions per 50 starts, with a safeguard against false precision from rare discordance. [Timing result](continual_adaptation.md) · [Tongs commitment](modular_adaptation.md)

## Can a hard friction regime justify persistence?

One prior grasp contained information that could change which of four frozen motors worked well. The evidence is narrow. A supervised engineering selector benefited mainly at the lowest friction level in a seven-level development grid. This is one-shot selection and its apparent effect depends on which levels receive mass. We need an independent continuous draw, a strong fixed alternative for the low range and identical deployment opportunities. The history question also has close motor-learning precedents, which constrain what we can claim from first-return work. [Contact experiment](modular_adaptation.md) · [Motor memory literature](literature_review.md)

## An explicit equivalence result

The saved measurement improved success by .29 points over a current reading and by 50.68 points over the wrong reading. Both corrected uncertainty procedures met the two-point equivalence margin against current sensing. This result establishes a narrow limit on persistence in a sensor-rich setting where one can afford to measure again. It says little about tool properties hidden until grasping. The global movement alternative absorbed much of the improvement over plain calibration. A claim of at least two additional points over that stronger alternative did not pass. [Controls and results](modular_adaptation.md)

## A new failure to meet the population criterion

The development friction grid suggested that a previous grasp could guide motor choice. On unseen continuous settings the overall gain was 2.86 points [−0.26, 5.86] with multiplicity adjustment. It missed both parts of the criterion against fixed control. A wrong prior choice was harmful enough that matching still beat exchange by 8.81 points. A separate mechanical intervention localized most of D4's fragility to the squeeze. The two motors differed little in their sensitivity to an isolated tool-surface change because the contact coefficient was dominated by the other surface.

The next decision should consider operational knowledge. An operator who knows only that the surface is in the lowest band could commit to one fixed specialist. Its point estimate exceeded the measured selector there. Neither example demonstrates a generally better persistent controller. [Contact findings and controls](modular_adaptation.md)

## A throughput gain can come entirely from terminating failures earlier

No successful production grasp in either contact arm required more than 350 actions. At 1,000 actions for fixed D4 versus 350 for the selector, the apparent gain was 1.034 completions per thousand actions. At 350 for both, the difference was −.020 [−.158, +.112]. We should match deadlines or compare success, failure and duration separately before claiming economic value. The abbreviated deadline used no information from the test outcomes. It was frozen in advance as a secondary sensitivity test. [Measurements and costs](economic_analysis.md)

## When two useful milestones improve and success declines

A later ascent increased the marginal rates of third pinches and lifts, yet the probability of a completed hold did not increase. Joint success requires these events on the same start with sufficient overlap. A development reward that adds separate milestone scores can prefer the wrong motor. In [the fixed-movement comparison](modular_adaptation.md), the unmodified controller won even before imposing a nominal competence requirement. A remaining question is whether an additional controlled attempt can recover a missed pinch without reopening an already stable grip.

### When more progress signals accompany poorer task completion

In a paired developmental intervention, the extra pinch retained 108 third-pinches across 128 cases. It lost 77 completions. Of those, 74 still attained the required height and third pinch at some point. Delaying the lift nearly eliminated the extra movement's harm, but only three independent poses accounted for the advantage of delaying alone. Our stopping criterion rejects every modification in this screen. The strongest evidence concerns coordination and the risk of relying on marginal milestones. No discovery or adaptation claim follows from this engineering intervention.

### Frozen after one is a weak comparator at high turnover

At a 50% unannounced replacement risk, both short-job groups gained about 5.5 points over their first frozen estimate and lost more than eight against clearing it. Previous replacement history also reduced the value of memory when the current device stayed in place. An immediate decision based on a stable calibration premium overstates the range over which retention pays. Test a short-history alternative and a practical reset rule before concluding that continual state updates are valuable in this setting. These are sensitivity results on development devices. Neither a universal threshold nor a new transfer gate follows.

### Active use of history without a measurable benefit

On stable short jobs the action sequence changed in 80% and 98% of comparisons against the one-recent-job diagnostic, yet mean gains from older jobs stayed under .4 points. Older experience did not produce a clear increase at any of 16 tested combinations. This exploratory absence of a positive lower bound cannot establish equivalence. The recent intervention simulates alternative histories. Only periodic clearing and decisions based on available observations qualify as deployment alternatives. A prospective comparison to the most recent calibration already exists as a secondary endpoint in the deadline study. Keep its original status.

### Information timing is a competing explanation

A tuned motion threshold offered no benefit over the simpler calendar in the equal-risk mixture. Perfect timing based on current scores, if available, left only about one additional point for planning over the complete future on short jobs. A score-aware intervention is unavailable in operation. A more plausible improvement might come from identifying which turnover regime the robot is in during early work. The distinction between an individual measurement and a risk estimate shared by many devices matters for any claim of personalization.

### Which information needs to be specific to the current device?

A development test suggests one answer for deciding when to clear and a different answer for the numbers kept. Either robot may be able to infer a shared turnover rate. Numerical records may require a much closer match. Test these separately while holding mean turnover constant. Early clearance decisions could increase the probability of failures even when they improve mean work. This is a substantive objective choice for review. [Predeclared contrasts](continual_adaptation.md)

### Independent evidence separates timing and numerical matching

With uniformly shared risk, the monitor earned less than reset. At the same mean risk with strong heterogeneity the point estimate changed sign, and the adjusted difference remained above one point even with resampled discoveries. Same-risk decisions met equivalence. The numerical state needed matching. These results support a distinction between the value of an operating decision and that of a device-specific record. They do not establish a learned probabilistic representation or repeated improvement.

Two limitations could overturn a deployment recommendation. Reset avoided .42 misses per 21 even in the favorable mixture. One of five independent robust controls scored .4978, while the monitored programs ranged from .2421 to .4322. The strongest fixed controller was identified on the test bank in this descriptive comparison. Do separate development scores identify similarly strong controls on new settings? Which practical failure penalty changes the decision? [Prospective results and limitations](continual_adaptation.md)

### A useful distinction for the paper

At the same average turnover as the deployment mixture, a random decision to remember lost work. The positive term was associated mainly with differences in turnover rates between histories. An additional locally informed decision had little value within a rate. These observations support a diagnostic contribution. They do not show discovery of a general solution to continuous learning. A separate cost-sensitive attempt to repeat the decision did not outperform an irrevocable choice reliably. We recommend preserving the missed-deadline analysis alongside all work gains. [Scenarios](economic_analysis.md)

### Which comparison estimates a deployment decision?

A comparison of average programs estimates the output of one random search within an observed roster. With multiple attempts available, a user can rank candidates on a separate development bank. The ranking was more stable in fixed control than standalone adaptation. Its performance is unknown until the fresh comparison finishes. Discovery costs, ranking costs and the additional engineering of the monitor will remain separate.

## Is eliminating identification the right comparison?

A previous angular estimate beat a peer record by 37 points at a shortened release time. Against current feedback its advantage was uncertain, including on clean devices. Even with exact angular correction, deleting all preparation caused losses. The same physical actions may serve acquisition and positioning at once. A useful next control would cross initial posture with rotor orientation and measure the direction of first contact. Does faster first reward matter if uninterrupted work arrives later? [Mechanism experiment](startup_memory.md)

## Does the baseline depend on what can be afforded?

Under equal five-candidate screening, a fixed motor beat both adaptive groups in twelve prospective tests. A comparison of random single programs favored adaptation on average in the widest risk mixture. The reversal depends on one discovery. Even re-ranking on new development resamples cannot establish its probability of recurring. Repeated independent pools and matched horizons carry more weight than tighter intervals on this roster. Should the main paper report both an expectation over a single discovery and a prospective selection policy, including the cost of screening? [Independent ranking result](economic_analysis.md)

## Is repeated context an alternative explanation for learning?

Changing only the initial rotor angle reversed the effect of preparation in more than two thirds of the balanced four-angle sets. Choosing with angle alone improved the development estimate by 1.59 points over a single timing. The physical grid deliberately excludes starts incompatible with any other configuration in its block. Repeated-start benefits may not survive ordinary resets. A repeatability study should condition on the same initial calibration and measure how much later experience adds, including failures while exploring. [Grid evidence](startup_memory.md)

## What is the right donor?

The new learner reconstructs task work from the normal velocity sensor and keeps an outcome history after calibration. An unrelated history erased its advantage on tight repeats. This donor changed both the robot and the setup. The next experiment varies those matches independently. The donor with the same setup and different device is especially important for any claim of device-specific learning. The method also depends on a large fixed development table. Should the paper report it as an engineered positive control for what later learning could achieve, alongside whatever independent agents discover? [Methods and limits](continual_adaptation.md) · [Precedents](literature_review.md)

## What if the device match is unresolved?

The crossed evaluation makes a setup match independent of a device match. With a one-point equivalence margin the planned precision could still be insufficient. A null difference cannot establish that devices are interchangeable. Any claim needs to identify which donor was used, what stayed fixed and how much benefit already came from offline samples. [Analysis lock](continual_adaptation.md)

## What should be held constant in a memory control?

Preserving the overall number of each decision left an apparent 5.84-point benefit on independent starts where later updating was worth about zero. Preserving counts within the initial recommendation nearly removed it. A fair control needs to preserve usable offline information as well as action counts. Repeated starts still showed a positive residual. Can a solver independently discover a way to exploit this recurrence, and would it work on genuinely different configurations? [Control analysis](continual_adaptation.md)

## Which feature is shared by two useful histories?

An independent history on the same layout and device performed within the one-point equivalence band of the recipient's own. Layout match helped by 3.00 points, and device match on a fixed layout helped by 1.14 points. Both refer to tight recurrence. The second result allows effects below one point. Two plausible explanations are different physical responses to an identical launch and different residual errors in mapping a measured initial pose to a useful record. Varying actuation strength independently of encoder offset on fresh data can distinguish parts of these accounts.

A separate development screen found +.52 points for full accumulation over one observation per choice in each context. The minimum required was one point. Should a future autonomous search aim first to discover which observations to keep separately, or to refine each estimate? Repeated starts and a directly recoverable task score are important assumptions. [Results and limitations](continual_adaptation.md)

## Interpreting a physical match after calibration

The new comparison changes only one shared physical quantity at a time. If matching the gain helps while matching the bias is practically equivalent, one interpretation would be that local launch values depend on mechanical response. The first support could also have measured systematic properties of the actuator. Substituting the true fixed encoder correction in a separate diagnostic checks whether the physical effect remains. Its persistence would not imply that the program explicitly represented gain. The activation criterion for a new development screen uses measured histories only. [Design](continual_adaptation.md) · [Transfer criteria](transfer_followup.md)

## Distinguishing context from device information

The [new crossed replication](continual_adaptation.md) supports a recurring-start benefit from continuing to update one engineered policy. The main matched-response advantage was .00937 with a simultaneous interval spanning .01. An encoder-only donor change was practically negligible after holding the recipient's calibration fixed. Both alternatives change actions frequently. We therefore separate the value of local experience from matching any one physical quantity. The failure to meet the target gate is inconclusive about the actual value of transfer. The underlying quantity has a positive estimated effect on source work.

**Review question.** Would independent synthesis of a controller that beats its own frozen record but loses to a separately selected fixed motor justify a learning claim? We would report the causal intervention and the deployment comparison separately. In a task deliberately chosen around a successful engineering demonstration, an independent success could establish capacity. The prevalence of useful structure in natural tasks would remain unknown. [Literature](literature_review.md) · [Target closure](transfer_followup.md)

## When the history learned during a change becomes a liability

[Matched trajectories](continual_adaptation.md) isolate a threat to the interpretation of updating. Relative to holding only the initial calibration, continuing to update improved work by .02298 over the full sequence. Relative to an equally experienced history from an unchanged version of the robot, the net effect was −.00055 [−.00272, .00170]. The small gain during the change was followed by a loss on return. The two contrasts answer different questions. A record of useful launches can remain valuable on average without tracking the changed actuator effectively.

The screen found no basis to scale any of the three rules. More aggressive forgetting also reduced work on unchanged devices. We will evaluate the proposed autonomous discovery cohort against its own frozen record, a strong fixed alternative and the same program on independent starts. A review question is whether absolute gain after the first measurement, benefit on repeated starts and recovery of prior performance on return should be reported as three distinct capabilities. We think they should.

## Critical qualification to the return result

The return deficit could be misread as damage to a useful internal record. A [separate decomposition on the same trajectories](continual_adaptation.md) compared the actual record with one saved before the change. Their difference on return was −.00089 [−.00514, .00330]. The loss relative to uninterrupted practice was already −.00609 [−.01025, −.00216] when the intervening updates were omitted. This is evidence for the opportunity cost of practice on the original device. Evidence that intervening learning itself damaged the record is weak.

For the paper, report the restoration control alongside any forgetting terminology. The timing of the saved snapshot is privileged. The same arithmetic audit revealed one trajectory-level discrepancy under different summation. All six exact-count tie priorities preserved the direction and approximate size of the contrasts. An independent robot and independent learner would add more information than further reanalysis of this one development set.

## A success-dependent cost of evaluating a candidate

In the [development accounting pilot](hl_scaling.md) two nearly equal tongs command ceilings supported 708 and 1,170 proposals. The latter path benefited from early success and still tied its incumbent on 58.8% of scored proposals. An apparent difference in search efficiency could reflect the cost of trying a candidate, the motor's quality at the start, the chance of finding a valid perturbation and the informativeness of the development criterion. We will report these jointly with the original comparisons. Changing the ceiling after observing outcomes would compromise the experiment.

The proposed recurrent-start analysis passed independent reconstruction of timing and probe work for five pilot programs and two arithmetic unit tests at 32 and 64 physical pairs. These tests reconciled 2.6 million resampled integer sums on synthetic arrays. They do not add robot performance evidence.

## Is the first job after a return special?

Two comparisons address different questions. Comparing with an uninterrupted simulation asks whether the change put the learner behind. Restoring the record asks whether intervening experience harmed the information already available. For the latter comparison the first job after the return has no opportunity for relearning. The paired estimate was +0.40 percentage points [−0.40, +1.32]. Both live and restored histories beat erasing all records on this first job. These results concern a single engineered controller. Does the same distinction hold for independently synthesized programs whose observations only partially reveal reward? [Measurements](continual_adaptation.md) · [Closest precedents](literature_review.md)

## How much does the sampled device mix matter?

The same frozen standalone tongs program lost six successes after reset in the first early hold and none in the next. The later pilot had no device in the negative tail associated with the original losses. The contrast could reflect sampling variability, an asymmetric physical limit, or both. We will investigate the sign and timing mechanism in development and preserve the independent test across other discoveries. Whole-start success dropped under continuous lag even with matched memory. An outage that exposes a useful old record in one program can simply disable another. What physical frequency and severity would justify this as a deployment claim? [Protocol, uncertainty and decision](modular_adaptation.md)

## Can one observation explain an apparent need for memory?

A large effect can be genuine and narrow. A signed actuator error with a stale reading at a calibration decision caused the same failures as a longer interruption. Restoring that reading reproduced normal command paths in all tested cases. This establishes the mechanism on a specific controller and grid, without demonstrating how often an independent program will have the same dependency. A more practical competitor should wait for a credible measurement and pay for that delay. [Readout intervention](modular_adaptation.md)

## Two practical controls changed the interpretation

A retained record could spare a tongs controller the cost of a missing measurement. Waiting one command at the right time did equally well on a short interruption. Longer outages made this substitution unreliable. A generic rule that reused the previous command could keep the hand moving while pausing the control logic. This calls for a physical comparison of different hold commands. [Evidence](modular_adaptation.md)

In numerical search, the same proportion of jobs could finish successfully in clipped simulation and still merit a different verdict because of the submitted commands. A single unsuccessful branch cannot establish a general advantage of structural reasoning. We will retain the prespecified zero and show results with earlier submissions available as alternatives. Are action validity failures part of algorithm discovery reliability, or should a second benchmark fix an external safety layer across all methods? [Decision and measurement commitment](hl_scaling.md)

### Did retained state beat a physically appropriate wait?

On a single tongs policy a no-support position hold achieved 20/20 under the same 18 missing readings where repeating a prior command gave 0/20. Retention also gave 20/20. The difference between two ways to wait is large enough to change the interpretation of a reset contrast. Exact repeated readings are an idealized cue. Review should consider how to price reliable sensing, how often a support counts as saleable work and whether a fixed startup delay is sufficient. [Kinematic evidence](modular_adaptation.md)

### Should the baseline know an upper bound on a startup fault?

When output jitter obscured repeated readings, an exact duplicate check did nothing. A 25-tick delay knowing the maximum interruption duration and a less sensitive sensor test both reached the retained success count on 16 negative-offset jobs. With positive offsets retention beat the wrong record while cold execution succeeded on every job. Distinguish a useful prior from protection against an especially poor donor. The broader locked comparison will indicate whether other programs need the same diagnostic. [Evidence](modular_adaptation.md)

The crossed resource study also faces a resolution limit. The six-block alternative cannot pass its family criterion even with unanimous signs. Prefer preserving nine complete blocks or reporting any reduced design explicitly as descriptive. [Analysis](hl_scaling.md)

### Which denominator reflects deployment value?

At fixed measured success and 50 further jobs, the direction of the command-efficiency comparison changes between 25% and 50% assumed interruption rates. The key unknowns are fault prevalence, credit for support and time to physical drift. The test deliberately used severe actuator offsets. Evidence of useful calibration under repeated faults is compatible with a deployment recommendation to wait instead. [Economic analysis](economic_analysis.md)

A separate [support-validity audit](hl_scaling.md) is fixed before interpreting the scaling panels. Observed readout validity alone need not imply a legitimate record. The original headline estimand remains frozen.

### Did numerical search receive a meaningful opportunity?

A matched ceiling can lead to no search when there are no admissible constants. The final tongs module had exactly this property at the early branch point. The fixed procedure includes this case and an earlier invalid-action branch. A favorable result for open search would require a separate interpretation from an equal-budget comparison over tunable parameterizations. The [search report](hl_scaling.md) also outlines a functional check of longer memory. It asks whether the same most recent readings erase the effect of an earlier history. Both action dependence and state dependence can occur without improved performance.

### Can a controlled replay manufacture an apparent learning effect?

Yes, on the five final standalone tongs programs the first support changed subsequent commands above the specified threshold on 0/120 natural comparisons and 120/120 comparisons when the latest sensor stream was fixed. A residual correction that changes the observations it expects can produce this reversal. The stronger claim that the program learned something useful requires a physical execution and an operational alternative. All ten final Spin programs retained the exact first record on the tested stationary starts. This is strong evidence for one-shot calibration in that cohort only.

The [program and sensor interventions](hl_scaling.md) prompted a new exploratory study of an unannounced remount. Should an inherited motor be evaluated first on changing dynamics if the nominal task permits one-shot calibration? The test introduces a shift absent from discovery. Its value lies in identifying a deployment limit, with a separately trained nonstationary group needed for a fair learning claim.

## Calibration lifetime

A real intervention on the actuator setting resolves an ambiguity left by replay. A frozen value and a successful new estimate can coincide on stationary devices. All five tongs modules held their first setting after the intervention. All five standalone programs changed their record and recovered near-perfect calibration, yet clearing memory was equally effective at completing the task. These are development results. A stationary comparison on matched starts will help measure how much of the penalty is specific to a change. Should the next discovery contract require programs to handle unannounced changes, and what evidence would justify carrying a record when cold feedback already works? [Data and limitations](continual_adaptation.md)

## Two different questions about deployment risk

The [matched history design](continual_adaptation.md) changes only the physical setting used for a prior support job. It will identify the causal effect of that history in the frozen programs, conditional on fixed discovery paths. The separate [record risk calculation](economic_analysis.md) considers what a blind service could expect when the record may have come from an unrelated device. It will use aggregate cells from the sensor comparison. The two studies have different timings and must not be pooled. A result for the second question may be dominated by the unknown frequency of rare incidents.

## What can the time audit support?

A late evaluation could simply repeat the first solution. The [hour-budget audit](hl_scaling.md) found later controller submissions on every path and first appearances of new experiment scripts into the final quarter on all twenty paths. Yet only four tongs discoveries submitted previously unseen controller syntax in that quarter, compared with all ten Spin attempts. The gap in service time was also large. Motor difficulty, simulation time, harness overhead and the controller search itself can all contribute. The relevant follow-up is to vary offered interactions at a fixed advertised time within a task. For any scaling claim, ask whether late work improved retained performance beyond its effect on cold control.

## Could invalid continuation explain an apparent scaling advantage?

The [Spin numerical control](hl_scaling.md) had 20 trajectories. Two stopped when an incumbent failed on later development conditions. Their unused time cannot be recovered by the published primary rule. Compare the all-attempt results against the committed last-valid and first-minute conventions. Keep the failure mechanism separate from the benefit of memory and distinguish a new source file from a different physical action sequence.

## Was the numerical comparator fragile?

A very small excess over a public action limit turned two otherwise viable Spin alternatives into failed submissions. A supervisor's diagnostic projection improved credited performance by 28 and 41 points on the respective development settings, yet neither protected version surpassed the original one-minute controller. Conditional on these failures, the strongest alternative explanation for an apparent advantage of program revision is a brittle search protocol. [The next comparison](hl_scaling.md) preserves the failed charges and asks whether the remaining allowance can improve on a valid fallback. It does not alter any existing comparison.

## Spin budget interpretation

An hour-long standalone program scored .9803 on average after support and .9746 on reset. All five paths crossed .80 by the 15-minute checkpoint. Most of the discovery gain persisted on reset. The numerical alternative failed dramatically on two inherited-motor paths, for different reasons. The top priority for interpreting this [comparison](hl_scaling.md) is to vary command and time ceilings independently and examine safeguards against regression. A model-level scaling law is unsupported.

## Robustness or learning?

Six of eight hour-budget controllers could start without a record on at least 254 of 256 trials in a deliberately severe early interruption. Two were highly vulnerable, with just 8 and 40 successes, and had perfect performance after healthy support. Those two dominate the pooled contrast. Device-pair intervals exclude zero for all three primary comparisons. Incorporating discovery variability includes zero. Compare a fixed pause, a monitor for repeated readings and pilot-only selection of a cold policy on new devices. A saved calibration may insure against a failure of current feedback. Evidence for a second update requires a separate comparison with a frozen first calibration. [Counts and mechanism](modular_adaptation.md)

## Independent review of the public evidence

A fresh coding-agent reviewer used only the public dashboard and aggregate tables. The review found no material arithmetic conflict in the inspected estimates. It did flag a reporting ambiguity. The 256-device historical startup study estimates an early share after support, whereas the 128-device short-job comparison charges every action in 50 successive jobs from a different set of controllers. The status table now separates them.

The reviewer judged stationary one-shot calibration credible, and the evidence for useful updating more limited. Continued improvement beyond a first record on recurring layouts still comes from a researcher design. The review recommends independent discovery on recurring starts, full fixed-controller comparisons and a one-credit-per-context control before claiming repeated refinement. It also recommends the resource comparison only if nine blocks and full audits are feasible. Solver isolation, raw trajectories and bibliography were outside that review. The formal twelve-hour decision is still pending.

## A wait incurs its own risk

Fixed waiting cost three healthy jobs in 64 development starts. A detector recovered those three on healthy readings, though both waits lost six interrupted starts in 128, all on one program. Five of eight unmodified controllers achieved every development job cold. Does a development-selected program avoid the need for a reliable device record? The prescribed comparison uses 256 independent devices and preserves the mean across all eight controllers. [Development and prospective test](modular_adaptation.md)

## Can successful one-shot calibration be a deployment hazard?

In the [paired history study](continual_adaptation.md), changing the earlier setting alone caused 915 failures in the modular cohort after five new jobs. The three simultaneous lower limits for persistence and the difference between roles all exceeded 63 points. With no saved state, the modules succeeded on all but one readout. Standalone programs refreshed their records and also operated near ceiling without a refresh. Studying the prior in matched conditions rules out a simple difference in current-task difficulty. The relative role of inheritance and development exposure remains open. A useful next test of retention must compete with recalibrating during execution.

## Control success converged and memory behavior differed

On 320 unseen tongs devices, the [two hour-budget cohorts](hl_scaling.md) both reached nearly 100% success after one support. Standalone agents did almost as well with unrelated records, whereas modules lost 75.31 percentage points. A program can change every first action in response to memory without improving the success rate. Better motor discovery removed much of the original short-budget competence deficit. Success by a long deadline can obscure improvements in speed. Study full completion curves before proposing a shorter test. A causal claim about inheritance would require more control over the choice of estimator and motor.

All twenty paths are also frozen for an independent comparison of fixed-structure selection using a validation reserve. At least two mechanisms can make an optimizer look weak. A program can fail a safety check or remain valid while losing useful behavior. Neither warrants retroactively changing the primary comparator.

## The practical baseline depends on who can afford selection

**Choosing a different program erased the measured need for a stored calibration during two tongs outages.** On 256 new devices, retention beat ordinary reset by 26.95 points [25.77, 28.06]. A cold motor selected on eight separate development devices completed all 1,024 interrupted jobs. Its own retained version did too. [Study and limitations](modular_adaptation.md) · [All eight discoveries](../figures/x24_pause.png)

A record can be valuable to an owner of one fixed program and dispensable to an operator who could compare several programs in advance. The second decision benefits from selection on a development fault model. It may fail under a different timing distribution. The next comparison retains the chosen program as an explicit test of that extrapolation. Should practical deployment be represented by one discovery with a calibration budget, or by a larger discovery portfolio selected before installation?

### Update after the midpoint

The Spin benefit at 50 actions generalized across ten adaptive searches. The abrupt switch at a particular preparation length did not. A cold comparator that failed nowhere on two tongs schedules failed everywhere under one longer pilot schedule. The strongest challenges now are deadline-specific fixed programs and paid waiting under longer interruptions.

### Which alternative must an adaptive discovery beat?

We will distinguish discovery of a capable motor from effective reuse of a record. The new tongs numerical comparison shows that five standalone searches can produce a strong hour endpoint with **no net improvement at all** over resetting between jobs. Last available and validation-reserved numeric controls both failed every retained start in those five paths. The comparison is meaningful only for these fixed early structures, numerical search and scoring choices.

A deadline specialist is the strongest immediate objection to the 50-action Spin conclusion. A matched objective study is locked conditionally on time. Its search budget differs from the hour study, so report it as a separate test. On tongs we now report distribution-free sensitivity to outcomes being identical across the small development sample. An eight-device point interval at one leaves a conservative lower endpoint of only .031. Keep the larger panel masked until independent verification.

### Independent bank check

The audit compared 135 declared start ranges attached to evaluation, development or verification banks. All 32 blind ranges were disjoint from every other declared range in that inventory. For the 31 completed blind draw jobs, the audit checked the draw receipts and extracted 150,272 distinct reserved reset and layout-center identifiers, each inside its assigned range. The live interruption panel contributed only its range. No outcome file was opened by this audit. This result covers registered banks with a machine-readable range, including intended reuse of an existing draw within a paired comparison. Unique identifiers cannot guarantee different physical states or independent discovery, and some reserved starts may never be executed.

### What part of the motor was missing?

A complete failure of numerical search on tongs concealed partial closure in 71 jobs. More than four fifths of the 252 elevations under that choice occurred without a single pinch. The [stage counts](hl_scaling.md) show why scoring height as independent evidence of grasp would be questionable. With a competent inherited motor, a better test of improvement may be whether a policy can repeat a closure through the full three-cycle sequence. The present evidence is descriptive. A new development comparison would need to hold the underlying policy class and simulation budget fixed.

### A failure can occur after the grasp

Of 29 failures in a prespecified 112-trial subset, 15 nevertheless met a sustained two-digit grasp proxy. No failure reached three closures. All 83 successes involved sustained multi-digit contact and elevation, but the maximum measured contact overlap in successful trials exceeded 8 mm. The [physical check](modular_adaptation.md) supports a manipulation interpretation within simulation and motivates checking sensitivity to compliant contact. No claim about real hands follows from official completion.

## Sensitivity to the control horizon and the physics model

On the new Spin development panel the 100-action assignment improves short-job means, but the standalone advantage reversed in the second batch. Altering the assignment also more than doubled the number of development resets across equal-budget groups. We can identify the effect of the whole discovery contract. Attributing it to reasoning about urgency alone would require controlling exposure to starts.

The tongs physical audit shows that overlap can fall considerably while every observed job still succeeds. A changed collision response affects several contacts at once. Program-level failures under a slower response justify reporting physical interventions separately from clean nominal performance. The larger panel will condition on the original eight discoveries, with D4 as a separate reference. An important reviewer question is which physical calibration evidence would be necessary before extrapolating to a real hand.

## Two different claims about waiting and remembering

For the selected motor, a one-frame difference reversed a previously perfect cold result. Exact action-sequence matches under both removal and repair make measurement timing a plausible mechanism. The second program showed a different critical time. Both depend on the same historical motor. Confirmation is over independent devices and starts, with no population estimate of the frequency of this behavior.

For the fixed eight-program mixture the average benefit of an informed pause came from two standalone failures. Its bootstrap interval and bounded sensitivity interval lead to different conclusions about a five-point advantage. Report both. The cost comparison depends on whether support counts toward production, the frequency of faults and knowledge of their maximum duration. Treat this as a case study of a competing explanation for apparent memory value. The next mechanistic question is whether the right reading from the wrong device also suffices.

## Error structure and selection pressure

The mixed-sign pilot supplies a strong rival to a broad calibration claim. The common offset discovery distribution is highly structured, and the new pattern creates a different identification problem despite equal nominal error norms. The pilot includes only four independent pairs. A fair next comparison includes all programs and the per-axis estimator with the same measured support. It must also allow that a different training distribution could yield different algorithms.

The continuation result is conditional on three failed numerical searches. The independent data support loss relative to both early files and simply guarding the stopped file. Distinguish failure of observed motor behavior from failure to store a useful physical estimate. These cases do not establish structural search as universally preferable. The workload projection similarly concerns action use at specified frequencies, with a matched-quality crossover only in the identified case.

### Is a matching record economically useful?

The [independent return experiment](continual_adaptation.md) supports a narrower reading of the earlier discovery. The short standalone group kept a familiarity advantage over a different history but gained just 1.15 points on return over reset [−1.46, 3.61]. A two-job reset was materially preferable on average. The short modular group lacked both effects. All attempts entered the study. Only one of four groups passed both additional ten-block sign checks. Prefer the full workload and show sensitivity to the discovery unit.

The [device and timing experiment](modular_adaptation.md) supports a complementary explanation for a large apparent retention advantage. A single old encoder observation at a particular decision restored most success. Hand contact was common even among failures. The experiment supports an information bottleneck at a particular time for two selected mechanisms. It leaves open how often independent solvers find those mechanisms and whether the result survives physically different contact models.

### Does contact geometry undermine the motor result?

The [physical intervention](modular_adaptation.md) weakened the strongest version of this concern. Completion for the eight hour-long discoveries remained 98.44% when mean peak overlap fell by 62%. The slowest response exposed real differences within the roster, particularly in producing three closures. Overlap varied together with other forces, and even the fastest model still permits overlap. Hardware safety remains unresolved. In the early-command pilot the most interesting contrast favored replacing live commands with unavailable reference commands. A larger paired study will test both signs. Should the paper present the contact evidence as a simulator robustness check or require calibration against measured materials first?

### How short can a calibration be?

The [pilot](modular_adaptation.md) found a large effect from allowing separate estimates on different actuators. The strongest probe was also selected for high development success. A realistic assessment has to count the 350-command support as an alternative use of time, test the selected probe independently and check the cost of a cold probe with no correction. A plateau in completion can conceal value in latency, while faster production can hide a large startup cost.

### Can the loss be blamed on how a later motor reads its history?

In the stronger of two [diagnostic cases](hl_scaling.md), swapping the reader while preserving its record reproduced every tested command. A single stored field had also become constant across devices. Restoring the legacy record gave a large improvement with the current reader. The fixed-panel audit localized large early losses while showing later recoveries. The original small contests often selected gains tied closely to their physical device. This is evidence of a specific mechanism for losing calibration even with a competent inherited motor. It does not identify the typical rate of such a failure. A reviewer should ask for independent optimizers before accepting claims about which numerical strategy performs best.

### A strong classical alternative to persistent calibration

In the [nominal-response study](modular_adaptation.md) the launch is unusually repeatable. A local model at one nominal layout carries information about the actual device response across all observed layouts. Under exact sensing the clean early response can identify a calibration vector after just one step. The same sensitivity to small commanded changes amplifies measurement noise. We should test the incremental value of a previous record over both early and later measurements. Any claim that this calibration requires persistent learning must address this alternative.

### Deadline replication and the interpretation of learning

The planned 60-search experiment strengthens the claim that a frozen executable program can gain work by updating beyond the first job. The most defensible statement is about recent information. Neither role clearly beat five-job clearing. From-scratch work improved over reset in every short-contract block, yet the independently selected standalone controller gained just .45 points. Its own reset already reached .5976. A controller chosen to maximize work may have very little need for persistent calibration. The conditional device interval would have supported the comparison with independent fixed feedback, whereas accounting for search variability leaves it unresolved. Preserve the distinction between a good deployment artifact and a reliable discovery process. [Primary results](continual_adaptation.md) · [Selection](hl_scaling.md)

### Reversal of a small pilot

Substituting a nominal tongs command sequence appeared to help one role under slow finger contacts in development. On the independent cohort both the success difference and the time difference favored live control. One standalone program went the other way. Physical contacts in the slower setting frequently overlap by more than a centimeter. The claim is limited to an evaluator intervention in a simulator. The sensitivity to the uncertainty method and to the discovery roster merits more weight than the threshold crossing on its own. [Paired investigation](modular_adaptation.md)

### Price a replacement measurement

The same observation acquired in an earlier layout or at the beginning of a new job gave identical corrections on 36 initializations in a highly repeatable model. Exchanging records with other devices strongly reduced success. Prior information already obtainable in 20 ms may have little economic value despite its causal importance. The exact identity check is stronger than matching success rates. Test more heterogeneous offsets and modest uncertainty in the nominal actuator response before attributing this behavior to all contact-rich tasks. [Methods and caveats](modular_adaptation.md)

### December 31 · The disturbance model matters

The new matched-sign test strengthens the competence claim in the original tongs distribution and qualifies its scope. The absolute offset did not change. Altering error correlation cost over 60 points on eight fixed discoveries, while a classical estimate with one coordinate per target worked much better than its scalar control. This motivates testing whether the observations contain usable information that the stored record omits. A comparison between a newly synthesized motor and D4 alone cannot establish that causal mechanism. The cleanest next tests hold the motor constant.

On short Spin jobs, the cost of an erasure and the gain on subsequent jobs nearly canceled. Results against a single frozen measurement or a free parallel trajectory do not establish the operational value of an indefinitely growing history. The [age analysis](continual_adaptation.md) is exploratory, with multiple pointwise comparisons. The contact audit in [tongs](modular_adaptation.md) also warns that an early command response could precede any tool contact.

### December 31 · The price of a recent estimate

D4 with a previous calibration and the same motor with a fresh measurement both completed 447/512 jobs. A record from another device completed only 98. With equal observed success counts the timing comparison becomes informative, but the number of repeated jobs needed to amortize the measurement depends on the physical setup. A fair alternative may require fewer than 32 actions. The results concern classical calibration on an inherited controller. We cannot attribute them to an autonomously discovered learning rule. [Paired analysis](modular_adaptation.md)

### Evidence about the control comparison

One measurement at startup can match a retained measurement when the hand starts in a repeatable pose. In the independent-offset study the action streams agreed on all 256 timing-matched starts. With no extra charges the estimated advantage of retention over a fresh one-command measurement was 3.91 commands per job [−8.25, 18.73]. A large exchange loss is insufficient for a commercial case. The open question is whether uncertain dynamics create information worth collecting across jobs when informed feedback is also allowed. Compare the costs of collecting the measurement, inferring response and waiting. Keep D4 engineering diagnostics separate from the original eight synthesized programs.

### What did the update algorithm observe?

If a fresh controller writes a good record on its own trajectory, will it write the same record while another copy acts? The observational intervention reduced performance in the standalone pilot. The result is compatible with reliance on an assumed action history, a feedback loop that amplifies measurement errors, or dependence on a specific early motion. A trajectory intervention that restores a brief portion of the observer's own commands could distinguish some of these explanations. The result cannot establish that observing another robot is intrinsically insufficient. These programs were discovered under a different contract. The new replication keeps their code fixed and conditions on that contract.
