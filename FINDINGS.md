# Scientific findings

## [Dexterous manipulation frontier](reports/dex11_overview.md)

A software reach limit explained ten failed insertions when we withheld the left arm. Widening it restored all ten. The tray barely moved and the one-arm variant still violated the assigned hand roles. Holding finger control fixed, the two angle rules each passed 24/36 development trials. A simple blend reached 32/36. The remaining 11.1-point gap to an informed reference fell below the 15-point threshold for investing in memory. Choosing a mouse controller with true mass gained 2.8 points over the best pooled fixed alternative [−5.6, 11.1]. The heavy setting defeated every attempted carry, even with parameter information. [Watering](reports/dex11_watering.md) · [Assembly](reports/dex11_assembly.md) · [Camera](reports/dex11_photography.md) · [Mouse](reports/dex11_mouse.md)


## X24 final review

A damaging memory exchange can coexist with no advantage over fresh calibration. Long-budget tongs discovery also produced high success with reset. Under changing Spin dynamics, improvement over a frozen first estimate was larger than improvement over reset. [Evidence and alternative explanations](reports/scientific_review.md).

## Within-episode feedback already explains part of the apparent difficulty

On tongs, masking two readings retained all 64 lifts yet lost 40 third pinches. On Spin, a strong robust alternative tolerated large additive offsets. These development controls motivate a more demanding test of persistent adaptation. [Mechanism](reports/modular_adaptation.md) · [Novelty assessment](reports/literature_review.md)

A [factorial comparison](figures/x24_height.png) traced much of the D4 replay failure to changing table height. This quantity is resampled each episode. A controller that learns just the device offset still has to solve the within-episode sensing problem.

The first module on tongs succeeded 11/12 with correct memory and 11/12 with reset, falling to 5/12 with exchanged memory. This pilot is an example of why a swap contrast alone is insufficient. The [noisy screen](reports/continual_adaptation.md) also separates estimation accuracy from control performance.

The [independent startup test](reports/startup_memory.md) located 84.3% of the net gain in the first 100 actions. The chance of at least one event by 100 barely changed. The chance of sustaining 20 events by then rose from 40.5% to 60.4%. One of five programs and 24.6% of device means lost over the full horizon. An improved calibration motion removed large errors in a [separate nominal diagnostic](reports/continual_adaptation.md).

An exploratory intervention suggests calibration can have a second function as physical preparation for the motor. For one policy the loss persisted despite perfect corrected observations. Calibrating history can also hurt after a reversal. The recency baseline scored .026 when an old condition returned while the first frozen estimate scored .932 that instant. The most recent calibration alone was competitive with the more complex rule on average.

The [movement control](reports/startup_memory.md) explains one adverse result. Matching wait time gives a 46.96-step movement advantage. The practical rescue over running immediately is 12.48 steps. Neither establishes an advantage over cold operation.

An [operational swap test](figures/x24_comparators.png) reversed the practical conclusion under changing dynamics. Retaining an obsolete calibration still hurt less than using another device's calibration. Starting cold was better than both in each of six programs.

A program can [recover on return](tables/x24_renewal_event.csv) by never having updated. The original six averaged .204 at a remount and .889 at return. Updating in response to observed failure improved intermediate work but created a second exposure to loss. Measure both transitions.

Better numerical estimation did not ensure better manipulation in the [24-device tongs check](figures/x24_calibration.png). Small action differences caused changes in both directions. The initially promising second-support result did not repeat.

[Repeated execution](tables/x24_precision.csv) matched exactly. Slightly different commands still produced divergent outcomes. Quantizing the command eliminated most differences at the smallest perturbation scale, while changing the reference outcome itself on 20 of 96 starts across the two programs.

**Swap advantage can coexist with harm.** The prospective remount study showed both effects with familywise uncertainty control. Choosing when to restart helped against a matched peer schedule, yet ordinary reset performed better. [Evidence and limitations](reports/continual_adaptation.md)

The first longer searches reached high reset performance by minute 15. The standalone tongs search even succeeded on every development start after swapping memory. This raises a ceiling concern for absolute gains. [Development curves](reports/hl_scaling.md)

Live observations can substitute for a stored estimate. [Targeted suppression](reports/modular_adaptation.md) revealed a large conditional memory benefit, while the intact program recovered from an exchanged record within an episode. This artificial diagnostic leaves real-world failure prevalence unresolved.

One five-minute fixed Spin comparator exceeded the search cap. Comparisons involving its average are provisional. This does not change the primary evidence of a sign reversal between device specificity and incremental value. [Audit scope](reports/economic_analysis.md)

Useful early knowledge did not protect one standalone tongs controller against sustained delay. Its retained and reset variants both succeeded on 7/16 trials at 40 ms. A separate modular discovery reached 16/16 in both conditions. The difference is descriptive and based on one program of each type. [Complete table](reports/modular_adaptation.md)

A single restart can hurt when a shift reverses. On new development devices both tested Spin motors lost work in every one of 16 device pairs on a 100-action disturbance. Directly checking sensor continuity helped with abrupt changes, but had little effect under gradual drift.

The strongest abrupt correction depended on the second sensor channel. Giving velocity readings the corresponding rate error removed most of the gain. Accumulating small discrepancies was unsafe even under unchanged settings in simulation. These results apply to researchers' controls and two selected motors.

**What changed with experience?** The 15 new Spin learners improved most through cold-start control. Two-stage modules improved the shifted cold motor by .685 but added only .011 from keeping a record. On all 11,520 paired final readouts, freezing after one produced the same action sequence as continued updating.

The strength distribution matters beyond its range. When switching between three discrete strengths, periodic retries helped. Replacing the same range by a continuous distribution removed the gain. This finding is conditional on two selected motors and a 50-step work window.

In the selected standalone motor, actuator variation or a noisy encoder delayed usable calibration from the opening steps to a fixed fallback. Its record was identical after 66 and 500 actions on every one of the 64 new devices across four settings.

The stationary Spin study and a one-program support-length intervention show two different reasons an update can be misleading. A persistent record can remain unchanged after the first support. A short support can also end before a controller writes its record. We will measure record changes, effects on future actions and work separately.

Completed work and information available when selecting a program differ. In 13 of 40 searches more than half of first-minute commands completed after the selected submission for that minute. [Timing audit](reports/hl_scaling.md)

Keeping records improved short-horizon work over restarting cold, but clearing every five jobs gave similar average scores. A missed deadline can also leave a stale record in place. [Evidence and failure counts](reports/continual_adaptation.md)

Extending a job by 40 actions helped two selected controllers repair their records after a remount. A precisely timed cold calibration remained competitive. One separate numerical search gained little over its own unchanged five-minute starting point. [Timing](reports/startup_memory.md) · [Search controls](reports/hl_scaling.md)

A D4 module can succeed under shifted conditions without retaining any prior record. On 128 devices the exchange gap was entirely explained by harm from the wrong record. Only three of five standalone programs changed actions between one and ten supports, despite four updating their stored state. [Evidence](reports/modular_adaptation.md)

A single memorized mistake persisted for ten jobs in many stationary programs. Changing-development programs recovered most of their undisturbed score. Clearing once was at least as effective on group point estimates. The experiment identifies recovery from corruption and leaves the value of routine retention open. [Response curves](figures/x24_handoff.png)

Updating a stale record and starting over are different interventions. In the 50-job study both adaptive families beat the first, while their gains over reset were uncertain. Early gains coexisted with later losses. [Mechanism](reports/startup_memory.md)

At 100 actions per job, correct memory improved average work against reset and freezing in both adaptive roles. It also increased the mean number of missed jobs. A simple reset every five jobs had slightly higher point estimates for work. [Results and uncertainty](reports/startup_memory.md)

A controlled increase in offset distance raised record replacement but did not establish that small mismatches have a larger persistent cost. Separately, the mean short-job failure increase is imprecise across searches. A deployment decision based only on total reward misses this uncertainty. [Failure costs](reports/economic_analysis.md)

A known setpoint error can leave a physical constraint unresolved. Restoring thumb authority improved success for positive shifts, without changing lift frequency. This signal was absent for negative shifts. [Figure](figures/x24_thumb.png)

Across six hour-budget searches, final selections preceded the last simulator request by 4.0–12.8 minutes. Later trials add cost even when the selected program is unchanged. [Audit](reports/hl_scaling.md)

A guided observation change advanced the approach signal and raised the third-pinch count on positive tongs shifts. It also lost nine lifts in aggregate. The practical success gain remains uncertain. [Failure analysis](reports/modular_adaptation.md)

Vertical motion and early finger actuation each affected tongs success after matching the other. Replay requires a second simulation of the same start. It gives a testable design direction, with no deployed adaptation claim. [Figure](figures/x24_wrist.png)

An old record can produce a familiarity advantage because the intervening job failed to replace it. The matched-history effect was concentrated in unchanged records. Both groups lost work during that intervening job. [Exploratory intervals](reports/continual_adaptation.md)

The duration experiment is a conditional replication of two named programs. Independent physical variation cannot substitute for additional discoveries. The comparison includes a test of the cost of carrying state across both jobs.

Motion choice can matter when a prior estimate adds little over fresh sensing. The new guided controller gained 8.6 points over plain calibration. Saving the same type of measurement gained 0.0 points [−2.3, 2.3]. A formal equivalence test remains open. [Details](reports/modular_adaptation.md)

A large familiarity advantage can coexist with a net cost across two jobs. On two selected programs the old record survived almost every short interruption. Longer interruptions reduced both persistence and the familiarity advantage. [Independent test](reports/continual_adaptation.md)

Earlier recovery was an incomplete remedy. In a sustained change, an earlier trigger brought two five-miss streak rates down to 6.25%. Both timing choices lost work across the three development schedules. [All timing choices](tables/x24_repair_grid.csv)

The observation-based grasp choice produced 25 more completions in 336 development starts. It gained 28 at the minimum friction alone and lost three on the remaining 288 starts. A fixed motor can dominate over much of the tested range while losing on average. [Figure](figures/x24_contact.png)

A stored value changed the actions in every readout, yet its measured success benefit over remeasurement was equivalent to zero within the prespecified two points. The success loss from using a different device's reading was about 50 points. Most of that contrast reflects harm from a wrong reading. [Study](reports/modular_adaptation.md)

On 768 new paired production starts, the tongs selector gained 35 completions in the lowest friction band and lost 13 elsewhere. The overall +2.86-point estimate missed the prespecified criterion. A separate intervention restored 35 of 48 completions by changing traction during closure alone. [Results and limits](reports/modular_adaptation.md)

Ending every observed unsuccessful D4 attempt at 350 actions would save 90,350 commands on the 768 production starts, with no lost measured completions. The matched cutoff changed the throughput comparison with the prior-grasp selector. [Matched rates](figures/x24_cutoff.png)

More third pinches and more lifts can accompany fewer successful holds. By delaying ascent, third pinches increased from 110 to 112 and lifts from 112 to 122, while official completions declined from 109 to 108 across 128 new development trials. [Paired evidence](reports/modular_adaptation.md)

**Milestones can conceal failure.** In the extra-pinch study, 74 of 77 lost grasps still reached both the third pinch and the requested height. Joint timing and the sustained hold determine utility. A later ascent reduced that harm but did not meet the low-friction improvement rule.

**Replacement risk changes the utility of memory.** On 100-action jobs, the conditional value of retaining state on an unchanged device decreased as prior changes became more frequent. In the 50% replacement runs, both groups still beat a record frozen after one episode while losing more than eight points to reset. [Mechanism, limitations and individual results](reports/continual_adaptation.md)

**Action dependence exceeded useful memory.** On stable 100-action jobs, older history changed 80% and 98% of action sequences relative to a fresh one-job calibration and added only .37 and .29 points in average work. The diagnostic requires replay. Periodic clearing is directly executable. [History results](reports/continual_adaptation.md)

**The choice of reset frequency can dominate monitoring.** A short-job rule permitted to use motion signals chose the same 20 resets as the tuned calendar. Giving it the actual hazard or change event would be privileged. The next test asks whether the hazard is predictable from repeated calibrations alone.

### Knowing when to keep information

At the short deadline, a reset decision borrowed from another history performed similarly if that history had the same likelihood of future changes. Only the decision was transferred. A same-risk donor could have useless calibration values for the receiving robot. A prospective experiment separates these mechanisms. [Data](reports/continual_adaptation.md)

### Transfer the decision or the value?

Controllers at the same replacement risk could exchange a binary clearance decision with little cost. Exchanging the underlying numerical state harmed work by 8.55 points in the wide mixture. The gain over reset was only 1.42 points and did not generalize reliably over discovery resamples. This engineered intervention makes no claim about autonomous discovery or cross-task transfer. [Evidence](reports/continual_adaptation.md)

### The value of a decision depends on the cost of failure

The point estimate favors resetting once each additional miss costs more than .72 productive jobs in the wide mixture or .11 in the interior mixture. Confidence in a monetary recommendation would require actual failure charges, deployment frequencies and measured acquisition prices. [Sensitivity figure](figures/x24_penalty.png)

### Choosing a single controller may change the comparison

All 20,000 development resamples selected the same fixed controller and module when ranking by useful work. The winning standalone program changed in about a third of resamples. These are conditional on the five existing discoveries per role. [Protocol](reports/economic_analysis.md)

### Exchanging calibration can exaggerate its economic value

A 37.27-point loss under a peer record coexisted with only +.51 points [−1.66, +2.83] over a motor that could simply remeasure. The preparation motion also helped with exact correction. [Movement and timing](reports/startup_memory.md)

### Selection can change the sign of a comparison

Mean fixed feedback lost to the adaptive groups, yet the selected fixed motor won all twelve tests. Removing one matched discovery index reversed the wide-mixture result. The credible claim concerns what a development-ranking procedure found among these programs. The chance of another roster containing an equally strong program is unknown. [Evidence](reports/economic_analysis.md)

### What a faster first touch misses

Immediate launch made contact six actions earlier but more often started the rotor in the wrong direction. Posture and angle each explained roughly a quarter of the variation within the balanced grids. The remaining half cannot be assigned to one factor. [Mechanism check](reports/startup_memory.md)

### A roster of initial conditions can explain memory effects

A fixed table plus one measurement improved the original motor on independent starts. Further updates added about zero. On tight repeats, subsequent interaction gained 2.85 points and reduced missed jobs. The history is about local action outcomes and can be useful even with an unchanged physical estimate. [Details](reports/continual_adaptation.md)

### Two sources of prior information

The continuing rule has an offline table of physical development outcomes and a much smaller live history. On ordinary starts the latter almost never changed actions. A new development analysis will vary the table size while preserving the live rule. [Launch experiment](reports/continual_adaptation.md)

### The danger of shuffling actions without conditioning

On independent starts an unrestricted permutation appeared to place the updating program 5.84 points ahead. After preserving its original recommendation, the gap shrank to 0.023 points. Removing the initial table also inflated measured learning on repeated starts while reducing total work. [Attribution](reports/continual_adaptation.md)

### Which information carries between starts?

Holding the robot's first calibration fixed, an independent history from the same device and layout came within about a quarter point of the robot's own history. Layout and device each mattered. A separate development test found less than one point of further benefit from repeated refinement over recording the first result of each local choice. [Evidence](reports/continual_adaptation.md)

### Equal time buys different amounts of evidence

Across 15 extended searches the median commands available at final selection were 22.73 million on Spin and .98 million on tongs. The median number of numerically masked source structures was 24 and 11. Counts cannot identify the number of reasoning steps or independent algorithms. [Exposure table](reports/hl_scaling.md)

### 13:26 UTC · Similar rates of changed actions can hide different utility

Matching actuator response and continuing to update both changed about 22% of launch choices. Conditional on a change, their average work differences were .043 and .130 respectively. Changing only the donor's encoder offsets altered 17.6% of launches while yielding a practically negligible mean difference. These branches diagnose observed behavior. They cannot establish a general advantage for any specific timing choice. [Paired results and examples](reports/continual_adaptation.md)

### A temporary change can leave a harmful record

In a developmental comparison of identical visit histories with and without a temporary change to actuation, the benefit of collecting fresh feedback was .00491 during the change, −.00698 on return and −.00055 overall. Half-weighting old observations and clearing after large prediction errors both reduced work in stationary conditions. [Trajectory examples and control groups](reports/continual_adaptation.md) · [Figure](figures/x24_switchback.png)

### A return penalty need not mean the robot overwrote useful knowledge

The robot that resumed from its original saved record had also missed the chance to practice at the original strength. Its return work was close to the robot that had continued to learn elsewhere. The larger difference was against a robot that had practiced at the original strength throughout. [Explanation and sensitivity checks](reports/continual_adaptation.md)

### Search opportunities can depend on early success

Nearly equal tongs command ceilings funded 708 versus 1,170 new numerical attempts in a development audit. The second branch saved 781,649 commands through early success. Yet 58.8% of scored new proposals there tied the incumbent. This is a four-path accounting pilot. Performance is still masked. [Evidence](reports/hl_scaling.md)

A returning controller can still use past information even when it has fallen behind an uninterrupted reference. In the [first job after the change](reports/continual_adaptation.md), retaining experience and restoring the old record both beat complete erasure. Their difference was uncertain. This cannot establish how an independently synthesized learner will react.

A tongs program that benefited from a prior measurement during an initial packet interruption showed no such gain on a second small sample. A sustained lag still harmed its work. The offset ranges actually sampled were different under the same distribution. [Replication commitment](reports/modular_adaptation.md)

The same tongs controller initially appeared to benefit from retention and then failed to repeat that result. Holding the layout constant showed a strong dependence on the sign of the offset. Restoring one current reading was sufficient to reproduce normal sensing on every measured trajectory in the [development grid](reports/modular_adaptation.md).

The value of prior calibration depends on the response available at startup. A targeted wait reached 24/24 with a 12-update gap and 17/24 with an 18-update gap. In another study the simulator completed 34/39 jobs for a numerical update that delivered only 14 valid successes. [Tongs timing](reports/modular_adaptation.md) · [Numerical failure](reports/hl_scaling.md)

A suspended decision process can leave the wrist in motion. Holding its observed position changed mean descent from 362.0 to 6.8 mm during the same wait. A [no-support control](reports/modular_adaptation.md) recovered all 20 longer negative-offset jobs on this exploratory sample.

A prior record outperformed cold by 15 of 16 under output jitter on the negative side of a paired tongs study. On the positive side all cold jobs succeeded and a mismatched record damaged six. At both signs a fixed delay sufficed within the tested fault envelope. [Figure](figures/x24_jitter.png)

The value of a previously completed calibration depends on fault frequency. With a capable wait alternative, recovering the support cost ranged from 18 to 401 further jobs on one sign of a development study. [Scenario assumptions](reports/economic_analysis.md)

A valid one-minute program may have no constants that a restricted optimizer can edit. One long tongs branch therefore measures carrying the same program forward, with no optimization cost beyond checking eligibility. [Interpretation](reports/hl_scaling.md)

On all 240 final Spin comparisons the second support left the first record unchanged. In tongs, fixing recent sensor readings despite different commands reversed the apparent prevalence of earlier influence. [Evidence](reports/hl_scaling.md) · [Figure](figures/x24_history_input.png)

A good calibration can outlive its usefulness. After the setting changed, every tongs module kept the old value on development histories. Only 15/120 fresh starts succeeded. The record and its removal must both be tested after a change. [Study](reports/continual_adaptation.md)

A stationary test cannot distinguish a program that refuses to revise its record from one that repeatedly measures the same value. The next study changes only the prior actuator setting. [Paired design](reports/continual_adaptation.md)

Simulation requests occupied 16.8% of observed Spin time and 80.1% of tongs time on average in the twenty one-hour searches. This is one reason the [interaction and time budgets](reports/hl_scaling.md) deserve separate controls.

A matched command offer does not ensure equal exposure to useful alternatives. Testing valid new proposals accounted for 183.47 million of 256.70 million commands in the Spin numerical control. [Where the allowance went](figures/x24_num_a_exposure.png)

In two Spin continuations, limiting an illegal command at execution recovered much of the lost development credit. The one-minute program remained competitive. Both primary failures stand. [Diagnosis](reports/hl_scaling.md)

On 640 held-out Spin devices, the benefit over reset at one hour was .0057 standalone and .0029 with A4. A foreign record cost .799 and .764 versus a correct record. [Paired estimates](reports/hl_scaling.md)

A startup interruption materially changed calibration value for two of eight frozen tongs programs. Interrupted support eliminated their aggregate gain. Six programs already exceeded 99% under reset in this stress test. [Mechanism](reports/modular_adaptation.md)

A numerical branch lost working calibration despite strict local acceptance. All five hour-budget Spin modules improved their retained score while reducing their advantage over reset. [Breakdown](reports/hl_scaling.md)

A saved record can insure against a startup loss but unrelated records are costly. With an assumed 10% early interruption rate, the estimated benefit in the mixed tongs cohort vanishes at 6.15% unrelated records under independent incidents. These are scenario assumptions. [Analysis](reports/economic_analysis.md)

**Memory can retain a mistake indefinitely within the observed window.** All 640 modular histories preserved the initial calibration through five jobs after a remount. In 399 histories the module completed none of those five jobs. Resetting each time left zero such histories. [Paired study](reports/continual_adaptation.md)

**A short search concealed motor competence.** Among five hour-budget tongs searches starting from scratch, none completed a task with the one-minute file. All exceeded 95% by minute fifteen. With a motor, all already exceeded 50% in the first minute. Correct history rarely added a final success in either role. [Individual discoveries](tables/x24_scale_d_individual.csv)

**Memory can be sensitive and dispensable at once.** Three of four hour-long groups lost over 75 points when receiving a peer record. None gained one point from retaining a correct record over starting fresh. The memory increment from the first to last minute changed by −.16 points in each tongs group. [Review and limitations](reports/scientific_review.md).

**Faster control survived clearing memory.** The last half hour of standalone tongs search saved 36.43 actions per attempt with a record and 37.50 without it. At a shorter deadline most of the gains and reversals were attributable to individual searches. Avoid projecting the pooled speed advantage onto every controller.

**Mean and selected policies answer different questions.** Under two known startup interruptions, previous calibration protected a randomly drawn member of the eight-program tongs cohort on average. The selected cold version completed every interrupted job. A new failure appeared at the longer delay in a different program. Treat the result as specific to the observed interruption lengths.

### Startup benefits and their limits

**Spin records help at restart, with a setup cost.** In 15 independent hour-long searches on 128 new devices, retained minus reset over 50 actions was +34.66 points [25.54, 42.67] standalone and +26.08 [14.83, 39.81] modular. All six primary comparisons passed. A single short job could not repay discarded preparation. [Results](reports/startup_memory.md) · [Figure](figures/x24_restart.png)

A sensor held just one extra command reversed every paired outcome of the selected tongs motor on eight pilot devices. A separate intervention restored all eight by returning one current measurement.

**On tongs, a fresh hour search succeeded on 636 of 640 shifted jobs, with the same total after clearing memory.** Fixed-structure tuning from the first minute gave zero on those jobs even with validation. With an inherited motor, validation helped less once a missing file was replaced by the last available choice. [Comparison](reports/hl_scaling.md) · [Figure](figures/x24_validation.png)

**Zero tongs successes hid different motor skills.** Across 640 shifted starts the last available standalone numerical versions pinched at least once on 71 starts. Validation selected versions that never pinched. Neither completed three pinches. With the inherited motor, 78 of 99 validation failures reached height but fell short of a third pinch. [Exploratory analysis](reports/hl_scaling.md) · [Event counts](figures/x24_numeric_stages.png)

**What does one measurement carry?** In a four-pair tongs pilot, two interrupted motors completed 2/16 and 6/16 jobs. Providing a reading from earlier in the same trajectory at the decision time restored 16/16 each. Measurements from another device gave 0/16 and 4/16. Conservative bounds still include zero. [Interventions and physical audit](reports/modular_adaptation.md) · [Paired uncertainty](tables/x24_reading_pilot_effects.csv)

### Development evidence on deadlines and contact

In both five-block batches, assigning the shorter objective reduced long-job work in fixed and standalone Spin. On short jobs the standalone change reversed sign across batches. [Development comparisons](reports/hl_scaling.md)

All eight one-hour tongs discoveries finished on all eight native development starts without stored support. A custom change to finger contact response reduced peak overlap by 2.91 mm [2.52, 3.24] without observed loss. Making the response slower exposed failure in two programs. Success after the change cannot establish equivalence or physical validity on a real hand. [Diagnostic results](reports/modular_adaptation.md)

### A fault can matter through a single reading

Two tongs controllers reproduced the complete healthy motor sequence on every one of 256 starts when one current measurement was restored. A single stale reading amid healthy data reproduced the full interrupted sequence just as often. The selected controller's earlier perfect cold score did not extend to the new duration. Waiting with a known bound beat retention for this eight-file mixture, driven by two programs. Conservative intervals include a reversal for that pooled comparison. [New measurements](reports/modular_adaptation.md)

### Calibration structure and failed searches

The magnitudes of actuator errors alone did not predict how difficult tongs became. Opposite directions across coordinates exposed a severe loss in a small matched development panel. A classical per-axis estimate recovered substantial work on the historical controller. Whether this persists on new devices is open.

Making numerical search outputs legal did not make the continued choices useful. The stopped files already recovered most of the early competence. Further optimization lost ground on all three preselected paths, with paired intervals below zero. These conditional losses cannot establish the reliability of unconstrained program search.

### Memory and the cost of switching

[Spin](reports/continual_adaptation.md) shows how a gain over a different device history can coincide with harm over a full transition. [Tongs](reports/modular_adaptation.md) shows that a measurement need only contain the right information when consumed. It can already be 300 ms old in one of these programs. Supplying a newer reading one action earlier had no effect. Neither result establishes a general advantage from continual learning.

### Strong official completion can coexist with large simulated overlap

In the [new contact study](reports/modular_adaptation.md), reducing mean peak overlap by 4.70 mm cost 1.37 percentage points. Increasing overlap did not guarantee success. Almost nine in ten failures under the slowest contact response came from two standalone programs. Even an ordinary grasp could leave the tool unable to complete the required closures.

### The cost of replacing a stored calibration

After 32 current measurements, separate corrections reached 23 of 24 heterogeneous-offset completions in the [development pilot](reports/modular_adaptation.md). Applying a common estimate on the identical launch gave 9 of 24. At eight measurements the separate correction scored 5 of 24. An insufficiently settled measurement can be worse than the original uncorrected motion.

### More locally successful changes can still damage the final controller

AM81 had 406 favorable and 387 adverse revisions on an independent common panel, but lost 59.71 points between endpoints. A different device in the same development bank removed the average local advantage. Giving the final reader the earlier record largely repaired the result. A second path was less sensitive. These are two [diagnostic histories](reports/hl_scaling.md), too few for a law of search or a causal claim about time.

### Is there enough information in the first action?

In a repeatable simulation the hand need not settle for a measured response to be informative. A [classical local model](reports/modular_adaptation.md) recovered the tested offsets from the first measurement with less than 0.1 milliradian error. Early measurements amplified noise. This establishes identification under a specific disturbance law. The value of this information to the task requires a separate control experiment.

### Recency and history

**Short histories improved work on changing devices.** In 60 independent five-minute Spin searches and 128 unseen devices, updating beat freezing after job one by 6.64 points from scratch and 1.56 with a motor. Neither role clearly beat clearing every five jobs. Only the modules cleared all four comparison thresholds including independently synthesized fixed feedback. [Primary results](reports/continual_adaptation.md) · [Program selection](reports/hl_scaling.md) · [Figure](figures/x24_horizon.png)

### Feedback during contact changes

**A tongs pilot reversed on 128 fresh layouts.** With slower contact response, standalone live feedback completed 410/512 jobs versus 375/512 with a substituted nominal prefix. Live commands gained 6.84 points [0.39, 13.28] and saved 47.62 actions. Conservative bounds include zero. One of four programs did worse. [Paired results](reports/modular_adaptation.md) · [Failure cases](figures/x24_action_rescue.png)

### A nearly interchangeable record

**One action sometimes replaced a prior tongs calibration.** In a six-pair development pilot, using the first 20 ms response restored 21/24 jobs versus 3/24 after the same uncorrected wait. Current and prior estimates were identical. Adding 5 mrad noise reduced completion to 16/24. A less accurate 32-action alternative completed 24/24. [Pilot and independent test commitment](reports/modular_adaptation.md)

### Matching error size did not preserve the task

On 128 unseen tongs devices, changing only offset signs cost 63.09 to 64.06 points of retained success. The decline survived conservative bounds. The 16-dimensional estimate on D4 recovered over 58 points compared with a common estimate. Persistent state gave little over reset. On Spin, clearing history every fifth job could hurt immediately and help over the next four. Both examples require comparing the full cost of acquiring information against what a strong controller can do on its own. [Tongs](reports/modular_adaptation.md) · [Spin](reports/continual_adaptation.md)

### A matching record could save time without increasing completion

With D4, completion rose by 68.16 points when we replaced a different device’s calibration with the correct one. A fresh 32-command probe achieved the same success count as the earlier measurement. Five paired cases favored each. The setup saved an average of 27.85 commands per subsequent job, with uncertainty about the value of an extended workload. [Full results](reports/modular_adaptation.md)

### The same observation can be available twice

On 256 production starts, D4's stored first response and its current response agreed exactly when compared at the same time. Reusing a prior measurement offered little incremental completion despite a 74.22-point advantage over exchanging it. Unknown gain and measurement error broke the assumptions behind rapid calibration. The eight autonomous files also remained far below the physical reference when corrected during their own motions. [Diagnostics](reports/modular_adaptation.md)

### A second policy call is a weak substitute for another interaction

Across ten standalone Spin files, replacing a measured reset trajectory with a cold observer cost 10.74 points of useful work in development. The inherited files had a smaller and uncertain loss. A separate contact pilot on tongs suggested that a late physical change could be more disruptive than the same change lasting the entire episode. Both findings are preliminary. [Observer diagnostic](reports/continual_adaptation.md) · [Contact timing](reports/modular_adaptation.md)


## [Adaptive heuristic learning](reports/adaptive_hl.md)

**Spin shows a small one-time benefit.** Relative to reset, reward rose by 0.019 after one episode and stayed there. The robust fixed comparison is inconclusive. Swapping states is highly damaging, which explains most of the much larger matched-versus-swapped difference. The effect-size gate for Turn was missed. An exploratory [timing analysis](figures/ahl_timing.png) locates most of the benefit in the first 100 actions.

**Tongs remains unresolved.** Success rose from 15.9% with reset to 19.4% with correct memory. The paired interval includes no benefit. Classical calibration with a stronger historical controller achieved 75.0%. The newly generated controllers also struggled without offsets. Neither task qualified for a transfer test. [Main adaptation curves](figures/ahl_full.png).

**New primary study.** All 17 earlier controllers remain frozen. We screened 28 physical settings on development starts. On 16 new development devices, mean Spin reward fell from 0.937 to 0.132 with encoder shifts and returned to 0.937 with informed correction. Tongs success fell from 87.5% to 15.6% with shifted joint targets and recovered to 84.4%. These are feasibility checks. [Full screen](tables/ahl_shifts.csv).

**Main Spin** (5 × 64). Correct memory scored 0.900 after ten episodes. Gains over reset, swapped and robust were 0.019 [0.001, 0.038], 0.766 [0.672, 0.856], 0.015 [-0.004, 0.036], respectively.

**Main Tongs** (5 × 64). Correct memory scored 0.194 after ten episodes. Gains over reset, swapped and robust were 0.034 [-0.031, 0.097], 0.113 [0.022, 0.234], 0.025 [0.000, 0.066], respectively.

**Discovery complete.** Five independent Codex sessions per task produced ten adaptive and ten robust programs. Both device banks were drawn after the respective program locks. [Discovery costs](tables/ahl_discovery.csv).


## Scientific positioning · 30 December 2026

**Working question** — What survives program distillation when a controller changes task but keeps a device? The evidence supports an evaluation study. A stronger claim that teaching improves transfer remains open.

### What is already established?

| Proposed claim | Close precedents | Defensible scope |
|---|---|---|
| Programs can control robots and aid new tasks | [Code as Policies](https://arxiv.org/abs/2209.07753) generates robot programs. [Learning and Transferring Closed-Loop Robot Software](https://arxiv.org/abs/2609.19906) reuses code with target demonstrations and execution feedback. [CaAP](https://arxiv.org/abs/2611.40563) incorporates execution monitoring and trial experience. | Both low-level skills in our study already exist. We ask what calibration state remains useful after freezing, with no target rewriting. Robot code generation and reuse have clear precedents. |
| A short history identifies dynamics shared across policies | [UP-OSI](https://arxiv.org/abs/1702.02453) and [RMA](https://arxiv.org/abs/2107.04034) infer deployment context. [Torque Adaptation Module](https://arxiv.org/abs/2606.06218) reuses an adapter across manipulation policies. [Cross-controller transfer](https://arxiv.org/abs/2610.39280) and [INSIDE](https://arxiv.org/abs/2612.24804) infer controller or embodiment context from interaction. | History-based adaptation and portable calibration are established. Our narrower intervention changes the donor while holding the receiver, controller and start fixed. |
| Source adequacy need not imply transfer | [Successor features](https://arxiv.org/abs/1606.05312) address changing rewards under shared dynamics. [Reward-predictive representations](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008317) study how representation choice affects transfer. [Poke and Strike](https://proceedings.mlr.press/v305/aoyama25a.html) weights identification by task sensitivity. | The broad information-loss hypothesis is established. Testing whether equal-budget ranking changes retention in actual executable programs is narrower. We still lack a clean pair of source-equivalent programs differing only in target-relevant information. |
| Teacher imitation, performance and complexity can disagree | [PIRL](https://arxiv.org/abs/1804.02477), [VIPER](https://arxiv.org/abs/1805.08328), [neural-to-tree policy improvement](https://arxiv.org/abs/2108.06898) and [program distillation for interpretability](https://arxiv.org/abs/2503.08322) already connect extraction, performance and representation. | The six ranking rules are conventional objectives. A useful contribution would be evidence that a rule changes a **paired device-matching advantage** at preserved source utility. Our intervals do not resolve that improvement. |
| Reusing experience and avoiding model calls has economic value | [When Experience Helps or Hinders](https://arxiv.org/abs/2611.38411) studies experience reuse and fixed strategies. [Agentic Compilation](https://arxiv.org/abs/2604.09718) addresses repeated inference costs in web automation. | Amortization alone is familiar. Calibration time, failure costs and quality constraints must enter the robot comparison. An unmetered model session cannot establish break-even. |

### What could still be distinctive?

For a fixed target controller, let M denote expected reward with the correct state, D the reward with a random other state, and P the reward with a population estimate formed before evaluation. The identity **M − D = (M − P) + (P − D)** distinguishes useful matching from damage due to mismatch. A high value of M − D can occur even when M equals P. A graded swap curve additionally probes sensitivity to physical distance.

Compare this contrast **within the same proposal pool**, then measure the change in source utility, physical error and size. This combination is a candidate empirical contribution. A targeted search of robotics, adaptation, program extraction and transfer papers did not establish priority for this combination. Memory interventions and matched controls should be treated as experimental tools. Several recent works are preprints. This is a scoped literature check, with no systematic-review or first-in-field claim.

**Current assessment.** [Independent ranking results](reports/study-0006.md) show a utility tradeoff. [Open-ended generation](reports/study-0007.md) recovered dynamics without labels. [Sensor perturbations](reports/study-0009.md) changed the estimator ranking. These results weaken a general claim about the need for a teacher. The next discriminating test would vary how observable the actuator dynamics are while keeping the estimator family constant.

### Earlier findings

[Advisor briefing](STATUS.md) · [Quantitative evidence](RESULTS.md)

### A better default can look like adaptation

Let $Y_s$, $Y_d$ and $Y_c$ denote the scores with same-device state, another device’s state and cold start. The identity

$$Y_s - Y_c = (Y_s - Y_d) + (Y_d - Y_c)$$

separates the observed advantage of matching memory to the device from the improvement that remains under an exchange. On spin, 0.1044 total gain includes only 0.0093 from the match. This decomposition is descriptive. A donor can also introduce systematic error.

### Reward can hide lost information

A slider can stop at the right point for the wrong physical reason. Time resolves an ambiguity in the controlled example. On Finger, classical identification recovered the actuator multipliers much more precisely than the compressed updater. Selecting a student solely for spin reward may retain a useful average while losing the between-device variation needed elsewhere.

### Interaction efficiency and economic efficiency differ

Five old episodes may already exist. If they have to be collected for the new goal, they cost as much simulation time as five direct target episodes. The primary student fell short of the target quality requirement in either accounting regime.

### Boundaries of the evidence

All studies were simulated. Actuator attenuation was introduced for the experiment. The controllers and template family were designed with knowledge of the research question. The analytic teacher and classical baseline share an estimator. The small-model diagnostic used shorter histories. The study cannot establish a strong language model contribution, real-world reliability, or actual commercial savings.
