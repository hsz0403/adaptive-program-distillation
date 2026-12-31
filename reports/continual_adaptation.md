# When is persistent adaptation useful?

## A development screen, X01

A stored estimate could help a controller that misreads its joints. Can the same problem be solved within each fresh episode by feedback alone? We screened the frozen A4 controller, the same motor with parameter-aware compensation and all five frozen robust designs. These controls use no previous episode. The rows use 16 matched, independently generated start and device combinations. Score is the fraction of 1,000 actions meeting the Spin velocity criterion. The last column gives the informed minus A4 difference and a pointwise paired 95% percentile interval over starts, using 10,000 resamples. The feedback column averages the five existing programs before aggregation. This treats them as a fixed set.

| Sensor and motor setting | A4 | Informed | Robust mean | Informed gain [95%] |
|---|---:|---:|---:|---:|
| Nominal | .920 | .920 | .882 | .000 [.000, .000] |
| Fixed offsets | .030 | .920 | .871 | .889 [.844, .925] |
| Offsets and measurement noise | .036 | .899 | .766 | .863 [.816, .905] |
| Offsets and restart error | .026 | .804 | .806 | .778 [.645, .882] |
| Combined with motor uncertainty | .048 | .390 | .456 | .342 [.171, .526] |
| Offset extrapolation | .005 | .390 | .388 | .385 [.198, .584] |

The two constant angular errors were sampled independently and uniformly within ±0.35 radians. White noise had standard deviation 0.012 radians. The restart setting used 0.030 radians of episode-specific uncertainty plus 0.010 radians of measurement noise. The combined setting used 0.025 and 0.012 respectively and a common gain uniform from 0.82 to 1.18. Extrapolation pushed the absolute offset of each axis into 0.35 to 0.4725 radians. Noise is Gaussian. These are stress tests. None of the ranges estimates the frequency of hardware faults. The informed version removed the fixed bias and divided commands by the true gain before clipping. It had no foresight of the noise or restart error.

## Interpretation and limitations

One fixed program scored .938 with clean offsets, above the .920 informed mean. Another key observation is that simple gain cancellation did poorly in the combined condition. The corresponding .390 is identical across the two offset ranges by design because informed cancellation removes that difference. The comparison is a warning against treating a parameter-aware correction as a ceiling. Feedback is a strong alternative. No estimate of continued learning follows from these independent episodes.

X01 consumed 672 rollouts, 672,000 commands and 10.5 measured worker CPU seconds. No GPU or paid API was used. Discovery costs of these historical programs are separate. [Full screening table](../tables/x24_screen.csv)

## Next tests and review

A subsequent experiment should compare the same frozen program with updates enabled, reset every episode, frozen after the first support and swapped across devices. New independent start and change sequences should distinguish initial calibration from continued tracking. A robust controller and classical identification are essential controls. Would a reduction in startup loss justify persistent calibration if robust control already matches the full-episode average? Should motor gain uncertainty be retained only if recovery improves with a stronger reference?

## X08A · Can one bad probe outweigh four useful ones?

We tested five successive classical endpoint probes on each of 32 new Spin development devices per condition. Every support took 500 actions and the independent readout took 1,000. We kept matched starts and noise realizations across methods. The fixed column averages all five historical robust controllers. First, mean and median use the same A4 motor with parameter estimates from one or five supports. Informed correction knows the persistent bias and motor effectiveness. The final column is a paired difference between averaging five estimates and using only the first. Pointwise 95% intervals resample the 32 devices 10,000 times.

| Condition | Fixed | Informed | First | Mean of five | Median of five | Mean minus first [95%] |
|---|---:|---:|---:|---:|---:|---:|
| Clean | .888 | .931 | .898 | .850 | .931 | −.049 [−.141, .017] |
| Mild noise | .853 | .940 | .902 | .812 | .923 | −.090 [−.188, −.013] |
| Larger restart error | .785 | .755 | .558 | .687 | .707 | .129 [.001, .261] |
| Mild, gain ±3% | .836 | .936 | .868 | .843 | .902 | −.025 [−.120, .069] |
| Mild, gain ±6% | .790 | .870 | .812 | .840 | .868 | .028 [−.057, .103] |
| Mild, gain ±12% | .689 | .755 | .658 | .567 | .636 | −.091 [−.199, .012] |
| Larger restart error, gain ±6% | .726 | .687 | .564 | .606 | .661 | .042 [−.075, .154] |
| Offset extrapolation, gain ±6% | .641 | .870 | .382 | .384 | .381 | .002 [−.001, .008] |

Mild noise combines standard deviations of .004 radians per measurement and .008 radians per restart. The larger condition uses .010 and .030. Nominal bias magnitudes are bounded by .35 radians. Extrapolation moves each magnitude into .35 to .4725. The classical estimator retains its development bounds there. Motor effectiveness is uniform around one. The environment is stationary across these supports except for independent restart and measurement noise.

Under mild noise, averaging five estimates reduced bias RMSE from .0853 to .0280 radians but reduced reward by .090. Four of 160 probe errors exceeded .05 radians in vector norm. The median achieved .0047 radians RMSE and .923 reward. A few inaccurate starts might spread errors under arithmetic averaging. Trace-level checks and independent confirmation are needed. With larger restart uncertainty even the five-sample median fell below fixed feedback. Giving the reference the otherwise unknown current restart error raised its score from .755 to .922. No amount of history can predict that independent draw. A common motor with a stronger in-episode strategy remains important.

This is a development screen across eight related conditions. Intervals are unadjusted and no claims of statistical discovery are made. A common reference can underperform its own variants because clipped gain compensation is imperfect. X08A used 4,352 rollouts, 3,712,000 commands and 92.6 worker CPU seconds in 10.1 seconds elapsed. No GPU or paid API was used. [All arms and errors](../tables/x24_noise.csv) · [Contrasts](../tables/x24_noise_contrasts.csv)

The next screen should distinguish contact-related probe failures from ordinary sensor noise, then compare updating and freezing at one under changing offsets. Retain mild noise and the moderate gain condition for development. Keep severe extrapolation as a stress diagnostic. A key review question is whether the extra episodes buy useful work when they displace production time.

## X10A · A weak calibration protocol can create an apparent need for repetition

The rare measurement errors in X08A prompted a new test without any sensor noise or hidden offset. We calibrated a constant reference on 160 earlier development starts, then compared four probe designs on 512 fresh nominal starts. The event was a two-joint error norm above .05 radians after 500 commands. The earlier probe had 29 such failures (5.66%). Reversing its order had 31. Two alternative motions had zero each. The paired reduction versus either alternative was .0566 [.0371, .0781], resampling the 512 matched starts. The single-arm Wilson upper 95% limit for zero failures on 512 is .0074. Zero observed failures do not guarantee perfect calibration.

In 24 of the 29 large errors, the simulator detected contact during at least one measurement window. None of the other 483 starts had contact in those windows. In the worst trace one window had contact on all 35 measured steps. The resulting angular error norm was .895 radians. Five large errors lacked contact in the measured windows, so the simple indicator is incomplete. These diagnostics are inaccessible to the deployed programs.

The 2,688 rollouts consumed 1,344,000 commands and 17.6 worker CPU seconds in 2.6 seconds elapsed. There was no additional paid API or GPU cost. This is a mechanism check under nominal physics. The first classical baseline was vulnerable to poor excitation. Subsequent tests will retain it for comparability and add a stronger alternative. Does continued updating still help when one clean observation sequence identifies the device accurately?

[Probe error and contact table](../tables/x24_probes.csv)

## X11A · When should the controller forget a calibration?

We used the stronger classical probe from the nominal diagnostic as a common source of observations. This development experiment isolates the update rule. Each row has 16 device schedules in eight pairs. Each device contributed 50 support episodes of 500 actions and 51 fresh 1,000-action readouts. The table averages the post-support readouts at budgets 1 through 50. Last uses the latest calibration. Mean weights all measurements equally. Recent uses recency weighting and discounts the previous estimate after a large discrepancy. Fixed averages all five robust control programs. All estimates are paired within schedule. Only the informed reference can use the true persistent bias and gain.

| Physical condition | First only | Last | Mean | Recent | Fixed | Informed | Recent minus first [95%] |
|---|---:|---:|---:|---:|---:|---:|---:|
| B0 Clean | .928 | .928 | .928 | .928 | .883 | .927 | .000 [−.001, .001] |
| B1 Noisy stationary | .909 | .908 | .914 | .910 | .858 | .915 | .001 [−.012, .012] |
| B2 Gradual drift | .517 | .905 | .682 | .901 | .859 | .914 | .383 [.296, .486] |
| B3 Change and return | .575 | .877 | .436 | .877 | .859 | .914 | .302 [.245, .360] |
| B4 Change with uncertain gain | .475 | .767 | .391 | .766 | .759 | .795 | .291 [.224, .363] |
| B5 Extrapolation stress | .492 | .769 | .299 | .768 | .663 | .794 | .275 [.171, .380] |

B1–B5 share restart and measurement standard deviations of .008 and .004 radians. In B2 each axis followed a bounded sinusoid with random starting phase, amplitude .04 to .10 radians and period 50 to 90 episodes. In B3 a new offset appeared between budgets 9 and 17. The first offset returned between 31 and 40. B4 also varied gain within ±6%. B5 moved offset magnitudes outside the original range to .35 through .4725. Schedules change at resets. These are engineering stress tests. Columns within and across rows share underlying random draws. Intervals resample the eight whole pairs within a condition 10,000 times and are exploratory.

**A moving estimate can be actively harmful at a reversal.** In B3 the recent method fell from .924 immediately before the change, averaged over three readouts, to .145 on the first new state. One probe later it reached .897. When the original state returned the recent method scored .026 immediately, versus .932 for the original frozen calibration. Its next readout reached .890. Averaging all past samples did worse than freezing on B3. The latest sample alone matched a more complicated filter over the full stream. These results support reacquisition following a shift. They do not establish a benefit from accumulating increasingly long histories.

The probe itself earned about .0001 of available support reward. Its deployment cost can overwhelm a readout advantage of .042 versus fixed feedback on drift or .019 on abrupt changes. This is a deliberately separated calibration diagnostic. No agent discovered these baseline update rules. The next experiment must score genuine work during adaptation, compare resetting, freezing after one, swapping memory and retaining it, and check whether existing static discoveries cope with change.

X11A used 71,752 episodes and 69,352,000 commands, 944.6 worker CPU seconds and 61.3 seconds of elapsed work. No GPU or paid API was used. [All controls](../tables/x24_stream.csv) · [Readout curves](../tables/x24_stream_windows.csv) · [Change and return](../tables/x24_stream_change.csv)

The recovery diagnostic counts readouts until the second of two consecutive scores of at least .80 over ten opportunities. Unrecovered runs are coded 11. Failure to meet .80 can reflect motor quality as well as adaptation speed. For review, how should a study value returning to an earlier regime when the controller receives no explicit cue that a change has occurred?

## Productive work during adaptation, X13AR

Can a device match still look good when retained memory harms the robot? The first six clean-distribution adaptive discoveries were frozen before this development study. Two were standalone, two augmented the same historical motor and two augmented different newly discovered motors. We expected trouble after a change if a program never updated its initial calibration. No results went back to the solvers.

We ran eight independent 50-episode trajectories in four paired-device blocks per setting, with the same physical draws across programs. Each episode provided 500 scored actions. The program could save a numerical list from observations alone. Its state was also frozen at the end of episode one, reset, or exchanged with its peer's state from the same prior budget. The comparison follows the main program's learning path. The swapped arm receives a peer snapshot at each opportunity. Two independently discovered fixed controls, the historical motor with informed correction and the same motor with an explicit observation-only calibration were included. A separate non-updating readout used a fresh 1,000-action start at 0, 1, 2, 5, 10, 20 and 50 supports and around changes.

![Comparison of retained state with reset and exchanged state](../figures/x24_comparators.png)

| Mean fraction of useful work | Clean | Drift | Switch and return |
|---|---:|---:|---:|
| Retained | .893 | .682 | .599 |
| Frozen after one | .893 | .682 | .599 |
| Reset | .856 | .854 | .854 |
| Swapped | .409 | .477 | .320 |
| Mean of both robust programs | .860 | .836 | .837 |
| Informed historical motor | .850 | .837 | .835 |
| Classical, identify once then work | .831 | .562 | .570 |
| Retained minus reset | .037 [.034, .040] | −.172 [−.201, −.137] | −.255 [−.270, −.241] |
| Retained minus swapped | .483 [.158, .767] | .205 [.038, .478] | .280 [.126, .402] |

All six retained programs beat their own swapped controls in all three settings. **All six lost to reset under both drift and switching.** None changed its 16-byte numerical state after the first episode. All recorded subsequent actions matched those under freezing, and state-matched deterministic replays were shared. The second robust program alone achieved about .898 in every setting. The informed correction uses a different motor and cannot define an upper bound. Renewing the dedicated calibration every episode spent nearly the entire work budget on the probe.

The swap contrast equals the sum of retained minus reset and reset minus swapped. In the switching case, the latter penalty alone was .534, overwhelming a genuine loss of .255. A swap contrast by itself can therefore give the wrong practical answer. The signs are descriptive. The intervals use 10,000 paired bootstrap draws of only four peer blocks, conditional on this specific set of six discoveries. They are too fragile to establish population-level precision. These data test controllers optimized for constant offsets under distribution shift. They cannot establish what solvers given changing environments would discover.

The completed run used 35,055 distinct rollouts and 20,223,000 commands. Another 9,306 identical state evaluations were cached. The compute allocation recorded 533.4 CPU seconds. An earlier failed run used 3.7 CPU seconds when a wrapper imposed an unrequested integer constraint on a private motor phase. We allowed a finite real phase while preserving the same single motor call and integer environment tick. We replayed the entire original development design, discarding no programs. All policy sources were unchanged. Additional API spend and GPU use were zero. Inference price is unknown.

The next mechanism test compares intermittent and observation-triggered renewal with resetting and two strong fixed programs. A distinct search will allow development on changing conditions. For review, should a successful continual learner have to beat a cheap within-episode reset when it already beats a stale first estimate? We report both.

[All contrasts](../tables/x24_online_controls.csv) · [Programs and curve areas](../tables/x24_online_summary.csv) · [Online work, failures and latency](../tables/x24_online.csv) · [Fresh readouts](../tables/x24_online_readout.csv) · [Changes and recovery](../tables/x24_online_change.csv)

In these tables S, M and T denote standalone, inherited-motor and two-stage discoveries. R denotes fixed, H the historical motor. For H, same means every support is dedicated to calibration, one means only the initial support is spent on it, and known uses the underlying offset and gain. The 20% event-rate failure cutoff is descriptive. It differs from the 80% discovery competence criterion. Recovery requires two consecutive episodes at or above 80% within ten opportunities, with 11 assigned to unresolved trajectories. Curve area uses trapezoids divided by 50 across the stated readout budgets. A blank denotes an inapplicable comparison or an unavailable full timing measurement.

## Productive renewal as an alternative explanation, X15A

The stale-state loss suggested two explanations. Work may require a sophisticated update, or simply a way to decide when to start cold again. We added external renewal schedules to the same six frozen discoveries on 16 new development trajectories per setting. These are researcher interventions. They preserve the original controller, use only observable motion during operation, and count time spent restarting. Each stream has 50 episodes of 500 actions. One monitor acts on the next episode, another can restart the motor during a poor episode. Neither gets an outcome or device label. The comparison includes both robust programs and the informed historical motor.

| Mean work over 50 episodes | Clean | Drift | Switch | Switch with gain |
|---|---:|---:|---:|---:|
| Preserve the initial state | .891 | .652 | .579 | .552 |
| Reset each time | .858 | .852 | .852 | .803 |
| Renew every two episodes | .876 | .869 | .857 | .806 |
| Renew every five | .887 | .869 | .821 | .774 |
| Renew every ten | .890 | .842 | .757 | .718 |
| React next episode | .886 | .847 | .845 | .805 |
| Restart during episode | .861 | .844 | .846 | .802 |
| Fixed discovery 1 | .825 | .767 | .769 | .694 |
| Fixed discovery 2 | .897 | .898 | .898 | .891 |
| Informed historical motor | .853 | .834 | .835 | .710 |

Under drift, renewing every two episodes gained .0170 [.0143, .0196] over reset. Under switching the gain was only .0055 [.0006, .0101]. Under changes in both gain and offset, it was .0028 [−.0026, .0087]. These are exploratory 95% intervals from 10,000 paired resamples of 16 complete trajectories, conditional on the six programs. The programs varied considerably. Omitting just the first standalone discovery in a sensitivity check changed the switch estimate to −.0047. That program remained in all primary averages. The largest simple alternative was the second fixed program, established here only as an observed competitor. The grid received no multiplicity correction.

### Recovery and forgetting

On the first remount, the original program average fell from .884 to .204. It recovered to .889 immediately on return, because it had never changed. The next-episode monitor reached .267 on the switch and .844 one episode later. On return it fell to .276 before reaching .861. A recovery that looks effective after one change can create another large failure. Restarting during the episode preserved .696 at the first switch and .701 on return. Resetting every time achieved .846 and .855 respectively. A faster rescue did not yield greater total productivity.

A trajectory check verified 186 early velocity windows on two prespecified schedules per dynamic family inspected. One illustrative inherited-motor run spent most of the post-switch episode stalled, scoring .016. With a restart, its median later rotor speed reached about −19.5 rad/s and its score rose to .816. A different inherited-motor run on return scored .946 with the original state and .474 with the intervention. It failed to trigger a restart. These examples explain why both average work and the transition episodes matter.

The run used 103,875 episodes and 51,937,500 commands. The simulation and audit consumed 1,483.1 CPU seconds and 1,590 reserved core seconds. No paid API or GPU was used. Inference expenses cannot be recovered from these measurements. [Program-level results](../tables/x24_renewal.csv) · [Change-aligned means](../tables/x24_renewal_event.csv)

The next question is whether detecting poor motion adds value beyond spending the same number of recalibrations at unrelated times. Equal-frequency schedules and genuinely independent discovery under change are needed before interpreting renewed work as learned adaptation. For scientific review, should the primary target be sustained work or a bound on losses during the first changed episode?

### Independent discovery environment check

A separately instrumented simulator for future searches was checked against the supervisor environment for all 40 development devices at three different epochs. All 19,200 commands agreed on all observation entries and task events. The exposed model retained nominal gains. There were only nine qualifying events under random commands. This check tests agreement on these cases. The earlier benchmark check and scored policies remain necessary. No independent changing-environment discovery is counted by this check.

## Prospective test of reversal and renewal timing

Recorded before drawing the independent cohort. The focus is the six already frozen adaptive trajectories from the first two five-minute waves, conditional on these programs. We ask whether retaining memory can reliably beat exchange and lose to reset on the same task. We also test whether correctly timing renewal contributes beyond the number of renewals.

**Design.** Use 128 new devices paired in 64 blocks. Use the switch-and-return setting above, with independent hidden changes and dates and the same noise law. Run 50 productive supports of 500 actions each and separate fresh, non-updating 1,000-action readouts after 0, 1, 2, 5, 10, 20 and 50 supports. Include retained, reset, first-only, swapped, periodic, both reactive alternatives, both fixed policies and the raw and informed historical motor. Support work includes all preparation and restart time. The two added diagnostic controls copy only the timing of a peer's renewal decision, retaining their own physical experience. Thus each pair incurs the same number of renewals at the same calendar times. One listener reacts on the following episode, the other during the episode. The decision rules are frozen from the preceding pilot. No peer control enters the solver contexts.

**Predeclared analysis.** Let W be the mean of 25,000 task events scored as zero or one per device, averaged equally over the six discoveries. Four signed contrasts form one Bonferroni family. Require W(retained) minus W(swapped) and W(reset) minus W(retained) to each exceed .05, with positive simultaneous lower bounds, to support a practical reversal. For each observation-based timing rule require a gain over the matched-frequency peer schedule above .01 with a positive lower bound. Use 20,000 whole-pair bootstrap draws and two-sided 98.75% intervals. Sensitivity resamples discoveries within each role. All other estimates are descriptive. Four pilot pairs gave a swap half-width around .14. Sixty-four pairs target roughly .035 before adjustment if dispersion remains similar. No interim stopping, policy changes or removal of failures. The primary test is conditional on these six programs.

A gain from the timing rule need not beat the simpler option of resetting unconditionally. Both comparisons are essential. This mechanism test cannot open a transfer cohort.

## New prospective results on 128 hidden remounts

**Changing the comparison changes the conclusion.** Matched memory beat a peer's memory by .359, yet clearing memory on every episode was better than retaining it by .290. Both requirements for a reversal passed. Each of the six programs showed a deficit relative to reset. Averaging the programs within each device, 127 of 128 trajectories lost work under retention. These are the six prespecified clean-environment programs. The study estimates their behavior under a new distribution of streams.

![Stream work and hidden switch response](../figures/x24_memory_timing.png)

| Signed comparison in rewarded fraction | Difference | Simultaneous interval | Crossed sensitivity |
|---|---:|---:|---:|
| Matched minus swapped | +.359 | [.315, .401] | [.305, .403] |
| Reset minus matched | +.290 | [.269, .312] | [.262, .321] |
| Own next-episode trigger minus peer timing | +.135 | [.116, .153] | [.094, .180] |
| Own within-episode trigger minus peer timing | +.078 | [.070, .086] | [.064, .093] |

All four comparisons passed the predeclared thresholds. Each primary interval uses 98.75% coverage for familywise 95% coverage. Crossed estimates also resample the two discoveries within each role. The latter check has weak resolution with so few discoveries. A second implementation read the saved outcomes and reproduced each point estimate to rounding, with bootstrap endpoint differences below .0007.

**What the program did.** Matching and freezing after episode one gave identical work (.565) and action sequences on all 36,864 paired work episodes checked from the third through the last. No later persistent state change was found. The first remount cut work from .886 to .174. It remained .173 over post-change episodes three through ten. In 91.1% of program-device pairs the program failed to reach two successive episodes at or above .80 within ten episodes. When the original setting returned, work jumped from .172 to .883 immediately. The old calibration became useful again without any evidence of relearning.

**What the timing experiment identifies.** The audit matched 4,725 next-episode and 11,786 within-episode restarts to their respective peers across the pairs and calendar. Timing mattered at those matched counts. The within-episode monitor preserved .700 on the first changed episode compared with .240 for the delayed monitor. Both still lost to ordinary reset in overall work, by .0076 and .0069 respectively. A periodic restart every two episodes differed from reset by +.0003 [−.0021, .0026]. The two independent fixed programs scored .770 and .899. A4 with the known device correction scored .843. Selecting the better fixed program on these observations would bias a future comparison. The next study must retain every discovery and lock the fixed baseline before evaluation.

**Interpretation and review.** An observation-driven restart can be better timed than the same number of restarts assigned by another device. This intervention was designed by the researchers. It does not establish autonomous discovery of continual adaptation. An advisor should assess whether benefit beyond a fresh start and beyond a strong fixed policy should both be required for a deployment claim, and how often a remount occurs in the intended setting.

[Four tests](../tables/x24_timing_effects.csv) · [All work and failures](../tables/x24_timing_work.csv) · [Programs and action latency](../tables/x24_timing_programs.csv) · [Fresh readouts](../tables/x24_timing_windows.csv) · [Change and return](../tables/x24_timing_change.csv)

Simulation executed 162,186,500 commands in 299,231 episodes, reusing 113,185 exact matches across 412,416 logical episodes. Simulation and two analyses used 7,588 CPU seconds and 7,928 allocated core-seconds. No GPU time or added paid calls. Model reasoning costs remain unknown. A stream failure means fewer than 20% rewarded actions in one episode. The figure compares the prior three episodes, the first two after a transition separately and the next eight together.


## Classical calibration inside a working episode

Can one obtain a useful estimate without giving up a whole support episode? We compared seven observation-only measurement schedules on the same historical motor, retaining all outcomes. A new development set comprised 64 noisy stationary devices and 64 combined-shift devices with two starts each. Work counts the first 500 actions including acquisition. We rank by the mean of the two regime scores. Privileged correction, movement alone, fixed feedback and a constant population correction are diagnostic controls.

The velocity-gated measurement ranked first at .797 averaged over regimes. It took about 24 actions. Conditional 95% device bootstrap intervals were .824 [.809, .837] in noisy conditions and .771 [.728, .809] with combined changes. The 40-action schedule scored .769 on average. Very short measurements failed. A 12-action schedule had offset errors above .05 on roughly 85% of starts. The selected schedule had none observed, yet trailed fixed program two by .078 and .130 in the respective regimes. Reliable measurement alone cannot recover lost work when the motor remains sensitive to other shifts.

This is a researcher-designed alternative with no between-episode memory. Selection used these development outcomes, so we reserve a prospective comparison against continual discoveries on new streams. Should practical deployment credit a small memory advantage when a fixed policy already achieves higher work? [All schedules and controls](../tables/x24_short_identification.csv). The study ran 3,584 episodes and 3,584,000 commands in 195 CPU seconds and 240 allocated core-seconds, without a GPU or paid calls. The cost of model reasoning is unavailable.

## Prospectively specified test of discovery on changing devices

Can a solver trained on changing conditions discover continued adaptation that improves actual work? We will retain all five independent five-minute attempts in each of three roles. Standalone solvers discover motor and adaptation together. Modular solvers inherit a frozen motor. Fixed solvers can use current feedback with no history. Each receives two CPU cores and up to two million simulator commands. Deployment is observation only. The persistent state limit is 128 finite numbers. Code and analysis will be sealed before drawing the evaluation bank. We will report any missed submission or invalid controller as a failed discovery. No earlier score is provided to a solver.

Each device contributes six paired 50-episode trajectories. Use fixed clean offsets, noisy stationary offsets, gradual drift, abrupt remount and return, remount plus actuator effectiveness changes, and an extrapolation stress test. The last setting extends both sensor magnitudes from .35 to at most .4725 radians. The combined and extrapolated settings change a common actuator factor between .94 and 1.06. New starts have independent errors with standard deviation .008 radians plus .004 reading noise except in the clean case. The same starts and schedule innovations are paired across the six laws. They count as one device in uncertainty calculations. These accelerated perturbations have no measured hardware prevalence.

The primary endpoint is the fraction of rewarded actions in all 25,000 production commands, averaged equally across drift, remount and remount with effectiveness changes. Count exploration, missed events and recalibration. Within each adaptive role compare continuous memory with freezing after one episode, clearing it every episode, receiving a matched-time peer record, and the mean of all five fixed discoveries. A practically useful deployment claim requires gains above .01 against all four alternatives for that role with positive simultaneous lower bounds. The eight tests use two-sided 99.375% bootstrap intervals over 50,000 draws of device pairs and independent discoveries within roles. We also report conditional intervals, leave-one-discovery-out sensitivity and fractions harmed. Five searches per role provide weak tail resolution.

At 0, 1, 2, 5, 10, 20 and 50 supports we evaluate a separate fresh 1,000-action episode with writes disabled. Report normalized trapezoidal area over support counts, individual fresh-start gains, detection delays, recovery upon return, action and state changes, and work lost to failure. Also run the historical motor with and without known correction, and the previously selected short classical measurement on every episode, once, periodically, or on evidence of low rotation. Keep observation-only and privileged results separate.

An initial check across six laws on two development devices compared 10,260 logical episodes against a separate pass with no cache. All action digests, task scores and states agreed. A second analysis checked 1,608 matched action comparisons and all eight primary contrasts. The two simulations and analyses used 10,230,000 commands, 454 CPU seconds and 613 allocated core-seconds. A four-device check of the new submissions will determine throughput and uncertainty before we lock the full sample. We target 128 trajectories, increasing to 256 only when the estimated device component of the interval half-width exceeds .02 at 128 and the measured cost fits the allocation. This is a protocol and infrastructure check. The new controllers have no test outcomes yet.

**Budget correction.** Fixed program one in the earlier development and remount comparisons exceeded its command ceiling after a counter correction. Earlier fixed averages therefore have unmatched discovery budgets. All four prespecified remount contrasts exclude this program. Fixed program two is distinct. [Scope of correction and sensitivity design](economic_analysis.md)

## Why can the same fixed program tolerate a remount and fail mid-run?

A fixed program can estimate a quantity during its first movements, then use it without revising it. To distinguish that behavior from general robustness, X32A applied a new sensor offset while the rotor was moving. The physical simulation continued without a reset. We compared unchanged sensors, a jump, a 200-action ramp, a jump that reversed after 100 actions, and precisely timed restarts with and without a jump. Restarting only the program at the true change uses privileged timing. We used 64 new development devices with two starts each, five programs, a shared initial offset, and a hidden time after 300 to 500 actions. The two angular offsets were drawn independently within ±.35 radians. These accelerated changes are stress tests of sensing. Their frequency on hardware is unknown.

![Work before and after an offset change](../figures/x24_within_curve.png)

For fixed discovery 2, the fraction rewarded during actions 101 to 400 after the change fell from 1.000 to .352. A precisely timed restart raised this to .991, a paired gain of .639 [.536, .741]. But averaged over the first 100 actions the gain was −.050 [−.150, .050]. Restarting unnecessarily cost .067 [.062, .071] of the entire episode on average and hurt all 64 devices. For the hour-budget standalone program with a prior record, the late score fell from 1.000 to .311 and recovered to 1.000 after restart. The earlier motor with continuously informed correction scored .928 over the entire episode under all four laws without restart. We verified 512 control runs and reconstructed window counts from the event traces. Intervals here are pointwise paired 95% bootstrap intervals over devices. The intervention tests the cost of stale information inside an episode. It gives no estimate of how often the problem occurs outside simulation.

[All combinations](../tables/x24_within.csv) · [Paired effects](../tables/x24_within_effects.csv) · [By size of change](../tables/x24_within_distance.csv) · [Curve data](../tables/x24_within_curve.csv)

### Can the robot tell when to intervene?

In X33A we tested two researcher-designed responses on 32 new development devices, in 16 pairs with two starts per device. Both programs started with empty memory. No deployable response could read hidden offsets, timing or scores. The first restarted the motor after observing a loss of sustained rotation. To control for the frequency and timing of restarts, each device also ran with its partner's restart time. All 402 exchanged activations matched. The second response compared the measured change of angle with movement inferred from measured speed and compensated sudden discrepancies. We tried two fixed sensitivities. Additional controls included scheduled and informed restarts and exact cancellation of the new bias with privileged measurements. The possible change was uniformly placed after 250 to 599 actions. Noisy conditions used independent angle noise of standard deviation .004 radians. All procedures paid for the full 1,000-action episode.

| Fixed discovery 2 | Unmodified | Reactive restart | Paired timing | More sensitive correction | Less sensitive correction | Exact cancellation |
|---|---:|---:|---:|---:|---:|---:|
| Stationary | .952 | .952 | .952 | .952 | .952 | .952 |
| Jump | .568 | .901 | .705 | .952 | .948 | .952 |
| Ramp | .645 | .814 | .753 | .649 | .645 | .952 |
| Reversal | .861 | .694 | .761 | .952 | .942 | .952 |
| Stationary with noise | .951 | .951 | .951 | .951 | .951 | .951 |
| Jump with noise | .563 | .903 | .700 | .951 | .941 | .951 |

Reactive restart beat paired timing on jumps by .196 [.162, .226] and by .165 [.134, .192] for the standalone program. However, on temporary changes it lost .167 [.129, .205] and .230 [.199, .261] against leaving each motor alone. Every pair lost on both motors. A single intervention could leave the motor calibrated for a condition that had already disappeared. The more sensitive correction gained .384 [.343, .428] and .331 [.295, .368] over the respective unmodified motors on jumps but only .004 [−.003, .015] and .001 [−.004, .006] on ramps. It also fired on 2 of 64 unchanged standalone episodes. Matching mean reward on the fixed motor does not imply recovery of every latent parameter or action.

These exploratory intervals use 10,000 bootstrap draws of whole pairs, pointwise across the comparisons. The two motors are selected examples. The next test should distinguish slowly changing bias from real acceleration and challenge the measurement assumption with actuator changes. Would a persistent learner still improve on a strong observation-only correction when the latter can act immediately? [Every comparator, delay and activation rate](../tables/x24_observer.csv) · [Effect intervals and harm rates](../tables/x24_observer_effects.csv)

X32A used 6.72 million simulated actions, 199.3 CPU seconds and 276 allocated core-seconds. X33A used 6.144 million actions, 174.6 CPU seconds and 288 allocated core-seconds. Neither required a GPU or paid API purchase. Model and institutional costs are unpriced.

## Does the correction require an independent velocity reading?

The success of the live correction suggested that a second sensor was giving away the shift. X34A challenged that explanation on 32 further development devices with two paired starts each. We kept the physical state continuous and compared two measurement models. In the first, an angle error leaves velocity readings unchanged. In the second, a fraction corresponding to the change in angle error per unit time also enters the measured joint speed. If the angle error at frame t is b(t), this adds [b(t) − b(t−1)] / .02 to velocity. No initial offset step was added. A jump can therefore produce an extreme apparent speed for one frame. This is a limiting sensor model. Real encoders can filter the signal differently.

![When joint speed shares the angle error](../figures/x24_sensor_coupling.png)

| Change in fraction rewarded over 1,000 actions | Fixed motor 2 | Hour-budget standalone |
|---|---:|---:|
| Correction gain with independent speed | +.355 [.291, .420] | +.343 [.303, .385] |
| Correction gain with coupled speed | +.008 [−.010, .030] | +.000 [−.011, .010] |
| Paired difference of gains | +.347 [.283, .412] | +.343 [.301, .387] |
| Coupling effect on the unmodified motor | .000 [.000, .000] | +.007 [−.002, .021] |

This interaction makes a general deterioration in motor control a poor explanation for most of the effect. A sudden change in measured position looks more like a plausible movement when the measured speed also changes. The correction then loses the signal it depends on. Exact removal of the imposed interference restored mean work to .951 and .972 respectively. That reference used privileged information. All deployable responses were researcher-designed observation-only controls without persistent state. The same two motors were retained across these diagnostic studies.

**Failed alternatives.** Integrating discrepancies to recover gradual drift lost .349 [.285, .411] and .200 [.183, .221] on unchanged devices. Restricting integration to short windows also lowered the unchanged means to .704 and .755. The accumulated measurement error under unchanged sensing alone was large. These alternatives fail the stationary preservation check, so we will not expand either as a deployment candidate.

**Actual actuation changes.** We also changed motor strength during movement to either 85% or 115% of nominal. With the weaker setting the unmodified fixed motor lost .073 [.069, .077] and the standalone motor lost .414 [.388, .440]. With the stronger setting the corresponding losses were .000 and .043. This split is exploratory, on 23 and 24 devices with at least one start in each setting, with overlap between subsets. Correcting only the sensor jump does not compensate a weak actuator. The next question is whether a feasible command correction can restore this lost work when the robot already uses most of the available torque.

Intervals are pointwise 95% paired bootstrap estimates over devices with starts averaged first. We verified 6,156 trajectory and prefix identities, including restoration of the uncorrupted observation stream with the same actuator gain. The 5,120 episodes cost 5,120,000 simulator commands, 168.4 CPU seconds and 216 allocated core-seconds. No GPU or additional paid calls. [Outcomes and errors](../tables/x24_residual.csv) · [Contrasts](../tables/x24_residual_effects.csv) · [Paired interactions and gain subgroups](../tables/x24_residual_interaction.csv)

## Physical weakness and the value of knowing the gain

X36A applied actual gain changes to the two motors while keeping sensor offsets constant. We used 32 new development devices with two paired starts. The gains were 85%, 94%, 100%, 106% and 115% of nominal, either from startup or partway through movement. Each readout lasted 1,000 actions. A diagnostic inverted the known gain and clipped to the allowed command range. At a mid-run change we also restarted the motor or switched to the other one at the exact change time. This timing is privileged. The reference at nominal physical strength was run separately for each start.

At 85% strength from startup, the standalone motor scored .253 against .972 at nominal. Gain inversion recovered just .028 [.011, .044]. Using the other fixed motor throughout gained .583 [.568, .597] over the weak standalone. At 94%, the same alternative gained .251 [.239, .262]. At 115% strength, inverting the gain restored the standalone score from .887 to .972. Almost every action during weakening requested a value on at least one channel that could not be produced by exact inversion within the command limits. For the first four archived starts, during steps 401 through 1,000 the weak standalone averaged 9.63 radians per second in the desired direction and ran backward on 14.4% of the observed frames. The weak fixed motor averaged 18.00 and never reversed on those frames. Both had reached the threshold throughout that window at nominal strength. This small trace subset illustrates a loss of sustained rotation.

For a 15% mid-run weakening, switching from the standalone to the fixed motor gained .240 [.221, .258] relative to continuing. It still lost .046 [.034, .058] against always using that fixed motor. Restarting the original at the change lost .052 [.043, .061]. These paired intervals are pointwise 95% estimates over devices. We verified 4,352 prefix and reference identities in 3,968 episodes and 3,968,000 simulated actions. Simulation and the choice analysis below used 118.3 CPU seconds and 195 allocated core-seconds, no GPU and no paid API calls. [Actuation and command limits](../tables/x24_actuation.csv) · [Effects](../tables/x24_actuation_effects.csv) · [Four-start diagnostic](../tables/x24_actuation_detail.csv)

### A short deadline changes the decision

X36S reanalyzed these same development trajectories. We split devices in two and selected either one motor for the entire population or one for each true gain on the other half. We reversed the folds and averaged. For an equally weighted five-gain mixture, informed choice improved on a global choice by only .0045 [.0033, .0056] over 1,000 actions. At a deadline of 50 actions, this increased to .0616 [.0512, .1126]. For the inner three gain levels, the gains at 1,000 and 50 actions were .0075 [.0055, .0093] and .1095 [.0727, .1285]. Both selection rules were refit in each of 10,000 device bootstraps stratified by fold. These are exploratory comparisons among two available motors. A robot would have to learn which one to use and pay for the measurement. That cost could erase the advantage. A fresh test of that possibility is more informative than larger synthesis on severe weakness alone. [All deadlines and mismatched assignment](../tables/x24_choice.csv)

## A controller selector helps on a discrete benchmark and loses under continuous variation

We tested whether a program could choose between the same two motors from the last few starts. The researcher-designed selector received only the measured rotor velocity from the motor it chose. The deployment was deliberately brief, 50 new starts of 50 actions each. Every attempt, including exploration, counts. We compared both fixed choices, a single decision after the first start, periodic retries after poor rotation, and two confidence-based selectors with or without forgetting. We exchanged records within 16 pairs of devices and ran a separate fixed rule that knew the gain. The motors themselves always started cold. This is a test of choosing an existing program using experience. The selector was designed by the research team.

All laws used the same 32 development devices and initially fixed angle offsets. The discrete strength levels were 94%, 100% and 106%. The continuous laws sampled uniformly between the extremes or within 1.5% of nominal. In the two return conditions the gain changed after 12 to 18 starts and returned after 32 to 38. A new execution cannot depend on the previous physical state. We could therefore record both possible motor trajectories separately, apply each selector using only its chosen observations, then check 2,280 direct online replays on two prespecified devices. Every compared action sequence matched. Each readout used a fresh start and could not update the record.

| Mean online reward | Standalone | Fixed 2 | Decide once | Periodic retry | Discounted confidence | Confidence without forgetting |
|---|---:|---:|---:|---:|---:|---:|
| Discrete | .152 | .142 | .239 | .217 | .226 | .235 |
| Uniform | .002 | .152 | .149 | .122 | .136 | .146 |
| Narrow uniform | .002 | .153 | .151 | .123 | .137 | .148 |
| Discrete change and return | .158 | .146 | .183 | .216 | .191 | .178 |
| Continuous change and return | .003 | .151 | .148 | .120 | .133 | .145 |

Under discrete changes the periodic retry rule gained .0328 [.0166, .0485] over freezing its first decision and .0694 [.0428, .0952] over fixed motor 2. Its advantage over exchange was .0649 [.0395, .0923]. With continuous changes it lost .0278 [.0240, .0316] against freezing and .0303 [.0264, .0342] against fixed motor 2. Exchanging its record made no difference. The same controller that succeeded on nominal devices rarely achieved any work within 50 steps off nominal. This is an exploratory sensitivity test with 95% pointwise intervals over device pairs. The discrete benchmark can make repeated learning look attractive by placing substantial probability exactly at nominal strength.

X38 used 20,520 simulated episodes, 3,420,000 actions, 101.0 CPU seconds and 149 allocated core-seconds. No GPU or extra paid API use. [All methods](../tables/x24_switch.csv) · [Effects](../tables/x24_switch_effects.csv) · [Fresh windows](../tables/x24_switch_readout.csv) · [Transitions](../tables/x24_switch_change.csv) · [Update cost](../tables/x24_switch_cost.csv)

## X25 sample-size decision before any test draw

We fixed **128 new devices in 64 exchange pairs**. All 15 attempts produced eligible submissions. An additional pilot on four development devices ran 69,768 logical episodes across six laws and the full set of controls. It simulated 65,865 trajectories, reused 3,903 identical conditions and separately repeated 5,814 trajectories without the cache. Independent verification of the eight contrast estimates and action checks passed. No new held-out devices had been drawn at this decision.

The screening quantity was the estimated half-width of each adjusted interval at 64 pairs from device sampling alone. We used the standard deviation across the two pilot pair averages times the normal critical value divided by eight. The maximum across the eight contrasts was .00715, below the .02 expansion threshold. The allocation projections were 50.1 minutes for 128 and 100.1 for 256 on 24 CPU cores, including a 25% contingency. Two pilot pairs give a noisy variance estimate. Between-search variation can dominate the achieved precision. This decision cannot imply adequate power.

The three commitments below use SHA-256. They bind the selected executable archives, evaluation materials and analysis rules before the new draw. These identifiers permit a later audit against the private records.

| Commitment | Digest |
|---|---|
| Selected archives | `2fbe8b2caa3c2c0abd60bbadfa95ce9e0429154c1db311d84f30b41c21a08ab7` |
| Evaluation | `f4754b4a2405250d79e158efd42c91d426a058a01ff3dd1d49f823b2ec2dc35d` |
| Analysis | `00e961745054f8cd6ea1220a2f706396a7a9052b3a0e1d7e1a731646caa4b6d3` |

Discovery consumed 29,588,088 simulator commands and 1,056 CPU seconds across five allocations. One request failed. The pilot and verification took 39,784,500 commands and 1,731 CPU seconds, including the uncached pass. No new paid API services or GPUs. Agent-level price and token consumption remain unknown.

## Diagnostic questions from development

After locking sample size and the main decisions, we inspected the four development devices. Across drift, remount and combined conditions, the five standalone programs gained .0522 over freezing, .0054 over reset and .1317 over exchange. For the five inherited modules the respective differences were .0355, −.0028 and .0882. The two pair estimates against reset were −.0031 and .0140 for standalone and −.0009 and −.0046 for modules. With only two pairs these estimates have little inferential value. They do not enter the independent test.

On the combined condition, one program rewrote memory on every opportunity after its first record, yet only 1.04% of subsequent action sequences differed from the frozen record. This motivates two additional descriptive tests. The first separates the first 100 actions from the remaining 400 in each paid support episode. The second intervenes on new development trajectories. It clears the state every five episodes or replaces it with the calibration produced by a matched cold rollout of the preceding episode. The latter costs an extra trajectory and is a mechanism check. All 15 programs remain in the comparison, with separate arms for 500-action supports and a shortened 100-action deadline outside the original contract. We do not assume a solver can write a useful record early.

All 15 programs executed under both lengths in the four-device development check. We simulated 67,474 episodes and repeated 39,000 more with reuse disabled. Every repeated action sequence, score and memory fingerprint agreed. The pilot used 32,119,000 commands, 1,109 CPU seconds and 1,184 allocated core-seconds. No additional paid service or GPU was used.

## Does a longer history earn more work?

**Development study X43.** We tested all 15 stream discoveries on 24 new development devices in 12 pairs. On each device we ran 50 successive jobs under stationary noise, gradual drift and a change and return in both angle offsets and common actuator strength. Every command counted, including exploration. Job length was 500 as contracted or 100 as a separate stress test. The short arm actually ended the job and called the program's update after 100 actions. Its subsequent starts can therefore differ from the first 100 actions of a longer deployment.

![Effect of shortened deployments on memory comparisons](../figures/x24_depth.png)

| Full history minus comparator under combined changes | Standalone, 100 | Standalone, 500 | Module, 100 | Module, 500 |
|---|---:|---:|---:|---:|
| Reset every time | +.051 | +.011 | +.026 | −.003 |
| Freeze after one job | +.071 | +.046 | +.074 | +.037 |
| Exchange at every job | +.220 | +.131 | +.181 | +.078 |
| Clear at each five-job boundary | −.007 | ≈0 | −.004 | ≈0 |
| Latest cold estimate | −.023 | −.003 | −.018 | −.001 |
| Five independent fixed programs | +.094 | +.107 | +.073 | +.127 |

Against reset the deadline interaction, defined as the 100-action difference minus the 500-action difference, was +.040 [.005, .078] for standalone and +.029 [.011, .050] for modules. These are pointwise 95% intervals from 5,000 crossed resamples of pairs and entire search sessions. The observed unit is a device trajectory. Fifty starts are not fifty discoveries. Neither series demonstrates that much older experience is necessary. The latest cold estimate is the record from a matched reset rollout of the preceding job. It requires an extra simulated trajectory and is ineligible as a matched-cost deployment alternative.

The implementable five-job reset shows why this distinction matters. On short combined jobs, the standalone group gained .052 on the boundary where the rival had to start cold, then lost .022 on average across the other four positions. Net gain was −.007 [−.042, .018]. The short standalone group earned .405 overall and the modules .384. Positive differences against the mean fixed controls were uncertain at this deadline.

**Persistent failures.** We inspected 48 change or return windows per program. In two programs, AS32 and AM34, all ten jobs from the event fell below .20 in 7 and 9 windows respectively. The record remained unchanged throughout 6 of those 7 and 8 of those 9 windows. Neither program had such a run at 500 actions. Some other programs failed repeatedly while continuing to update. The events on a single device are related. These post hoc counts suggest that a deadline can interrupt reacquisition. A follow-up must hold the arriving state fixed and experimentally vary the opportunity to finish the update.

The full development run used 122,726,700 simulated commands plus 3,900,000 replay commands. The run, analysis and preceding pilot analysis used 4,333 CPU seconds and 4,537 allocated core-seconds. No GPU or additional paid API service was used. Model cost remains unknown. An auxiliary early-window analysis initially stopped on a missing dependency and then reproduced all eight full-window contrasts on the unchanged pilot. Its two processing jobs together used 1.4 CPU seconds.

[All comparisons](../tables/x24_depth_effects.csv) · [Individual policies](../tables/x24_depth_profiles.csv) · [Online totals](../tables/x24_depth_totals.csv) · [Recovery](../tables/x24_depth_change.csv) · [Deadline interactions](../tables/x24_depth_duration.csv) · [Failure windows](../tables/x24_depth_stalls.csv)

## X45 prospective single-handoff test

The previous exchange control repeatedly replaces the state with its peer's record. A single wrong record could have a shorter-lived cost. At an unannounced boundary after five 500-action jobs we will exchange records **once**, allow independent subsequent updates and measure ten further jobs. Compare correct retention, one-time clearing, repeated exchange, repeated clearing, freezing the first wrong record and a serialization control. Independent fixed programs receive the same starts. The 30 archived attempts span five searches per contract for standalone, inherited module and fixed, separately for stationary and changing development. All use the original five-minute discovery budgets. This comparison changes several aspects of development together and cannot identify the effect of a single instruction.

The test uses **256 new devices in 128 pairs**, with matched clean and noisy stationary conditions. The four-device pilot reproduced all 13,200 logical episodes with reuse disabled. The largest estimated simultaneous device-only half-width at 128 was .0262, exceeding .02. The conservative projection for 256 was 19.7 minutes on 16 cores. The pilot and checks used 12,028,500 commands, 419 CPU seconds and 453 allocated core-seconds. Two pilot pairs are insufficient for a power claim.

The primary outcome is the mean fraction of rewarded actions in the nine jobs after the initial handoff job. Within each adaptive contract compare the two discovery cohorts on the reduction in loss relative to their own undisturbed trajectory and on absolute post-handoff work. Require both gains above .05 and both simultaneous lower bounds above zero. Four tests use two-sided 98.75% intervals and 50,000 crossed resamples of device pairs and whole search paths. The initial disruption, later recovery, effects by donor distance and comparisons with fixed feedback are secondary. An agent can avoid loss by ignoring memory, so a recovery result alone cannot establish learning. No transfer rule is affected.

| SHA-256 commitment before device sampling | Digest |
|---|---|
| All 30 archives | `931b4aa93452bdca7ee9bc387e1a1ea2c3aeb6a79f4ad4a26a12908b7fa8e326` |
| Evaluation | `d2a65f50a6b3dda46b77afeaaa330dbde8dc1355520df248882148f8d5777841` |
| Analysis | `871780aee612f68fe7043693f86b2cd97d751f7f55993b6c6195280389af3e2d` |

## After a single wrong record

We assigned the wrong device record once, then let each controller write its own record for every remaining job. Spin programs developed on stationary devices continued to lose over two thirds of the available reward for nine more jobs. Programs developed with changing devices recovered much more of their unperturbed score. This design tests the ability to recover from a wrong record. A separate within-program comparison is needed to establish a benefit of retaining a good one.

![Response to one or repeated wrong records](../figures/x24_handoff.png)

**Population.** All 30 five-minute programs were included, five per role and development regime. Each pair encountered the same starts under clean readings and under .008 rad start scatter with .004 rad sample noise. We averaged laws within devices. Support and subsequent jobs each cost 500 actions. The exchange took place at job six without an indicator or outcome bit. The four primary outcomes exclude that first disrupted job. Below, each entry averages the following nine jobs. S indicates a standalone program. M inherits a frozen motor.

| Development | Role | Uninterrupted | Exchange once | Exchange every job | Clear once | Reset every job |
|---|---|---:|---:|---:|---:|---:|
| Stationary | S | .8413 | .1656 | .1656 | .8410 | .8021 |
| Changing | S | .8483 | .8325 | .6933 | .8485 | .8265 |
| Stationary | M | .8906 | .1348 | .1348 | .8907 | .8807 |
| Changing | M | .8577 | .8571 | .7671 | .8576 | .8531 |

**Registered contrasts.** The loss is the difference between the uninterrupted and single-exchange columns. A high score after exchange matters because a controller with little competence can have little left to lose. Both requirements passed for both roles, with 50,000 crossed bootstrap draws over the 128 device pairs and whole discoveries, and 98.75% simultaneous-family component intervals.

| Advantage of changing-device discovery | Reduced loss | Absolute score after exchange |
|---|---:|---:|
| S | +.660 [.563, .741] | +.667 [.516, .771] |
| M | +.755 [.704, .797] | +.722 [.657, .774] |

No device was worse on mean loss reduction in either role. Mean absolute score declined on 0% of devices for S and 0.8% for M. Omitting a single discovery changed the four estimates by at most .052. The two fixed-feedback families scored .8031 and .7807 on the same jobs for stationary and changing development respectively. They do not receive records.

**Recovery and its limits.** Leaving the original wrong record frozen yielded .692 and .767 for changing S and M, near the repeated-exchange results. The initially disturbed programs therefore gained from the opportunity to replace the record. In contrast, clearing once yielded .849 and .858. The available evidence favors discarding an untrusted record over exchanging it. Even after ten jobs, action sequences differed from the undisturbed replay in 80.6% and 89.1% of changing S and M trials. Functional recovery can occur without exact return to the original action sequence.

The actual cost including the handoff was 3,375 and 3,780 lost rewarded actions out of 5,000 for stationary S and M. For changing S and M it was 147 and 47. Two consecutive jobs above 80% reward were never achieved within these ten jobs in 92.9% and 92.7% of stationary cases after the exchange, versus 7.7% and 1.4% in the changing groups. The five changing standalone paths varied from −.001 to .061 in residual loss. The apparent recovery of the average hides meaningful exceptions.

**A distance check.** At offset distances below .2, .2–.4, .4–.6 and .6–1 radian, the persistent loss for stationary S was .394, .692, .777 and .822. Corresponding losses for changing S were .026, .021, .005 and approximately zero. The 21, 63, 34 and 10 pairs were assigned to these bins by physical distance. A smaller discrepancy may evade correction. This secondary pattern requires a new intervention controlling direction and size.

**Checks and cost.** The evaluator checked 844,800 logical episodes. It ran 692,738 episodes for 346,369,000 commands plus 3.30 million commands of uncached verification. A separate pass verified state lineage, sham identity, all four primary contrasts and bootstrap limits to within .0026. The simulation used 9,855 CPU seconds and 10,800 allocated core-seconds. Analyses added 8.8 CPU seconds and 23 allocated core-seconds. No additional model calls during deployment, paid API purchase or GPU. Discovery inference costs remain unknown.

**Limits for review.** Development regimes differed in environment access and task descriptions, and programs share a coding platform. We cannot isolate a single training ingredient or generalize five searches to all model families. A transient wrong record simulates an information error. A physical device replacement can also change control difficulty. Would a low-cost consistency check outperform a deliberate reset when actual changes are infrequent?

[Registered results](../tables/x24_pulse_primary.csv) · [Controls](../tables/x24_pulse_summary.csv) · [Individual programs](../tables/x24_pulse_programs.csv) · [Time courses](../tables/x24_pulse_responses.csv) · [Mismatch distance](../tables/x24_pulse_distance.csv)

## Fifty jobs under changing dynamics

**What does a second update buy?** Both adaptive families delivered more work than reusing only the first record. Neither established the prespecified advantage over reset and robust fixed control. This distinction matters because the first estimate goes stale. An effective controller can also start from scratch on every job.

![Adjusted comparisons in the continual main test](../figures/x24_continual.png)

**Held-out experiment.** We kept all 15 five-minute searches exposed to changing environments, five each from scratch (S), on the historical motor (M) and without persistent state (R). Each program ran on 128 new devices in 64 exchange pairs. Each device experienced six paired schedules. Fifty 500-action jobs contributed all 25,000 actions per schedule, including identification and failed starts. Programs had nine sensor readings and up to 128 persistent numbers. There was no outcome signal or model call. Separate 1,000-action evaluations at seven checkpoints operated on copies. Hidden conditions, starts and rollout outcomes stayed outside the coding context.

For the primary measure we gave equal weight to smooth drift, abrupt remount with return, and remount with changed actuator effectiveness. We required gains above .01 and a positive lower bound for each of four controls. Two-sided 99.375% intervals use 50,000 crossed bootstrap draws across whole device pairs and discovery sessions with Bonferroni adjustment for eight comparisons.

| Continuous minus alternative | From scratch | Module |
|---|---:|---:|
| Frozen at one | +.0597 [.0142, .0982] | +.0427 [.0097, .0713] |
| Reset every job | +.0096 [−.0090, .0403] | −.0015 [−.0247, .0234] |
| Replace every job with a peer record | +.1302 [.0266, .2440] | +.0801 [.0185, .1334] |
| Robust fixed control | +.0689 [−.0405, .1579] | +.0893 [−.0075, .1589] |

Both contracts passed the frozen and exchange comparisons. Neither passed the other two. The mean retained score was .8263 for S and .8466 for M. Starting over on every job achieved .8167 and .8481. On 17.2% and 62.5% of devices respectively, reset beat continuous memory after averaging over discoveries. Two of five programs per role lost to their own resets. Omitting one S discovery at a time gave effects from −.00054 to +.01424. The discovery sample limits precision even when a device-only interval is narrow.

| Schedule | S work | S minus reset | M work | M minus reset |
|---|---:|---:|---:|---:|
| B0 clean stationary | .8533 | +.0228 | .8583 | +.0043 |
| B1 noisy stationary | .8444 | +.0210 | .8573 | +.0046 |
| B2 drift | .8333 | +.0093 | .8491 | −.0036 |
| B3 remount and return | .8322 | +.0095 | .8534 | +.0008 |
| B4 remount and gain change | .8134 | +.0101 | .8374 | −.0018 |
| B5 outside the discovery range | .7718 | +.0410 | .7272 | +.0220 |

Only B2–B4 enter the primary average. B1–B5 have .008 rad between-start scatter and .004 rad reading noise. B2 uses sinusoidal drift of .04–.10 rad with periods of 50–90 jobs. Remounts begin at indices 9–17 and reverse at 31–40, counting from zero. B4 and B5 also resample shared actuator effectiveness in [.94, 1.06]. B5 magnitudes of .35–.4725 rad exceed the discovery range. Its nominally larger retention gain comes with more failures. This is a deliberate stress test.

**Recovery and return.** At the first abrupt remount S fell from .8465 across the preceding three jobs to .6967, then .8060 on the next job. At return it fell from .8472 to .7078, then .8102. The analogous M sequences were .8593, .7675, .8464 and .8568, .7719, .8468. The fraction missing two consecutive jobs with at least .80 reward in the following ten jobs was 8.8% and 11.6% for S at the two changes, 2.2% and 1.3% for M. A return to familiar dynamics still carried an immediate penalty. The data leave storage and retrieval of an earlier regime unresolved.

**Repeated work and new starts.** A job with fewer than 20% rewarded actions counts as a failure for this diagnostic. S averaged 20,657 rewarded actions and .241 failed jobs in 50, versus 20,417 and .863 after resetting. M averaged 21,166 and .047 versus 21,204 and .065 after resetting. Equal-weight fresh-start scores at 0, 1, 2, 5, 10, 20 and 50 supports were .875, .901, .896, .901, .886, .893 and .893 for S. For M they were .920, .920, .923, .921, .917, .917 and .918. Normalized trapezoidal area was .893 and .918, versus .886 and .922 from reset. These longer fresh-start episodes answer a different question from the stream. In the window table the column for change from one compares the same condition to its own one-support evaluation. The primary frozen comparison instead uses the same physical job at each time.

**Stronger alternatives.** Averaging the five robust programs gives .7574, but one scored .8837, higher than every adaptive program's primary mean. That observation is retrospective. A deployable choice needs independent development-only selection. The unchanged historical controller scored .1493. Parameter-aware correction on that motor scored .8141. Observation-based calibration every job, once, alternately and after a low observed velocity count scored .7868, .4858, .7867 and .7832. The informed reference has a limited control law. Gains over it need not imply better parameter estimates.

**Mechanism.** One standalone discovery changed its numerical state after every support and nevertheless changed only 3.2% of action sequences relative to its frozen first state over jobs 3–50. Its benefit over freezing was .0011. One other standalone program gained .0502 over reset while two lost .0089 and .0076. Exact action agreement, threshold counts and early work help separate memory use from meaningful improvement. [Early-work analysis](startup_memory.md)

**Verification and cost.** The run covered 2,232,576 logical episodes, 2,103,539 executed episodes and 1,166,150,500 main commands plus 3,264,000 verification commands. Independent reconstruction checked 5,814 replay episodes and all eight primary contrasts. Independently sampled interval limits differed by at most .0022. Simulation, inference checks and the prefix analysis used 37,357 CPU seconds and 39,080 allocated core-seconds. No GPU or new API purchase. Model costs remain unknown. [Accounting](economic_analysis.md)

**Next scientific question.** Would shorter jobs increase the importance of the initial benefit enough to compensate for disrupted jobs? Compare to erasing the record after short intervals, a development-selected fixed rival and a program explicitly given a short deadline during discovery. No dynamic result can reopen the stationary transfer tests.

[All estimates](../tables/x24_continual_effects.csv) · [Individual programs and resources](../tables/x24_continual_programs.csv) · [Online performance and fresh-start area](../tables/x24_continual_totals.csv) · [Readouts](../tables/x24_continual_windows.csv) · [Changes and recovery](../tables/x24_continual_change.csv)

## Shorter opportunities changed the result

In a separate [100-action trial](startup_memory.md) both families exceeded their reset and one-record controls on independent devices. Their deployment claim still failed against the robust family. A five-job clearing schedule was competitive. Because the same programs were designed for longer episodes, we propose a new independent comparison between explicit 100-action and 500-action discovery contracts. The shorter experiment also has more restarts per simulated second and different primary schedules. Comparing the sizes of its effects to the earlier 500-action effects is descriptive.

## Controlling the size of a mismatch

The single-handoff study suggested that a small offset discrepancy might persist longer because it fails to trigger correction. Distance in that study was observational. A larger displacement could involve entirely different receivers. We tested this explanation on 48 new development devices in a controlled experiment.

![Write frequency and later reward deficit](../figures/x24_radius.png)

**Design.** Fix the recipient, physical starts and sensor noise. The recipient lies within ±.05 rad on each axis. Create a different five-job history using offsets displaced along a random direction and its opposite at .025, .05, .10, .15, .20 and .30 rad. Transfer its last record once, then give the recipient ten 500-action jobs with normal writes. Include an undisplaced record and a one-time clear. The same 20 adaptive programs cover two roles and two discovery environments. Both directions were averaged within each device. Pointwise 95% intervals use 10,000 crossed resamples of recipients and five whole discoveries per cell. These are exploratory checks.

| Discovery conditions | Role | Difference in first-job write probability, .10 minus .30 | Difference in loss over jobs 2–10, .10 minus .30 |
|---|---|---:|---:|
| Stationary | S | .000 | −.411 [−.518, −.305] |
| Stationary | M | .000 | −.472 [−.537, −.405] |
| Changing | S | −.335 [−.521, −.150] | −.001 [−.029, .020] |
| Changing | M | −.154 [−.290, −.029] | +.003 [−.001, .008] |

The larger discrepancy elicited more writes in the changing cohorts. For S the initial deficit was .085 at .10 rad and .168 at .30 rad. Their later losses were nearly equal at .021 and .022. In M, the smaller mismatch had a slightly larger later loss in all five programs, but the interval includes zero. The proposed reversal in persistent damage did not reproduce clearly. Different responses across programs and the narrow central range limit interpretation. Exact action agreement with the undisturbed trajectory on job ten remained about 20% for changing S and 14% for changing M at .30 rad. Performance alone cannot establish that the original state was restored.

**Audit and next question.** All 16,400 pilot episodes were repeated. The main run checked 196,800 episodes and 240 saved trajectory segments, with 98.4 million commands plus 2.05 million replay commands. Main simulation and analysis used 2,875 CPU seconds. Pilot and checks added 459 CPU seconds. No GPU or paid model call. Is restoration needed at all when different actions produce equivalent work? A future intervention could test changed sensor reliability independently of device mismatch.

[Radius response](../tables/x24_radius_response.csv) · [Every program](../tables/x24_radius_programs.csv) · [Matched differences](../tables/x24_radius_contrast.csv)

## Can a program retrieve an earlier setting?

When a device returns to earlier dynamics, a controller might retrieve an older calibration or simply identify the new conditions again. The comparison requires matching the intervening experience. On separate development data we are crossing two initial regimes with two possible destinations. After five jobs in either regime, both histories encounter identical intervening physics, restarts and noise for 1, 5 or 15 jobs. We then evaluate the two programs on exactly the same returning conditions, in both directions. Equal physical inputs can still produce different actions.

The ten original stream programs will run at 100 and 500 actions. We measure work through the intervening period, on the first return, over five returning jobs and in an additional fresh readout. Controls include a single frozen record, a history begun cold in the intervening setting, reset, once-only clearing, fixed feedback and classical calibration. A diagnostic with externally identified old records tests whether a saved record could help if it were accessible. A stale record that impairs work during the intervening period is an alternative explanation for a return advantage.

On four pilot blocks, all 31,344 logical episodes matched a separate uncached run on actions, records and work. The two passes cost 17,060,800 simulated commands. The next 24 blocks are developmental. These trials cannot unlock the transfer endpoint.

## Better on return, worse in between

**Development result.** Each of 24 independent physical blocks had three settings. We crossed two possible five-job histories with two destinations, holding the intervening conditions, starts and noise fixed. Each setting independently combined two offsets uniform on ±.35 rad and an actuator gain between .94 and 1.06. We added .008 rad restart scatter and .004 rad reading noise. We tested all five standalone and five modular stream discoveries at both lengths, together with fixed and calibration references. The short sequence is outside the original 500-action discovery contract. These switch frequencies are experimental probes.

![History matching and work through the intervening job](../figures/x24_history.png)

For a return to A, the familiarity contrast is work after A, B, A minus work after C, B, A. The second direction returns to C. We average directions within a physical block. A second contrast uses an empty record on return. We also charged work during B. Both the intervening job and first return contribute 100 actions to the two-job comparison. In the latter analysis we used 20,000 resamples of whole blocks and discoveries, jointly across contrasts. Intervals are exploratory pointwise 95%.

| Rewarded fraction, short jobs | Standalone | Module |
|---|---:|---:|
| Familiar minus different history | +.121 [.020, .253] | +.101 [.006, .236] |
| Familiar minus reset on return | −.017 [−.112, .077] | −.047 [−.172, .074] |
| Carry minus reset during B | −.120 [−.206, −.041] | −.114 [−.216, −.027] |
| Two jobs versus two resets | −.068 [−.142, .0002] | −.081 [−.169, −.010] |

All ten discoveries lost work on the two-job point estimate. At the original 500-action length, the familiarity differences were smaller and uncertain, +.033 [−.010, .089] and +.008 [−.010, .029]. With 15 intervening short jobs the first-return advantages were +.071 [−.014, .215] and +.016 [−.019, .069]. The original analysis used 10,000 crossed draws. We preserved its separate intervals and verified twelve first-return contrasts during the follow-up.

**What survived?** In 39.6% of standalone and 27.9% of module histories the first short intervening job left the old record exactly unchanged. Those trials contributed .117 and .093 to the mean familiarity differences. Trials that changed the record contributed .004 and .008. These are contributions over all trials. They do not estimate the causal effect of retaining the record because update behavior is itself an outcome. Two programs accounted for much of the difference. Each kept the old record in 46 of 48 directions. In both, the history contrast was about .34 while the average across the intervening job and return fell slightly below two resets.

The informed diagnostic that restores the correct saved record at return gained .091 [.021, .170] and .065 [−.011, .146] over starting cold. Recognizing that the setting returned is part of the unsolved problem. A controller that never acquired B may appear to remember A. No conclusion about selective retrieval follows from this contrast alone.

**Cost and integrity.** The 24 blocks used 46,239,500 physical simulator commands plus 2,350,800 verification commands. The pilot, study and checks used 1,929 CPU seconds. No GPU or additional paid API consumption. The numerical traces verify state assignment, frozen records and non-updating final tests. [Each discovery](../tables/x24_return_programs.csv) · [Methods](../tables/x24_return_arms.csv) · [Paired effects](../tables/x24_return_effects.csv) · [Intervening jobs](../tables/x24_return_bridge.csv) · [Joint work](../tables/x24_return_debt.csv) · [Per-program contributions](../tables/x24_return_burden.csv)

### Prospective falsification on independent physical settings

We designated AS32 and AM34 from these development findings. We will change the length of B alone, leaving warm and return jobs fixed at 100 actions. Use identical action prefixes at B and two fresh non-writing starts per return. For each case there are four proposed checks. The short familiarity advantage exceeds .05, it shrinks by more than .05 with 400 extra actions, exact persistence decreases by more than .10, and the short two-job score falls at least .02 below two resets. Require each corresponding two-sided 99.375% interval to clear its practical margin, eight checks in total. The latter requirement may fail even if more time changes the stored state. The cases were selected on development data. Further evidence will be conditional on these programs, with all other discoveries reported descriptively. We will publish the sample-size decision before opening the independent draw.

## Independent return study locked at 256 triples

**Before the independent draw.** We selected AS32 and AM34 for their unusually large development effects. This follow-up tests a proposed mechanism in those two fixed programs on new dynamics. The remaining eight adaptive discoveries, all five fixed discoveries, the historical motor, a classical observer and a parameter-aware correction are included for comparison. The experiment cannot establish a discovery success rate.

Five warm jobs and two alternative fresh return starts each have 100 commands. Only the intervening job changes length, with either 100 or 500 actions. Each of the two possible warm histories runs at both lengths with the same starts and disturbances. Verify the first 100 actions and scores match exactly. Both directions share the same three independent settings and travel together with both return starts and durations. No test-time update occurs on a return readout. The extra 400 commands are a diagnostic expense.

A 12-triple engineering pilot reproduced 10,560 episodes without reuse and verified 456 matched prefixes. The largest block standard deviation among the eight contrasts was .4330. At 128 triples the projected simultaneous normal half-width was .105, above the .04 planning trigger. A conservative projection including verification came to 5,344 allocated core-seconds, below the resource ceiling. We therefore committed to 256 independent triples. The corresponding projected worst half-width remains about .074. This choice does not guarantee detection of all practically relevant effects.

Use 50,000 bootstrap draws of intact triples for eight two-sided intervals at 99.375% each. To replicate the whole proposed pattern in a case, all four lower limits must exceed .05 on the short familiarity effect, .05 on its decline with more time, .10 on the reduction in unchanged records, and .02 on the two-reset advantage in matched short-job work. Require all observations and independent reconstruction. No early stopping on performance. Descriptive family comparisons also resample whole discoveries.

**Commitments.** The controller manifest digest begins with `22debc337c1639d2` and the simulator, protocol and analysis digest with `d83cceaf4207218e`. The engineering pilot and two checks used 109 CPU seconds and 167 allocated core-seconds, including 2,356,400 simulator commands. The pilot is excluded from the 256 triples.

## Independent result on 256 triples

**All eight prespecified contrasts passed.** A familiar setting elicited much better return performance than a different history did. In these two selected programs, the effect largely disappeared when the intervening job allowed time to update. Counting both short jobs, clearing the record twice earned more work. These are conditional results for two deliberately chosen programs on fresh physical settings.

![Matched history after intervening at two lengths](../figures/x24_return_test.png)

The return to A always used the same physical settings and starts. The comparison crossed histories beginning at A or C, and symmetrically evaluated return to C. Only the length of the common intervening setting B varied. Both warm-up and returning jobs ran for 100 actions. Each returned to two fresh readouts. We averaged the alternative starts before calculating the two-job score. The two readouts are repeated measurements of one opportunity.

| Positive quantity required by the prediction | Margin | AS32 | AM34 |
|---|---:|---:|---:|
| Familiarity advantage after short B | .05 | .343 [.309, .376] | .308 [.277, .339] |
| Reduction in advantage with longer B | .05 | .235 [.200, .271] | .299 [.267, .332] |
| Reduction in unchanged records | .10 | .621 [.563, .680] | .844 [.793, .890] |
| Two resets minus carrying state on two short jobs | .02 | .046 [.023, .069] | .050 [.030, .071] |

These are two-sided 99.375% intervals from 50,000 shared bootstrap resamples of complete independent triples, adjusted across eight outcomes. Each lower endpoint had to exceed its prespecified margin. The two-reset advantage was negative for 34.4% and 32.0% of triples respectively. The average effect leaves substantial variation.

**The apparent paradox.** On the short intervening job, AS32 earned .173 with the earlier record versus .392 from reset. On the familiar return it earned .507 versus .380. The gain on return did not cover the earlier loss. AM34 earned .114 versus .312 on the intervening job and .412 versus .314 on return. Keeping the earlier record unchanged was common after 100 intervening actions, 98.0% and 89.6%. After 500 actions the corresponding percentages were 35.9% and 5.3%. At that longer duration AM34 retained only a .009 familiarity advantage.

**Alternative explanations.** State identity is observable here because we freeze all code and explicitly serialize the entire persistent record. In both cases the short-job familiarity contrast came almost entirely from trials that left the earlier record intact. The extra 400 actions change the observations available and the time to update. The experiment cannot attribute every change in score to a single internal step. The extra actions also cost time. This is a diagnostic intervention outside the original 500-action discovery contract. The result does not establish that resetting is generally preferable.

**All ten discoveries.** Over five standalone programs the short familiarity effect was +.129 [.038, .243] and the two-job effect of carrying versus reset was −.100 [−.168, −.033]. The five modules showed +.079 [.006, .197] and −.120 [−.233, −.015]. Every adaptive program had a negative mean two-job effect. These pointwise 95% intervals resample whole discoveries and physical triples. These same discoveries informed the previous development work. Only the physical settings are independent.

**Audit and costs.** Every one of 9,728 matched intervening prefixes had identical commands and early rewards. The independent calculation checked 81,920 invariant readouts and reproduced all eight estimates, adjusted intervals and decisions. We executed 198,072 episodes with 23,698,400 commands, plus 1,760 full reruns with 206,400 commands. Identical records allowed 27,208 additional logical readouts without extra simulation. The complete independent study and verification cost 1,336 CPU seconds and 1,876 allocated core-seconds. No GPU or added API use. [Eight primary tests](../tables/x24_history_tests.csv) · [Individual trajectories summarized by program](../tables/x24_history_programs.csv) · [Family estimates](../tables/x24_history_family.csv)

### Will the effect survive new discoveries?

Before the first deadline-specific solver attempt, we assigned a separate replication to all 60 new discoveries. No return score can affect the original deployment study. Use a separate bank of 256 new triples with only 100-action jobs in the primary comparison. A one-job interruption remains a stress schedule. For standalone and modular programs in each deadline contract, test the familiarity advantage and the two-reset advantage. Both estimates must exceed .02 with a positive 99.375% lower limit to replicate the pattern in that group. Use 50,000 crossed draws of the ten whole discovery blocks and the physical triples. Report all signed block comparisons and Holm-adjusted sign probabilities under symmetry. Include every attempt without performance filtering. Fixed feedback and classical observers remain controls. The key review question is whether training the discovery process on the actual job length removes the loss in the intervening setting.

## Can an earlier recovery trigger prevent long runs of failure?

A missed update can preserve an old setting until it becomes useful again. We expected earlier recovery to reduce this problem on short jobs. We changed a single timing constant in separate copies of the two previously studied programs. We checked that the rest of each executable's syntax stayed unchanged and that early actions matched. This is a researcher intervention. It adds no independent discoveries.

After a four-block verification pass, each of 48 new development blocks contributed three matched 15-job sequences. Jobs lasted 100 commands. The first setting persisted, changed for one job, or changed for five jobs before returning. The change followed five initial jobs. Both settings had independent actuator offsets and gain, with noisy measurements and actions. All seven timing choices and a reset of the original program shared starts and innovations. Each timing choice received equal weight over the three schedules. We selected the most rewarded actions, counting all 1,500 opportunities per sequence. A miss means fewer than 20 rewarded actions in a job.

![Recovery timing and consecutive misses](../figures/x24_trigger.png)

| Outcome | Standalone | Module |
|---|---:|---:|
| Original work fraction, all schedules | .4457 | .3955 |
| Earliest timing | .1889 | .2682 |
| Best by work, latest timing in both cases | .4472 | .4034 |
| Change versus original, 95% interval | +.0016 [−.0005, .0044] | +.0079 [.0063, .0095] |
| Selected minus reset, sustained change | +.0036 [−.0159, .0233] | +.0173 [−.0080, .0421] |
| Extra misses versus reset over 15 jobs, sustained change | +1.81 [1.21, 2.40] | +1.60 [.79, 2.44] |

**Why the mean hides risk.** Under the sustained change, the original programs had five misses in a row somewhere in 39.6% and 60.4% of blocks. Earlier choices 4 and 5 respectively reduced those rates to 6.25% each. Yet both lost work on average across schedules. The latest triggers left streak rates at 39.6% and 56.3%, compared with 0% and 2.1% for reset. In that regime the selected versions earned less than reset in 52.1% and 35.4% of blocks. A short timeout can also interrupt an effective launch. These summaries do not establish which events caused each change.

The estimates use 20,000 whole-block bootstrap draws with pointwise 95% intervals. Selection on the same development blocks can exaggerate gains. No independent performance claim follows. The verification and development runs used 37,440 logical jobs, 2,828,800 distinct simulation commands and 360,000 replay commands. The original studies remain unchanged. [All settings](../tables/x24_repair_grid.csv) · [Paired contrasts and harm](../tables/x24_repair_effects.csv)

**Next decision.** Compare a failure-sensitive intervention to controls with equal opportunities on new settings. A fixed early trigger failed to dominate. Should the primary criterion charge a run of missed jobs separately from total useful work?

## How often can a device change before calibration becomes costly?

We have frozen a development study using the ten changing-environment discoveries and five fixed controls. Over 21 successive jobs, the evaluator draws an unannounced replacement after each job with probability 0, .02, .05, .10, .25, .50 or 1. A new assembly gets independent offsets and actuator effectiveness, with restart and measurement noise present throughout. These rates describe sensitivity under an engineering scenario. They are not field estimates.

Before each decision the evaluator copies the prior state and runs both possibilities on identical starts. Only the sampled branch affects subsequent state. Each potential outcome has a matched cold trial. If C(h) and J(h) denote the mean advantages over cold for keeping the device and replacing it, the expected benefit over 21 paid jobs at switch probability h is 20/21 × ((1 − h)C(h) + h J(h)). The first job starts cold in both arms. Histories change with h. A threshold computed at one rate cannot be transported to another without checking those histories.

Compare the actual sequence and this conditional estimate for 100- and 500-action jobs. Include frozen first, exchange, fixed control, periodic clearing, online classical calibration and an informed reference. The pilot uses two pairs. It must pass a comparison to independent execution with no alternate branch before expansion to 24 new pairs. Detection of a physical change and the ability to reuse a record are separate questions. Protocol fingerprint `4c472a939c9b0391`.

## Replacement pilot and two failed checks

The four-history implementation pilot exercised all 16 frozen programs and the two horizons, including classical and informed controls based on the historical motor. It executed 80,623 jobs and reused 9,985 identical computations. A separate unbranched pass repeated 21,168 jobs and exactly reproduced the committed paths. Total cost was 30,699,500 actions including the repeats.

The first check wrongly assumed that equal recipient histories imply identical exchange trials. Across 420 comparisons with different donor histories it found 322 divergences. Every one involved a different input record on the exchange arm. After including the partner history, 38,868 shared-history checks and 67,200 record links passed. A separate bootstrap shape assertion stopped the first statistics pass before it could report an interval. We corrected the number of resamples and checked their weights. Independent integer counts then reproduced 196 arm summaries, 224 margins, 28 paired branch summaries and 140 program summaries. The raw pilot trajectories are unchanged.

These two independent pairs establish computational feasibility only. The measured cost, with a 40% reserve, projects about 27 minutes on 16 cores for the development comparison. The new 24 pairs are separate. No transfer gate changes.

## Frequent device changes can reverse the value of memory

We evaluated 48 independent development histories in 24 exchange pairs. Each took 21 paid jobs. Every program saw both lengths and each of seven replacement rates on common random draws. A replacement drew independent joint offsets and actuator effectiveness. The five standalone and five modular discoveries were trained on changing 500-action jobs. The shorter deadline is a stress test outside their development contract. We also ran all five fixed discoveries and raw, classical and informed versions of the original motor. At every transition, a separate simulation evaluated the other possible device on the same start. It could not modify the realized state.

**Gain from retention over clearing every job.** Entries are extra rewarded actions per 100, including the common cold start. We integrate over the present replacement draw, averaging over earlier histories generated at each rate. The pointwise 95% intervals use 20,000 crossed resamples of 24 physical pairs and five searches per role. These seven risks are coupled, and all comparisons are exploratory.

| Replacement probability | Standalone, 100 | Module, 100 | Standalone, 500 | Module, 500 |
|---|---:|---:|---:|---:|
| 0% | +8.35 [3.49, 13.06] | +5.62 [1.38, 10.39] | +1.88 [0.15, 3.89] | +0.22 [−1.60, 2.25] |
| 2% | +6.28 [1.93, 10.96] | +4.70 [1.14, 8.37] | +1.52 [−0.16, 3.73] | +0.23 [−1.66, 2.39] |
| 5% | +4.99 [0.51, 9.80] | +3.25 [0.45, 6.24] | +1.12 [−0.71, 3.62] | +0.02 [−1.98, 2.27] |
| 10% | +2.42 [−2.56, 7.38] | +1.57 [−1.31, 4.58] | +0.20 [−2.35, 3.29] | −0.61 [−2.47, 1.45] |
| 25% | −2.99 [−9.60, 3.01] | −2.96 [−7.24, 1.13] | −2.15 [−6.03, 1.36] | −1.95 [−3.96, 0.25] |
| 50% | −7.90 [−14.74, −1.19] | −7.51 [−13.64, −1.39] | −5.17 [−10.83, −0.21] | −3.99 [−6.97, −0.97] |
| 100% | −15.17 [−22.85, −6.38] | −14.32 [−24.14, −4.50] | −11.08 [−19.69, −3.58] | −7.86 [−12.76, −2.78] |

![Separating the benefit of continuity from the cost of a new device](../figures/x24_hazard.png)

**Why a fixed break-even probability is misleading.** For short jobs, standalone retention gained 8.77 points on a continuation after stable history and lost 15.41 on an unexpected replacement. Substituting those into a static formula gives 36.3% indifference. But after histories generated with 25% risk, continuation gained only 1.19 and replacement lost 16.14. The implied one-job indifference probability was then 6.9%. The actual 25% run lost 2.95 points. At 50% risk the mean continuation effect itself became slightly negative. Even a job with unchanged physics can inherit an obsolete record. Observing a crossover in sample means does not locate a precise population threshold.

**Realized controls.** With a 10% chance per transition on short jobs, standalone retention achieved .383 against .359 reset, .308 frozen after one and .398 clearing every five. Modules achieved .373, .357, .299 and .377. Fixed feedback, classical calibration and informed correction achieved .311, .263 and .355. The informed correction uses the historical motor. It has no upper-bound interpretation. At 50% risk the actual effects against reset were −8.55 and −8.16 points, even though updating beat freezing by 5.52 and 5.72. In both groups 47 of 48 history means were lower with retention than with reset. At zero risk the full versus frozen differences were only +.52 and +.06 points. Some individual searches were nearly insensitive at every rate.

### What happened immediately after replacement?

An additional exploratory alignment used 34 isolated changes on 26 histories in 19 pairs at 10% risk. We selected change indices 4 through 16 with no other change within three jobs in either direction. This alignment was chosen after inspecting failures. All five searches per group contribute to each physical event. A miss means work below .20.

| Short-job work | Previous | Changed | Next | Two later | Three later |
|---|---:|---:|---:|---:|---:|
| Standalone retained | .425 | .210 | .293 | .342 | .372 |
| Standalone reset | .379 | .372 | .343 | .360 | .361 |
| Module retained | .369 | .209 | .335 | .305 | .348 |
| Module reset | .354 | .379 | .366 | .322 | .355 |

The event-aligned losses at the change were −.162 [−.259, −.060] and −.170 [−.296, −.052]. Across 170 program-event combinations per group there were 23 and 20 four-job miss streaks, compared with four and two under reset. In 15 and 17 of the streaks, respectively, the record stayed byte-identical through all four jobs. Their frequencies have wide uncertainty and the combinations share physical paths. The matched 500-action jobs produced no four-job miss streaks. On one common short-job sequence, a standalone program that kept the record earned only seven rewarded actions across four jobs. A second standalone program changed its record at the first failure and reached 76 rewarded actions on the next job. Different motors limit this comparison. A changed record alone cannot establish recovery.

The study used 967,057 separate executions and reused 120,239 exact matches. Another 10,584 independent replays brought the cost to 295,105,300 actions. Checks reconciled 417,220 common history comparisons, 806,400 state links, 196 control summaries, 224 margins, 28 paired fork summaries and 140 program summaries. Including the event analysis, the study used 8,942 CPU seconds and 9,687 allocated core-seconds. No GPU or extra paid calls.

[Controls](../tables/x24_hazard_arms.csv) · [Contrasts](../tables/x24_hazard_margins.csv) · [Forks and uncertainty](../tables/x24_hazard_forks.csv) · [All programs](../tables/x24_hazard_programs.csv) · [Event windows](../tables/x24_hazard_windows.csv) · [Individual event summaries](../tables/x24_hazard_paths.csv)

### How much of the past do we need?

Before reading the replacement results, we fixed a second diagnostic on the same development inputs. Start from cold at each possible previous job and replay the intervening history with the same physical conditions. For each of the final eleven jobs, compare the whole history against 0, 1, 2, 5 and 10 previous jobs. Separately score executable periodic clearing over all 21 jobs. Only the periodic strategy can be run directly without reconstructing alternate histories. This design adds no independent settings. The pilot reproduced 20,160 original outcomes with their state and action fingerprints and checked 73,920 history links. Protocol fingerprint `76f947dcb99840e5`.

For review, should a deployment claim require evidence that a long history helps beyond one recent calibration? Should the model of replacement frequency be supplied by the operator or learned from past behavior? The present simulations do not determine either quantity in the field.

## Older interactions often change the actions. How much work do they add?

To test whether updating benefits from more than the last calibration, we reconstructed every possible cold starting point in each 21-job history. Starting d jobs back, we let the program act, observe and update for those d jobs. Holding physical settings and disturbances fixed still lets changed actions change subsequent evidence. This gives 231 different job and history-length combinations per path. We used the same 24 development pairs as the replacement study, all five discoveries in each adaptive role and four rates. No new independent evidence is claimed.

The table uses the same last eleven jobs at every depth. Amounts are extra rewarded actions per 100. The second column within each role measures what the rest of the history adds beyond one recent job. Intervals are pointwise 95% from 20,000 crossed resamples of whole pairs and searches.

| Replacement risk, 100 actions | Standalone one recent vs cold | Full vs recent | Module one recent vs cold | Full vs recent |
|---|---:|---:|---:|---:|
| 0% | +8.04 | +0.37 [−0.76, 1.61] | +5.78 | +0.29 [−1.06, 1.75] |
| 10% | +5.67 | −4.26 [−11.07, 0.44] | +3.29 | −2.65 [−7.89, 0.59] |
| 50% | −4.65 | −4.99 [−10.64, −0.73] | −5.95 | −3.24 [−8.26, −0.03] |
| 100% | −16.53 | +0.30 [−0.70, 1.44] | −15.94 | +0.51 [−0.15, 1.53] |

![Full compared with one and five recent jobs](../figures/x24_suffix.png)

On stable short jobs, the complete history produced a different action sequence from the recent-job intervention in 80.3% of standalone and 98.0% of modular cases. The average extra work was under .4 percentage points in both. At 10% risk, three standalone and four modular searches lost work on average with the full history. Two particularly fragile searches lost 16.6 and 12.2 points. At 50% risk, even the recent-job state hurt both groups against cold. At 100%, earlier calibrations could be consistently unhelpful at several different depths. The difference between two harmful conditions can be close to zero.

Across both lengths, two roles and four rates, none of the 16 pointwise intervals for full minus one recent job lay entirely above zero. Two lay below zero. The largest positive mean was .51 points. With five searches per group and many correlated contrasts this does not establish equivalence or a universal limit on history. The upper limits still admit useful effects in some settings. [All depths and periods](../tables/x24_depth.csv) · [Signed increments](../tables/x24_depth_steps.csv) · [Every discovery](../tables/x24_depth_programs.csv)

**What one robot can actually execute.** The one-recent-job intervention requires a separate cold history for each readout. One deployed robot can instead clear its state at fixed intervals and keep the result between clearings. Over all 21 paid short jobs at 10% risk, clearing every third job achieved .400 and .380 compared with .383 and .373 under uninterrupted updating. The same three-job rule lost to uninterrupted memory when the assembly never changed and lost to clearing at every job at 50% risk. This comparison motivates choosing a period on separate data.

The main test and its audit reconciled 887,040 job-history combinations and exactly matched 241,920 outcomes from the preceding experiment. The study ran 675,235 distinct jobs plus 2,880 repeats. Including the separate pilot and checks, the total was 222,753,900 actions, 6,767 CPU seconds and 7,317 allocated core-seconds. No additional paid API or GPU use. This is a measurement intervention on earlier discoveries. We need a new set of programs to assess generality.

### When should a robot clear memory?

We specified a comparison between 21 fixed intervals and 21 observation-only rules, selected separately at each deadline. The latter use motion in a completed job to decide whether to clear before the next one. Cross-fitting holds out entire physical pairs. A second analysis also excludes the evaluated program from rule selection. A matched control uses the peer's clear times, preserving the total number of resets at each position. Only an explicitly informed reference is told about physical changes. We weight 0%, 10%, 50% and 100% replacement histories equally. This is a deliberate stress mixture, without a field-frequency estimate.

For a retrospective comparison, U(i,j) counts work when starting cold at i and retaining through the job immediately before j. The best partition over j jobs satisfies F(0) = 0 and F(j) = max over i < j of F(i) + U(i,j). A reset severs the incoming state. Physical starts and disturbances are exogenous to prior actions. This establishes a ceiling only for binary clearing among these programs on these jobs. It cannot be executed without future outcomes. This use of [established partitioning and reset ideas](literature_review.md) is a researcher-designed diagnostic. No program received these instructions during discovery.

A simple gate must add more than one point against both tuned periodic timing and matched peer timing in the average of both roles before an independent trial is justified at a given deadline. Short exhaustive fixtures covered 6,138 schedules. The implementation pilot independently recovered 320 optima, 14,400 schedule scores and 6,720 donor controls. Protocol fingerprint `3e2fa48502fb7df1`. For review, is there an operational reason to expect information from more than the previous job under independent replacement?

## A motion-based reset rule failed to improve on a tuned period

The two families of 21 options each used the same verified histories. Each of four folds held out six physical pairs at all four rates. The rule at each deadline was chosen using all ten programs on the other 18 pairs. The test here is still development analysis. The 0%, 10%, 50% and 100% turnover rates receive equal weight across histories, so half the weight lies on deliberately severe conditions.

![Tuned clearing, information about changes and retrospective schedules](../figures/x24_clear.png)

| Information available | Work at 100 actions | Work at 500 actions |
|---|---:|---:|
| Carry continuously | .3198 | .7861 |
| Clear every five | .3333 | .7937 |
| Tuned fixed period | .3551 | .8196 |
| Motion-based decision | .3551 | .8145 |
| Use peer's timing | .3551 | .8140 |
| Know only the underlying rate | .3813 | .8221 |
| Know which jobs have a new device | .3973 | .8267 |
| Know both current scores | .4415 | .8533 |
| Know every future score | .4517 | .8567 |

**The apparent tie was complete.** On short jobs the fitted period and the motion rule both cleared all 20 times. Thus the timing intervention also had no variation. A zero-width difference in this setting says nothing about the usefulness of sensing when it changes a decision. On the longer jobs the motion rule cleared 14.62 times on average. Relative to tuned timing it lost .51 points [−.96, −.08]. Relative to matched peer timing it gained only .05 [−.10, .21]. Seven of ten discoveries did worse with the monitor than with the tuned period. Excluding the assessed program from training as well as the physical fold gave a short-job difference of −.87 [−2.10, 0.00] versus the fixed period. Neither deadline cleared the one-point gate against both alternatives. We will not promote the speed-only rule to independent testing.

**What was missing?** On short jobs a period selected knowing only the rate gained 2.61 points over the motion rule. Receiving an immediate change notification gained 4.21 [2.26, 6.29] over the tuned period. Given both possible scores at the current job, immediate greedy decisions already reached .4415. Looking ahead through all remaining opportunities added another 1.01 points [.63, 1.43]. No robot had these scores. These computations restrict the intervention to clearing or retaining the same state at job boundaries. They cannot tell us what a different controller could achieve.

Uncertainty uses 20,000 pointwise paired resamples of the 24 physical pairs and the five discoveries in each role, keeping the chosen rules fixed. Results can be optimistic when interpreting a selected family across different mixtures. An independent backward calculation matched all 3,840 optima and checked 172,800 scores, 3,379,200 choices and 80,640 partner assignments. Each candidate family used 80,640 schedule evaluations, with no further physical simulations beyond the charged history table. Including the pilot, scheduling analysis used 17.7 CPU seconds and 43 allocated core-seconds. No GPU or paid API.

[All controls](../tables/x24_clear.csv) · [Contrasts and uncertainty](../tables/x24_clear_effects.csv) · [Program outcomes](../tables/x24_clear_programs.csv) · [Candidate families](../tables/x24_clear_candidates.csv) · [Fold decisions](../tables/x24_clear_choices.csv)

### Can several cold starts reveal whether a device is likely to stay?

The next engineered readout uses consistency across several early calibration records made by each original program. It pays for those jobs in the 21-job total. After the initial observations it selects how often to clear. The comparison tests 21 settings and 21 unconditional alternatives with matched initial lengths. We will also test borrowing only the decision from a separate history with the same underlying rate, or with an independently assigned rate. In both cases the working record stays on the recipient device. If a donor sharing only the rate suffices, a gain could reflect learning how often the setting changes.

This proposal required inspecting how the programs represent calibration, and has a separate authorship label. It is limited to controllers with that representation. The deployment validation repeats actual sensor-only control and checks each action and record against the simulator reconstruction. Before an independent trial, require a mean gain exceeding one point over both tuned periodic and unrelated-rate timing with positive pointwise lower limits. Protocol fingerprint `1285b7366abb4d56`. Should this class of adaptation be valued if the operator already knows the replacement rate?

## Early calibration consistency predicted turnover in development

A robot can agree with a second robot about whether to retain a record, even when the numerical values they should retain differ. We tested this possibility with a hand-designed monitor on five existing standalone and five modular programs. It observes the agreement of successive calibration reports on early jobs, then decides how often to start over. This requires knowing what those reports represent. The monitor does not have access to rewards, true physics or change notifications.

![Decision frequency and paired work differences](../figures/x24_agreement.png)

These are the same 24 development pairs used to investigate reset timing. We kept the four rates, both deadlines, paired members and all programs together when leaving out each physical fold. Selection among 21 monitors maximized work on the other three folds. Controls included 21 periodic schedules, 21 unconditional alternatives with early cold jobs and a single-comparison monitor. All 21 jobs count. In a separate sensitivity analysis the evaluated program was also left out of selection. Intervals below are pointwise 95% from 20,000 resamples of whole pairs and discovery IDs within each role, conditional on the fitted rules.

| Comparator | Work difference at 100 actions, points | At 500 actions, points |
|---|---:|---:|
| Tuned period, here always reset | +1.38 [+0.33, +2.48] | +0.03 [−0.33, +0.40] |
| Unrelated-rate donor decision | +2.95 [+1.74, +4.10] | +0.95 [+0.45, +1.51] |
| Same-rate donor decision | −0.07 [−0.28, +0.11] | −0.04 [−0.15, +0.05] |
| Just one comparison | +0.13 [−0.29, +0.61] | +0.33 [−0.15, +0.85] |
| Change announcement | −2.84 [−4.18, −1.55] | −0.67 [−1.28, −0.07] |

With independent donor rates, the decision to clear came from another member at each of four possible rates with equal weight. These assignments preserve the overall number and timing of resets. Both donor comparisons leave the robot's own numerical record in place. Shared risk appears to explain much of the decision benefit. We cannot infer equivalence from a small difference on development data.

At 100 actions, mean work was .3689 vs .3551 for the tuned period. One of ten programs and 16.7% of the 48 physical histories did worse after averaging over rates. Job failures below .20 rose by .37 per 21 [−.03, +.81]. When the true rate was .5, the rule lost 1.42 points [−2.84, −.43]. At 500 actions, five programs did worse, and the gate failed. The short-horizon advantage over reset persisted at 1.32 points [+0.33, +2.34] with program exclusion. The result is a candidate for testing with new settings. It does not establish that more history than one comparison matters.

**Checks and costs.** Independent score reconstruction covered 80,640 schedule choices per family. We reran 42,240 cold jobs, then ran the sealed selected programs through 80,640 jobs. Decisions, action fingerprints, work and updated records matched across 3,840 deployments. Peak persistent state was 64 numerical bytes. Mean action time was 1.82 microseconds inside the program. An initial pilot failed in worker initialization before simulation. We preserved its charge and checked unchanged policy fingerprints after the repair. Including pilot runs and that failure, the study added 39,936,000 physical commands, 1,731.9 CPU seconds and 2,076 allocated core-seconds. These counts exclude the charged history table from the preceding study. No GPU or additional paid API use. Model cost remains unknown.

[Overall results](../tables/x24_readout.csv) · [Paired effects](../tables/x24_readout_effects.csv) · [Programs](../tables/x24_readout_programs.csv) · [Candidates](../tables/x24_readout_candidates.csv) · [Decisions](../tables/x24_readout_choices.csv)

### Prospective test of the turnover explanation

The design was frozen before any new draws, fingerprint `3e33be9eccc9f1e2`. Test the short-job monitor using the first three paid cold jobs and the same ten frozen programs. The mean turnover probability is .4 in all three populations. One evenly mixes rates 0, .1, .5, 1. The second mixes .04, .16, .56, .84. The last assigns .4 to every history. Use 128 independent pairs with 21 fresh starts per member, conditional on a separate two-pair software pilot. The development SD across pairs was .0102 for the locked work contrast with reset. A planning half-width at 99.5% is .0025. The much larger .0189 standard deviation across programs limits generalization.

Ten paired tests use 40,000 whole-pair bootstrap draws with Bonferroni protection. The primary population of programs is fixed. Separately resample discoveries within role. For the widest mixture test superiority over reset, unrelated-rate decisions, numerical state exchange, a single comparison and robust fixed feedback, plus equivalence to a same-rate donor decision. Test superiority over reset and unrelated timing on interior rates. Test the change in advantage over reset between the widest and constant populations, and equivalence to a donor decision at constant risk. Require the lower bound above one point for material superiority, or the full interval within ±1 point for equivalence. Report work and missed jobs separately. Is an advantage in mean work worth pursuing when more jobs fall below the minimum useful threshold?

### Verification before the prospective draw

The design went public before the independent sample was generated. Two separate pilot pairs required 46,895 simulator runs of 100 actions, including 7,560 jobs under live observation-only decisions. We validated all live decisions, action sequences and record updates, and separately reconstructed 168 condition summaries, 324 program summaries and 20 adjusted intervals. The estimate of 16.1 minutes on 20 CPU cores met the 100-minute criterion. We sealed the programs, measurements and analysis at fingerprint `83b9f59fa9a2b063`. The pilot contributes no test observations.

### Reading the decision contrasts

Let S equal one if the robot keeps the third record and zero if it continues to clear. Let D be the difference between keeping and clearing, averaged over all 21 jobs, including the first three. H denotes the rate of replacement. For one frozen program the expected work gain is

$$
E[SD] = E[S] E[D] + \operatorname{Cov}_H(E[S|H],E[D|H]) + E_H[\operatorname{Cov}(S,D|H)].
$$

An independent donor at an unrelated rate estimates the first term. Using a donor at the same rate adds the second term. Using the robot's own decision adds the third. Conditional independence of the two physical histories at a fixed rate and for a given program is essential. The two decisions use separate measurements. We compute these comparisons within each program before averaging. This is the law of total covariance. It gives no assurance that the program represents a probability.

A separate secondary analysis was fixed while scores were still masked, fingerprint `a971d7a795a15b48`. It examines both work and missed jobs, including scenarios in which another miss costs the equivalent of up to two fully productive jobs. Such costs are assumptions. [Closest related work](literature_review.md)

## Independent result on 128 fresh pairs

**The decision transferred across devices with the same risk. The numerical record needed a closer match.** In the widest mixture, borrowing only the retain-or-clear decision cost 0.08 percentage points of useful work. The entire adjusted interval lay inside the ±1 point equivalence band. Keeping the local decision and transplanting the other device's numerical estimate instead cost 8.55 points. That second contrast measures sensitivity to a wrong record. The gain over clearing every time was considerably smaller.

![Three equal-mean populations and all ten prospective comparisons](../figures/x24_regime.png)

All numbers below are percentage points of work over 2,100 paid actions. Positive values favor the engineer-designed monitor. Each interval family uses 40,000 paired resamples and two-sided 99.5% intervals for ten comparisons. The primary family keeps all ten adaptive and five robust discoveries fixed. The sensitivity family also resamples independent discoveries within each role. Its small number of unique programs limits coverage. Rates and jobs within a pair stay together.

| Population and comparison | Difference | Adjusted interval, fixed programs | Adjusted interval, resampled discoveries |
|---|---:|---:|---:|
| Wide, reset | +1.42 | [1.13, 1.70] | [−0.00008, 3.01] |
| Wide, unrelated-rate decision | +3.07 | [2.90, 3.24] | [1.29, 4.58] |
| Wide, same-rate decision | +0.08 | [−0.04, 0.21] | [−0.08, 0.27] |
| Wide, numerical transplant | +8.55 | [7.93, 9.16] | [3.64, 12.86] |
| Wide, single comparison | +0.31 | [0.09, 0.56] | [−0.09, 0.85] |
| Wide, robust fixed portfolio | +5.89 | [5.40, 6.36] | [−8.87, 15.05] |
| Interior, reset | +0.35 | [−0.02, 0.72] | [−1.10, 1.86] |
| Interior, unrelated-rate decision | +2.18 | [1.94, 2.41] | [0.92, 3.26] |
| Uniform risk, same-rate decision | +0.03 | [−0.27, 0.32] | [−0.40, 0.48] |
| Advantage over reset, wide minus uniform risk | +3.45 | [2.98, 3.92] | [1.41, 5.57] |

The rate explanation cleared all three of its tests in both analyses. The extra early comparison did not clear one point. Neither the gain over robust control nor the gain over reset cleared the threshold when resampling discoveries. The barely negative endpoint on reset is sensitive to Monte Carlo variation around zero. It is well below the required one point. We do not infer a reliable advantage across new coding sessions.

**Why the mixture matters.** The wide, interior and uniform populations each replace the assembly with probability .4 on average. The monitor earned .3704, .3598 and .3367. Reset earned .3562, .3563 and .3569. With uniform risk the monitor lost 2.03 points [−2.45, −1.62], a secondary pointwise interval. With zero turnover, 97.5% of decisions favored retention and the monitor gained 6.24 points over reset. At half turnover it still chose retention 29.5% of the time and lost 2.14 points. The early decision may be useful when replacement risks vary widely across runs. These distributions give no estimate of that variation at a real installation.

**What failed.** Even in the widest mixture, the monitor averaged 6.09 missed jobs versus 5.67 with reset. The increase was .42 [.33, .50] per 21, using a pointwise pair interval. After averaging programs and rates within each history, 14.8% of histories lost work and 67.6% had more misses. Nine of ten programs gained mean work over reset, with program differences ranging from −1.18 to +4.99 points. The monitor changed 38.7% of action sequences. The three initial jobs used identical cold actions and were fully charged.

**Strong alternatives.** Full continuous updates earned .3203. Freezing after the first job earned .2845. Historical raw, classical online calibration and known-parameter correction earned .1031, .2585 and .3480. Announcement of each actual change earned .3988. Different motor bases preclude attributing all gaps to information. The fixed portfolio averaged .3116. Its highest individual score was .4978, above every monitored program in this study. This hindsight comparison cannot be used to select a program on the same bank. It motivates a new comparison selected exclusively on development, with independent validation. The 100-action deadline was outside the original discovery contract.

**Audit and cost.** We froze the analysis and software before the new draws. The 2,048 receipt blocks covered 483,840 live monitored jobs, with 2,924,261 actual executions across all branches. Identical inputs within an execution were reused. All 20 adjusted interval calculations, 168 condition summaries and 324 program summaries were reproduced independently. The monitor used 48 to 64 numerical bytes of persistent memory, averaging 2.05 microseconds per action and 2.70 per update in the wide mixture. Timings exclude simulation and transport. The pilot, test and audits used 297,115,600 physical commands, 10,196.0 CPU seconds and 11,888 allocated core-seconds. GPU use and additional paid API spend were zero. Inference prices remain unavailable. No previously closed study or transfer decision changed.

[All ten tests](../tables/x24_regime_tests.csv) · [Conditions](../tables/x24_regime.csv) · [Effects and harm](../tables/x24_regime_effects.csv) · [Individual discoveries](../tables/x24_regime_programs.csv) · [Discovery roles](../tables/x24_regime_roles.csv)

The retain column denotes the binary decision for the monitor and its decision exchanges. Other arms use their stated schedules. An announcement or a fixed motor does not estimate this binary choice. The memory columns describe numerical payloads, with program peaks averaged across histories. Review should address which estimand matters more for deployment, average discovery performance or the ability to select one strong controller on a separate development bank.

## Can the controller reconsider its decision when a job goes poorly?

The first monitor never revisited its choice. We tested a hand-designed alternative that requires agreement across a run of cold calibrations before retention. It can return to clearing when motion slows, then resume retention after enough new evidence. Selection used the same 24 physical development pairs, ten frozen adaptive discoveries, four rates and 21 short jobs as the earlier experiments. The independent evaluation was never used to fit these alternatives. The design was locked while that bank was masked. These are exploratory development results.

We compared 21 alternatives to 21 fixed periods. Each of four folds excluded a physical pair's entire history across rates and programs. We optimized either work or work less one fully productive job per miss. Other controls disabled the return to clearing, disallowed a second entry, or used one irrevocable decision at the same prefix length. A donor with the same risk supplied the entire schedule as another control. It preserves both the number and timing of decisions across the pair. Both robots continued to use their own records.

| Objective used to choose the rule | Mean work | Misses per 21 | Net gain over calendar | Net gain over matched donor | Net gain over one initial decision |
|---|---:|---:|---:|---:|---:|
| Work | .3685 | 5.97 | +.0134 | +.0030 | −.0011 |
| One extra job per miss | .3651 | 5.76 | +.0075 | +.0033 | +.0005 |

For work selection, the net difference versus a single decision at the same prefix length was −.0011 [−.0047, +.0030]. Under a penalty it was +.0005 [−.0140, +.0154]. Both failed the comparison with donor timing. Neither advanced. Disallowing any re-entry reduced work by .0036 [.0011, .0071] in the work-selected case. This looks favorable until the simpler one-time decision is included. Returning to cold reduced misses compared with disabling that exit by .41 [.13, .76], but the work-selected rule still missed .26 more jobs than clearing every time. This exceeded its .25 tolerance.

These results use 20,000 pointwise resamples of pairs and discoveries by role. There are few discoveries, overlapping development analyses and no independent validation of the new rule. The original three-cold alternative was previously selected on all these settings, so the comparison with it has an unequal selection history. All 80,640 schedules in the two candidate families and 42,240 held-fold control assignments passed an independent chronological check. The first pilot had a missing environment binding before any simulation. Corrected workers used identical program fingerprints. Recovering missing calibration records required 1,872,000 new physical commands including the pilot. All measurement and analysis jobs used 194.6 CPU seconds and 330 allocated core-seconds, including the failed attempt. No GPU or additional paid API use.

[Arms](../tables/x24_reentry.csv) · [Paired differences](../tables/x24_reentry_effects.csv) · [Per-program means](../tables/x24_reentry_programs.csv) · [Folds](../tables/x24_reentry_folds.csv) · [Full search](../tables/x24_reentry_candidates.csv)

The remaining scientific question is whether frequent decisions help when the rate itself changes within a deployment. This setting would differ from the fixed-rate study. No additional confirmation of the failed candidates is planned here.

## Next test of what changes after the first calibration

The new crossed grid suggests that the best startup action can change with the configuration even on the same physical device. We will keep the first calibration fixed and study what further deployment experience contributes. On separate development devices we compare ordinary independent resets with repeated settings at two levels of jitter, and a schedule where the settings change and later return. The narrow schedule is intentionally favorable to repetition. The angular velocity sensor lets a program reconstruct work without an extra reward signal. The program sees only the consequence of the action it chose. A counterfactual table is a development diagnostic, and any inference about live execution requires a direct replay and an independent draw. This is a researcher-designed test of contextual experience. Success alone would give no evidence of ongoing estimation of a hidden physical parameter. [Physical motivation](startup_memory.md)

## Learning launch choices while calibration stays frozen

The previous physical grids showed large reversals between starts. Could a short history of what worked identify good launch choices without changing the original calibration? We attached a researcher-designed learner to the development-selected fixed feedback motor. This method uses considerably more offline supervision than the original discovery. Its initial rule uses measured outcomes of all three launch choices on 1,024 crossed development starts. No reference solution, test start or hidden physical value enters the rule.

![Work after first calibration on independent and recurrent starts](../figures/x24_recurrence.png)

Each of 64 new development devices contributed one 100-action calibration, then 50 paid jobs of the same length. The two offsets from the first job stayed fixed. The controller could choose fresh within-job calibration, immediate launch using the previous record, or brief preparation with that record. The frozen comparator applies the same offline decision rule on each job without updating it. The learner can also remember outcomes on similar starting configurations. It receives the usual angular velocity observation after every action, including the last. This sensor lets it reconstruct the benchmark's work fraction. No explicit score or binary success bit was supplied.

On ordinary independent starts the controller saw a fresh unconstrained reset each time. Other schedules chose one of four initial settings at random and added independent Gaussian jitter to all three coordinates, redrawing invalid or contacting starts. We used .08 radians of jitter for the broad schedule and .01 for a deliberately repeatable stress test. For a fourth schedule, four new settings replaced the narrow ones on jobs 21 through 35, then the original set returned. The physical device stayed the same. Every job was credited at its observed work, including initial calibration. All 64 first jobs produced records and averaged .4755 work.

| Initial states | Current feedback | Frozen after first job | Continue learning | Gain over frozen, points | Extra misses per 51 |
|---|---:|---:|---:|---:|---:|
| Independent | .4871 | .5339 | .5339 | −.005 [−.080, +.065] | .00 |
| Broad jitter | .4889 | .5292 | .5384 | +.92 [+.09, +1.81] | −.80 |
| Narrow jitter | .4895 | .5319 | .5603 | +2.85 [+1.69, +4.19] | −2.11 |
| Narrow with a change | .4914 | .5303 | .5521 | +2.18 [+1.46, +2.93] | −1.53 |

All four device-pair folds chose the same fixed rule and the same history update from eight and twelve alternatives, respectively. Each fit excluded both devices and all four settings for the held pairs. The 95% intervals resample complete pairs 20,000 times with fitted rules fixed. They are pointwise development estimates. They omit refitting uncertainty and variation over motor discoveries. Only the two highly repeatable schedules passed the 1.5-point development rule against both frozen choice and current feedback. All earlier fixed-duration failures stand.

**What did it learn?** In the narrow condition the learner gained 2.24 points [1.44, 3.11] over erasing local records every five jobs and 4.20 [3.25, 5.21] over pooling experience without regard to starting pose. It changed 26.2% of action sequences versus freezing. About 29.7% of devices were worse. Gains over freezing fell to .57 points [−.32, 1.75] on the first five jobs after switching settings and reached 3.64 [2.22, 5.27] in the last ten jobs after return. On independent starts only .44% of sequences changed. The static rule itself gained about 4.68 points over the original motor there. Its advantage cannot be credited to later learning.

Two checks temper the interpretation. First, in the narrow condition the learner improved 537 individual jobs over freezing and hurt 251. In one inspected history, it replaced an immediate launch that earned no work with a preparation that earned 27 actions. Another choice on that device lost 16 rewarded actions. Second, importing the other device's history cost 2.85 points, almost the entire gain over freezing. The other device also used different starting settings. A mismatch of contexts alone could explain that penalty.

**Live verification.** The analysis began with a table of all possible outcomes. An independent check reproduced 38,400 chronological decisions under three update conditions and all 56 contrasts. We then ran the selected program directly in the observation-only execution process. All 12,800 follow-on jobs reproduced the action sequence, work, first event and bounded memory from the development analysis. This establishes feasibility on the same cases. The 76,582-byte program includes 71,738 bytes of fixed development data in its source. The mutable numerical payload peaked at 664 bytes. Its internal action and update timers averaged 5.41 and 22.76 microseconds, excluding process setup, simulator and transport. Development, pilots, independent checks and live replay used 5,086,400 actual commands, 401.4 CPU seconds and 518 allocated core-seconds. No GPU or paid API. Prior motor and grid acquisition are separate charges. Model cost is unknown.

[All alternatives](../tables/x24_recurrence.csv) · [Matched contrasts](../tables/x24_recurrence_effects.csv) · [Time course](../tables/x24_recurrence_time.csv) · [All fits](../tables/x24_recurrence_fit.csv) · [Selections](../tables/x24_recurrence_choices.csv)

### Next test of the information carried by a record

We locked a crossed comparison before any independent draw. Each of 64 planned blocks has two devices, two layouts of possible starting configurations and two independent histories per combination. A matched donor thus uses different calibration experience, jobs and start noise. The recipient always keeps its own calibration when receiving the other session's record. Independently changing just the device or just the layout can distinguish a record useful for familiar starts from one specific to the physical device. An intermediate jitter level of .035 radians tests the sensitivity to repeatability.

There are eight prespecified contrasts. Four compare updating to freezing at independent, broad, intermediate and narrow starts. The fifth compares the gains on narrow and independent starts. The final three examine the value of a layout match, a device match and the recipient's own history at narrow starts. We require a gain of at least one point and an adjusted lower bound above zero. Equivalence requires the entire adjusted interval inside ±1 point. The bootstrap resamples all eight histories of each block together and corrects for eight comparisons. Exact execution and analysis digests must be verified before evaluation. The protocol fingerprint is `d39d7f67b0dcea31`. This follow-up tests a single engineered controller and cannot establish independent discovery or transfer.

### Independent study of the source of useful information

The two-block software pilot verified 3,696 executions against the original motor and 16,000 links to donor histories. All 16 initial calibration jobs produced a record. The audit independently rebuilt the eight test statistics from outcome traces and reproduced all 320,000 resampled differences. Across 31,840 actual executions, the pilot and checks used 3,184,000 commands, 161.0 CPU seconds and 177 allocated core-seconds. No paid API or GPU. Reusing identical inputs reduced simulator work. The 32,640 logical jobs in the matched analysis include every paid calibration. These counts include no independent experimental evidence.

We froze the controller at `c8257acb45f9157d`, the physical design at `d39d7f67b0dcea31` and the qualified assessment at `e8a4ff470b1a822e`. Independent sampling follows public verification. The eight tests resample all sessions of 64 independent blocks together using 40,000 draws and 99.375% two-sided intervals. The first four estimate continued learning versus freezing after the first measurement. The remaining four compare the narrow effect with ordinary resets and then ask whether matching the layout, matching the device or retaining the original session adds work.

The observed narrow-condition half-width in development was about 1.25 points. With 64 independent blocks, doubling the number of blocks and adjusting eight comparisons suggests roughly 1.24 points if variability is similar and replication within a block adds no precision. That may leave a one-point equivalence test unresolved. We will retain all 64 blocks. The pilot projects about six minutes of parallel simulation with a 40% margin, excluding queueing and verification. These estimates do not cover different programs or hardware.

## Can experience replace the initial table?

The result depends on how often the robot sees a similar start. Here we vary the initial table while preserving the same motor, first calibration, three available launch choices and live learning rule. This is a development analysis of one engineered program. We tested whether a weak starting point could inflate the apparent value of memory.

![Offline table size and work on independent and recurring starts](../figures/x24_offline.png)

We used 64 development devices in 32 independent pairs, one charged calibration and 50 paid jobs of 100 actions each. Work is the fraction of successful actions over all 5,100 commands. A missed job has fewer than 20 successes. With no table the three choices have equal initial value and the original motor wins ties. Training subsets came from 16 fixed, nested orderings of intact physical grids. The averages at each intermediate size include every ordering. Two additional tie orders were tested without a table. Intervals are pointwise 95% bootstraps of the 32 pairs, conditional on this development bank.

| Starts | Fixed, independent | Updating, independent | Fixed, tight | Updating, tight | Tight gain [95% interval] |
|---:|---:|---:|---:|---:|---:|
| 0 | .4871 | .4878 | .4895 | .5414 | .0519 [.0362, .0683] |
| 16 | .4748 | .4754 | .4682 | .5306 | .0623 [.0528, .0717] |
| 64 | .4909 | .4916 | .4875 | .5390 | .0515 [.0419, .0611] |
| 256 | .5148 | .5154 | .5102 | .5491 | .0390 [.0314, .0467] |
| 1,024 | .5339 | .5339 | .5319 | .5603 | .0285 [.0169, .0413] |

One small table made performance worse on average. All 16 entries contribute to every prediction at this size. At tight starts, updating without the table approached full-table fixed performance, a difference of +.0096 [−.0044, .0250]. It still trailed full-table updating by .0189 [.0126, .0253]. The apparent learning gain rose to .1112 with a different default, yet this variant finished at .5358, below the original .5414. On broad and returning starts the no-table gains were .0320 [.0237, .0401] and .0416 [.0283, .0552]. On independent starts the same rule gained .0006 [−.0003, .0016].

### Does the record need actual local outcomes?

We re-ran decisions chronologically on measured development outcomes. Each executable variant saw the result of its chosen action only. For the other-device diagnostic, a simulator supplied the same choice's outcome on an unrelated device at the same job position. That intervention is unavailable during real operation. Binary and graded credit here both come from angular-speed observations. Neither receives an external task flag.

| Credited information | Tight, no table | Tight, full table | Independent, full table |
|---|---:|---:|---:|
| Actual work | .5414 | .5603 | .5339 |
| Whether 20 actions succeeded | .5211 | .5522 | .5342 |
| Sign against prediction | .5371 | .5440 | .5333 |
| Prediction itself | .4895 | .5304 | .5340 |
| Previous average for that choice across starts | .5027 | .5367 | .5333 |
| Other device and start | .4767 | .5156 | .5333 |
| Hold initial decision rule | .4895 | .5319 | .5339 |

With the full table and tight recurrence, actual local work beat binary credit by .0082 [.0034, .0136] and the across-start average by .0236 [.0163, .0311]. Actual work reduced misses from 7.53 to 5.42 per 51 jobs versus holding the initial decision rule. Even so, 19 of 64 histories lost work against that rule. Storing the prediction itself can change actions because nearby starts need not have the same prediction.

### A misleading permutation control

An unrestricted shuffle assigns the same number of each choice to random jobs within a history. On independent starts the full program beat this control by .0584 [.0546, .0622], even though actual updates added essentially nothing. The shuffle also removed useful information available before any outcome.

We therefore randomized choice placement **within the same original recommendation**, retaining counts and all physical exposures. We calculated the exact expected work under permutations, then independently checked it by cycling all possible shifts within each group. These are retrospective controls that use future choices. Let L be live work, F fixed work and S expected work with these restricted assignments. Then L − F = (S − F) + (L − S). The first term allows different counts and the second measures where those choices are used.

| Full table | Overall gain | Count term | Visit assignment [95% interval] |
|---|---:|---:|---:|
| Independent | −.00005 | −.00028 | .00023 [−.00038, .00088] |
| Broad | .00921 | −.00035 | .00956 [.00540, .01401] |
| Tight | .02847 | .01235 | .01612 [.00961, .02357] |
| Return | .02176 | .00093 | .02084 [.01499, .02707] |

On tight starts without a table the placement term was .0474 [.0347, .0606]. This supports a role for matching decisions to particular visits. It leaves open whether the valuable information concerns the physical robot or familiar starting configurations. The independently locked donor experiment addresses that question.

The two audits checked 1,331,200 offline-size decisions and 179,200 credit decisions plus 51,200 cyclic shifts. Together they cost 20.8 CPU seconds and 53 allocated core-seconds with no new physical simulation, GPU or paid API. Earlier measurements, candidate generation and model costs are additional. These repeated analyses reuse development devices and cannot count as independent replications.

[Table size](../tables/x24_offline_size.csv) · [Subset sensitivity](../tables/x24_offline_sequences.csv) · [Credit controls](../tables/x24_credit.csv) · [Accounting identity](../tables/x24_credit_parts.csv)

## Independent test on 128 devices and 128 layouts

**What did the record have to match?** On nearly repeated starts, the robot benefited both from recognizing the layout and from using a history produced by the same physical device. It could use a different session on that device and layout almost as well as its own. On ordinary independent starts the value of updating the record was within the prespecified equivalence range.

![Comparison of updates and independent donors](../figures/x24_fixture.png)

The assessment ran after verification of the public design lock in commit `f690547`. All 64 independent blocks were included. Each crossed two physical devices and two layouts of starting configurations, with two independent sessions per crossing. Each session paid for one 100-action calibration followed by 50 jobs of 100 actions. Each job counts its actual work. The 512 sessions are correlated. All eight comparisons below resample whole blocks, with 40,000 draws and two-sided 99.375% intervals. One point is .01 of available actions. The positive decision required a point estimate of at least one point and a lower bound above zero. Equivalence required the entire interval inside ±1 point.

| Updating versus keeping the first calibration and original rule | Fixed work | Updated work | Difference in points [adjusted interval] | Devices worse |
|---|---:|---:|---:|---:|
| Independent starts | .54477 | .54461 | −.017 [−.042, .007] | 40/128 |
| Broad, .08 rad | .53213 | .54174 | +.961 [.511, 1.477] | 42/128 |
| Intermediate, .035 rad | .53116 | .55161 | +2.045 [1.425, 2.704] | 21/128 |
| Tight, .01 rad | .52949 | .56209 | +3.260 [2.402, 4.189] | 15/128 |

The broad result fell short of the minimum effect despite excluding zero. The tight gain exceeded the ordinary gain by 3.277 points [2.420, 4.205]. The intervention altered 27.0% of follow-on action sequences at tight recurrence and 0.41% at ordinary starts. Independent starts still benefited from the first calibration together with the initial table, +4.48 points over the original motor [4.22, 4.75], pointwise. Comparing the complete program with the original motor would confound this initial advantage with later learning.

### The same device in a different setting

All donated records came from another session at the same point in its own history. Only prior outcome records changed. The recipient kept its own initial calibration. The two device and layout tests therefore compare independent donors in both arms. We measured the effect of reading that record at each job. The donor never learned from the recipient's outcomes.

| Source of record at tight recurrence | Work | Misses per 51 |
|---|---:|---:|
| Recipient's own history | .56209 | 5.03 |
| Independent history, same device and layout | .55957 | 5.16 |
| Same device, different layout | .52956 | 7.22 |
| Different device, same layout | .54813 | 5.97 |
| Different device and layout | .52967 | 7.21 |
| Erase local outcomes every five jobs | .53815 | 6.63 |
| No outcome records | .52949 | 7.23 |
| Original motor at every start | .49547 | 7.93 |

Matching layout on the same device gained 3.001 points [2.160, 3.908]. Matching device on the same layout gained 1.143 points [.671, 1.683]. The latter passed the locked decision, but the interval includes gains smaller than one point and 40 of 128 devices lost work in this comparison. The two contrasts are conditional on different matches. They cannot be added. Using one's own history instead of a matched independent record gained .252 points [.055, .459], positive and inside the practical equivalence band.

**Time and failure costs.** The first job after calibration produced identical results with and without updates. At tight recurrence the gap rose to 1.21 points in jobs 2 through 5 and 4.29 in jobs 41 through 50. A separate descriptive return schedule introduced new settings at job 21. The gain fell to .55 points over jobs 21 through 25 and reached 3.61 in the first five jobs back. This is consistent with reuse of local records. It does not isolate retrieval from a different distribution of task difficulty. The tight rule prevented 2.20 missed jobs per 51 [1.72, 2.71] relative to freezing. Relative to clearing every five it gained 2.39 points [1.95, 2.86]. These latter intervals are pointwise.

**Audit and limits.** All first calibrations produced a record. We checked 512,000 donor links, reconstructed all 320,000 primary bootstrap effects from action-level event traces and counted 1,044,480 logical jobs. Reusing identical histories, initial jobs and execution prefixes reduced this to 900,608 physical simulations, or 90,060,800 commands. Evaluation and checks consumed 4,083.7 CPU seconds and 5,232 reserved core-seconds. No GPU or paid API was used. At tight starts the live program averaged 3.28 microseconds per action and 11.39 microseconds per update. The largest measured payload was 344 bytes there and 664 across all laws.

This is one researcher-designed outcome rule on one selected, independently discovered motor. The thresholded velocity observation reveals the work objective. The repeatability stress tests have no measured industrial frequency. A device match shares both joint offsets and actuation strength. It could help through the value of observing past launches without improving the robot's estimate of either parameter. The next question is which physical change matters after conditioning on layout. Earlier transfer decisions remain closed.

[Eight locked tests](../tables/x24_fixture_tests.csv) · [All methods](../tables/x24_fixture.csv) · [Time windows](../tables/x24_fixture_time.csv) · [Secondary differences](../tables/x24_fixture_effects.csv)

## One measurement per job type or repeated refinement?

A local learning rule can face a stronger competitor that remembers one observation *for each relevant choice*. We changed how much each record can remember and kept the original way of recognizing a start. Each branch saw only its own chosen launches. The development comparison reuses the same 64 devices, 32 pairs, two initial tables and four recurrence laws as above. It does not enter the independent assessment.

| History, tight recurrence with full table | Work | Misses per 51 | Full minus this arm [95%] |
|---|---:|---:|---:|
| No outcomes | .5319 | 7.53 | .0285 [.0171, .0417] |
| First outcome per context | .5520 | 6.05 | .0084 [.0027, .0147] |
| Last outcome per context | .5441 | 6.77 | .0162 [.0107, .0227] |
| First outcome per choice in each context | .5552 | 5.91 | .0052 [.0002, .0106] |
| Last outcome per choice in each context | .5541 | 6.05 | .0062 [.0022, .0104] |
| Half weight on older outcomes at each visit | .5539 | 5.92 | .0065 [.0026, .0107] |
| One context only, accumulated outcomes | .5359 | 7.22 | .0244 [.0152, .0345] |
| Accumulate within up to eight contexts | .5603 | 5.42 | Reference |

Against first credit per choice, cumulative memory changed 11.8% of action sequences and lost work on 24 of 64 histories. About 30.8% of visits had records of two or more different choices in the full rule. The first two visits to each remembered context contributed zero difference by construction. Visits six through ten accounted for .0031 of the .0052 incremental work. Without a table, accumulation gained .0067 [.0010, .0128] over first credit per choice. On independent starts with the full table, keeping first credit alone in each context reproduced every cumulative decision.

**Decision.** We required at least a one-point advantage and a positive lower bound against both first-credit controls. The screen failed. Retaining several contexts appears more important here than repeatedly refining the same value. This result cannot establish equivalence, and eviction of the only context can itself explain the poor one-context result.

Pointwise intervals use 20,000 whole-pair bootstrap draws. A separate event-list implementation verified all 230,400 decisions and 600 aggregate checks. The analysis used 3.5 CPU seconds and 7 reserved core-seconds with no new simulator commands, paid API or GPU. A useful next test would give a fresh solver a recurring task without providing this decision structure. [All nine controls](../tables/x24_record_depth.csv) · [Visit order](../tables/x24_record_visits.csv)

## Prespecified split of actuation and encoder effects

To identify the physical contribution we will give each of 128 independent blocks one layout, two independently sampled gains in [.94, 1.06], two independent angle-bias vectors with coordinates in ±.35 radian, and two replicates of every crossing. All 1,024 histories face tight .01-radian jitter. This yields 128 independent layouts, 256 gains and 256 bias vectors. We predict that the common actuator response matters even when sensors have already been calibrated.

Each session pays for 51 jobs of 100 actions. The four donors use independent histories at the same job index on the same layout. They match both quantities, change gain only, change bias only or change both. We also compare live updates with retaining only the calibration and initial table. All these comparisons keep the recipient's calibration. A second, explicitly privileged run replaces its initial estimate with the fixed true encoder vector. The original calibration job, reading noise, transient errors and physical gain remain in that run. Only the measured setting can establish a usable intervention.

For each calibration setting there are four tests. Compare the matched replica with each of the three mismatches and compare live to holding after calibration. We will use 40,000 bootstraps of whole blocks and two-sided 99.375% intervals for these eight tests. A useful benefit requires a mean at least .01 and a lower bound above zero. The negative criterion is symmetric. Equivalence requires both bounds inside ±.01. Other cases remain unresolved. Distance bands and changes between the two calibration settings are descriptive. We will include every block. The earlier adjusted device-match half-width was about .005 on 64 blocks. With comparable variability, 128 blocks would give approximately .0036. This projection concerns the single tested executable.

**Software errors and validation.** The first pilot looked for a discarded update using the global job counter. The fixed-record control writes from its original local time on each job. We corrected the receipt check and reran the identical two pilot blocks. A second error used the contents of a record as an array index in the independent audit. We repaired that audit and rechecked the unchanged packet hashes without resimulating. All 9,456 unique executions matched direct motor replays. The audit reconstructed 9,600 follow-on choices, 6,400 donor links and 320,000 resampled effects. No pilot result contributes to the main study.

We measured 1,891,200 commands on the completed pilot, plus an estimated 3,500 to 7,000 on the interrupted run. Exact command accounting on that interruption is unavailable. All attempts and checks used 120.7 CPU seconds and 145 reserved core-seconds. We project approximately 11 minutes on 16 CPU cores including a timing margin, excluding queue and review time. No GPU or paid API. The design is `370109c747a61931` and the qualified analysis is `0f730c1b0b246bd1`. Independent sampling follows verification of this public deposit. [Conditional target question](transfer_followup.md)

## Which property of a device makes another session useful?

**Independent result.** After the initial measurement, continuing to collect outcomes improved work by 2.81 points on tightly recurring starts. Matching the actuator gain contributed a smaller 0.94 points when comparing independent histories. The latter effect is distinguishable from zero but missed the one-point advancement rule. We closed the [conditional Turn investigation](transfer_followup.md). Matching the donor's encoder offsets made little difference when the recipient kept its own calibration.

[![Effect of matching each property and relationship with difference in actuator gains](../figures/x24_property.png)](../figures/x24_property.png)

The experiment followed the preceding design on 128 new blocks. Each had four recurring start centers, two gains, two encoder vectors and two independently experienced histories for each combination. All comparisons use the same observation-only motor with the same static information from 1,024 offline starts. The learning rule was designed by researchers. A measured session uses its own initial calibration in every comparison. A replica has independently gathered outcomes on the same device and layout. Each alternative donor changes the indicated physical quantity while keeping the layout fixed. We compare two independent records so the benefit of exact replay of one's own history cannot enter the comparison.

| Difference in fraction of useful commands | Measured, adjusted interval | Evaluator supplies fixed offset, adjusted interval |
|---|---|---|
| Update minus hold after first job | +.02807 [.02055, .03630] | +.02728 [.01985, .03550] |
| Replica minus different gain | +.00937 [.00543, .01380] | +.01121 [.00689, .01618] |
| Replica minus different encoder offsets | +.00077 [−.00073, .00248] | +.00016 [−.00095, .00126] |
| Replica minus both different | +.00896 [.00509, .01345] | +.01163 [.00727, .01662] |

The eight intervals resample full blocks 40,000 times at 99.375% coverage each. Each history pays for 5,100 commands. One point means .01 work. Changing encoder offsets alone met the ±.01 equivalence rule in both settings. This does not establish that initial calibration is dispensable. Supplying the fixed offset increased the gain-match contrast by .00184 with a descriptive 95% interval of [−.00021, .00379]. The two classifications differ across the decision threshold. The contrast between them remains uncertain.

Updating scored .57856 versus .55050 with the initial record fixed. Missed jobs with fewer than 20 useful commands fell by 1.79 per history [1.37, 2.23] at pointwise 95% coverage. Updating harmed 20.3% of the 512 configurations when averaged over their two histories. Its advantage was zero on the first recurring visit, .00904 on visits 2 to 5 and .03584 on visits 36 to 50. The replica scored .57723 versus .56786 with a different gain. The difference amounted to .60 fewer misses per history [.40, .83], but 37.7% of configurations lost work. These descriptive rates reflect dependent observations within blocks.

The average benefit of matching gain rose from .00196 in the 43 blocks with a gap below .02 to .02535 in the 11 blocks with a gap of .08 or more. Larger gaps change the costs of choosing the wrong launch. The bands have different numbers of blocks. They cannot substitute for the overall test. A one-point benefit of matching both properties, seen in the previous sample, also failed to clear the threshold here.

[All eight tests and harm rates](../tables/x24_property_tests.csv) · [Scores and latency](../tables/x24_property_methods.csv) · [Distance bands](../tables/x24_property_distance.csv) · [Visits](../tables/x24_property_progress.csv) · [Change under informed calibration](../tables/x24_property_response.csv)

### How can earlier motion hurt?

We reconstructed which launch was used and when useful motion occurred in all 51,200 paired follow-on jobs per comparison. Matching gain changed 22.1% of choices. Of all jobs, 12.25% improved and 8.98% worsened. On changed choices the mean gain was .0432. Continuing to update instead of holding the first record changed almost the same fraction of choices, 22.0%, yet the mean gain on changed choices was .1302. Matching encoder offsets changed 17.6% of choices despite a near-zero net effect. A changed action is weak evidence of learning.

In the first favorable gain-match disagreement, the matched record led to motion at action 22 and the first useful action at 60, with 36 useful actions in total. The alternative first moved at 44 and earned none. In the first harmful disagreement, matching led to motion at 45 and zero useful actions. Its alternative moved at 22 and earned 11, still a missed job. In the second entire block, four of eight histories tied on aggregate work. Matches did not uniformly improve execution.

Across all blocks, a short preparation sometimes delayed movement but produced useful rotation sooner. Among the 1,923 jobs with preparation under the matched record and immediate reuse under the mismatched one, mean motion onset was 20.3 versus 13.4, while mean first useful action was 49.1 versus 60.0, counting absence as 101. This subgroup contributed .00295 to the aggregate gain. These are selected branches of a joint decision. They do not identify the effect of universally delaying movement.

The gain-match advantage comprised .00025, .00299 and .00613 of full work at commands 1 to 25, 26 to 50 and 51 to 100. The corresponding effects of updating were .00009, .00868 and .01930. Most useful actions arrived after the midpoint of these very short jobs. See the [20,000 whole-block pointwise intervals](../tables/x24_choice_windows.csv), [all ordered choices](../tables/x24_choice_edges.csv) and [early and late visits](../tables/x24_choice_visits.csv).

### Checks, cost and next test

All 1,024 measured histories and their informed counterparts completed. There were no failed initial calibrations. Independent checks reconstructed 409,600 donor links, 614,400 choices and 320,000 resampled effects. The separate action analysis reconciled every aggregate difference and verified exact action identity whenever the same launch was chosen. The main study and checks took 3,185.5 CPU seconds and 3,283 reserved core-seconds for 605,184 executions of 626,688 logical jobs. The choice analysis added 4.7 CPU seconds, eight reserved core-seconds and no simulations. Live action and update times averaged 4.20 and 13.56 microseconds respectively. Peak numerical payloads were 344 bytes live and 24 bytes with the initial record held. No GPU or paid API was used. Model inference prices remain unknown.

The next issue is discoverability. We verified a development interface on 40 profiles with 240 distinct starts. All 24,000 commanded observations agreed with a separate simulation and extra actions were rejected. This check used 48,000 commands including replay, 5.2 CPU seconds and eight reserved core-seconds. No new policy was evaluated in that check. At the twelve-hour review we will decide whether to commission a fresh comparison between autonomous, modular and robust discovery on recurrent jobs. Should a paper emphasize the ability to exploit measured recurrence, or require held-out benefit when start distributions are diffuse as well?

## Does the learner track changes or benefit from additional practice?

**Development evidence.** When the actuator changed, feedback from the changed robot gained .49 work points over the history that would have accrued under its original response. After the actuator returned to its original strength, the same comparison lost .70 points. The overall difference was −.05 points. The original rule and two alternative rules failed the predeclared development screen.

![Effects of physical feedback during and after a temporary change, and contrasts at different stopping times](../figures/x24_switchback.png)

### Why simulate the history that would have happened?

Freezing after the first measurement removes every subsequent update. It tests whether anything learned across later jobs matters. A program can pass by learning recurring starts, even if changes in actuation carry no useful information. Freezing just before an unannounced change still removes further practice. We therefore ran the identical executable in a second simulation in which the actuator remained constant. It experienced the same starting poses and reading errors, learned from its own selected outcomes and had as many visits as the real robot. We then scored its decisions on the robot with the temporary change.

More precisely, at job $t$ let $H_t$ and $H_t^0$ be the two histories just before the job, and $x_t$ the common observation at rest. Let $W_t(a)$ be the fraction of the 100 commands with useful rotation when launch $a$ is executed on the actual device. The difference is

$$
W_t(a(x_t,H_t)) - W_t(a(x_t,H_t^0)).
$$

Both histories use the same initial calibration. For a fixed launch the motor continues to use physical feedback throughout the current job. This paired contrast is exactly zero up to and including the first changed job. Later differences can arise from distinct prior actions and outcomes. The unchanged trajectory is a simulator diagnostic. A deployed robot cannot observe that counterfactual history.

### Design and results

After four separate software validation cases, we sampled 128 new development devices. The two actuator gains were independently uniform from .94 to 1.06. Their absolute gaps had median .0348 and quartiles .0174 and .0565. We kept the same noisy encoder setup and four recurring start centers with .01 radian scatter. Each robot paid for one initial measurement job and 50 more jobs. The first period lasted 12 to 18 visits and the changed period lasted 15 to 20, followed by a return to the first response. The live executable received only its sensor stream.

We computed work within each period on each device and averaged over devices. Intervals below are pointwise 95% estimates from 20,000 whole-device draws. Overlapping windows describe timing and cannot be treated as replications.

| Live minus continuously updated unchanged history | Work difference | Devices worse |
|---|---|---|
| First five changed jobs | +.00322 [−.00130, .00800] | 8.6% |
| Last five changed jobs | +.00586 [−.00328, .01522] | 21.1% |
| Whole changed period | +.00491 [.00078, .00917] | 26.6% |
| First five jobs back | −.00959 [−.01656, −.00255] | 25.8% |
| Whole return period | −.00698 [−.01186, −.00225] | 32.8% |
| All 51 paid jobs | −.00055 [−.00272, .00170] | 35.2% |

Across the full sequence the live rule achieved .56268 [.54456, .58063] work and missed 5.12 jobs [4.26, 6.03] at the 20-useful-command threshold. It beat keeping only the first calibration and static table by .02298 [.01591, .03039], yet beat a record frozen immediately before change by only .00172 [−.00080, .00438]. Clearing prior outcomes at both true transition times also cost .00606 [.00262, .00952] relative to live. Accurate change timing alone gave no guarantee of better work.

During the middle period live beat the pre-change freeze by .00482 [.00068, .00916]. With no change at all the corresponding gain was .00567 [.00207, .00964]. The difference between these effects was −.00086 [−.00515, .00339]. An improvement relative to a frozen record would therefore be ambiguous evidence for tracking. Our screen required a gain of at least .01 and a positive lower bound against both the pre-change freeze and the continuously updated unchanged history under changed actuation. Neither reached .01.

### Revised rules and failure analysis

We examined two additional rules with causal replay on the same trajectories, supplying each rule only the outcome of its chosen launch. One gives older local outcomes half their previous weight at every visit. The other clears an old estimate when prediction errors become large. During the change they scored −.00138 [−.00609, .00362] and −.00327 [−.00776, .00111] relative to the unchanged algorithm. Across stationary sessions the penalties were .00834 and .00726. Both failed the required .01 improvement and the limit of .005 stationary loss. The error rule raised at least one alert on 70.3% of unchanged sessions and 75.8% of changed ones. Even the apparently favorable discount result from the four-device validation set disappeared. We retained that discrepancy and made no further selection on the pilot.

The two histories chose different launches on 232 of 2,243 jobs during the change and 295 of 2,237 on return. Among the changed choices there were 120 wins and 96 losses in the middle, then 111 wins and 164 losses on return. In the first favorable disagreement, the live choice delayed motion from action 9 to 19 but reached useful rotation at 31 versus 88 and earned 61 useful actions versus 13. In the first harmful case the live choice reached useful motion earlier (41 versus 50) but sustained fewer useful actions (33 versus 48). On return, the first favorable case earned 24 versus 1. The first harmful one earned 10 versus 41. Looking at the first event alone would miss a failure to sustain useful motion.

[All methods and missed jobs](../tables/x24_switchback_methods.csv) · [Paired contrasts](../tables/x24_switchback_effects.csv) · [Interactions](../tables/x24_switchback_interaction.csv) · [Alerts](../tables/x24_switchback_alerts.csv)

### Cost, limitations and decision

The validation and main runs used 3,808,800 commands in 38,088 executions, 214.0 CPU seconds and 329 reserved core-seconds. No GPU, paid API or runtime model calls. Offline model cost remains unknown. Independent checks reconstructed all 12,800 follow-on choices in the development screen from measured trajectories and reconciled 115,200 decisions, 518 statistical checks and the promotion rules. Every initial calibration completed. The unmodified live controller ran end to end. Both revised rules are decision replays. A hindsight comparison had .06563 more work available during the change but knew the outcome of every possible launch. That gap is an opportunity diagnostic only.

We will not expand this learner as evidence of reliable tracking. Results cover one engineered mechanism, modest temporary strength changes, and highly repetitive work. Many effects are small and these intervals are exploratory. An open review question is whether a low-cost observation can distinguish a different physical response before one risks discarding useful experience. The independent discovery study below has different aims and gives no agent this feedback analysis.

## Conditional experiment on autonomous discovery at recurring starts

Can a coding model discover useful memory in a setting with an independently demonstrated opportunity? We will decide at the twelve-hour review whether to run this cohort. The new development simulator and execution tests have passed. No generator has been assigned to it yet. We chose a favorable setting after observing an engineered success, which limits generalization.

Ten development banks each support three independent solver sessions of 15 minutes and six million commands. One session builds an adaptive controller from scratch, one may add adaptation to the independently acquired fixed motor, and one builds a robust controller from scratch with no memory. The inherited motor carries a separate unmatched discovery cost. No agent receives the engineered learner, a table of outcomes, counterfactuals, previous findings, or a proposed strategy. The objective is paid work, including every one of 51 jobs. At most 128 finite scalars can persist. The 1, 5 and 15 minute archives from a given path are dependent. Missing or prohibited submissions count as zero work and every job missed.

The qualification pilot used four older programs and a historical reference on development devices only. Two preliminary runs failed a strict equality check. We first compared corrected readings with raw readings. We then compared reconstructed final noise residuals after subtraction on different physical trajectories. Per-arm checks now compare readings with their independently regenerated values to a tolerance of one trillionth, including the reference intervention. Physical starts and repeated trajectories retain exact checks. We preserved the same inputs in both repairs. We reproduced all 42,688 logical evaluations with and without sharing identical inputs and reconstructed 28,672 donor links across these two passes. This consumed 8,018,600 commands, 342.0 CPU seconds and 600 reserved core-seconds. Two interrupted attempts used another 5.6 CPU seconds and 64 reserved core-seconds. Their command counts are unavailable. Aggregation cost one additional CPU second and 12 reserved core-seconds.

We plan 64 independent pairs of physical blocks. Each block crosses two gains and two layouts with one common encoder vector and two independent histories per combination. This gives 256 gains, 128 encoder vectors, 256 layouts and 1,024 histories per start law. The initial job is ordinary. The next 50 begin either near one of four habitual starts or at independent ordinary starts. Each job has 100 actions. At 0, 1, 2, 5, 10, 20 and 50 completed jobs, a fresh probe runs without an update. Full records move between histories at equal elapsed experience. The two-block pair permits a completely unrelated donor while preserving the cluster for analysis.

Projected work for the main panel is about one hour on 24 cores at pilot speeds. We will time all final programs on four fresh development pairs. If twice the projected cost exceeds six hours on 24 cores, the prespecified fallback is 32 pairs. A larger overrun requires a new prospective design or a stop before drawing the sample. A separate deployment comparison will select by development work only, with ties broken by the earlier assignment. Every eligible program enters the primary analysis with equal weight.

For each adaptive role, test full memory against the first record, reset and matched fixed discovery on recurring jobs. The fourth contrast per role is the difference in the full versus first-record gain between recurring and independent starts. We will resample complete discovery blocks and complete physical pairs independently 50,000 times. Eight primary 99.375% intervals, a one-point effect requirement and a positive lower limit govern advancement. Evidence for post-calibration learning must pass both the first-record and reset comparisons. A separate comparison with fixed feedback concerns deployment. We will report all 1,024 discovery sign flips under joint symmetry and sensitivity to leaving each discovery out.

A separate family of 12 comparisons includes gain and layout donors, unrelated exchange, restoration of the first record every five jobs, the historical inherited motor and classical calibration. We also compare the selected programs in six conditional contrasts against their own first record, reset and selected fixed control. Each secondary family has its own Bonferroni correction. The complete design fingerprint is `c7620830761e5e3f`. A positive result could mean one useful record per recurring situation. It could not alone demonstrate tracking of nonstationary actuation.

## Did the intervening experience damage the record?

**Exploratory follow-up on the same 128 development devices.** The return penalty is largely consistent with fewer opportunities to practice under the original actuator. Restoring the saved record from before the change offered no clear benefit over keeping the actual experience. This result changes how we interpret the preceding negative finding.

![Separating interrupted practice and the effect of acquiring experience elsewhere](../figures/x24_rewind.png)

We kept the same calibration, layout, sensor noise, actions available and trajectory library. Let $L$ be the live record when the first actuator strength returns, $R$ a copy restored from just before the first change and $F$ the record after uninterrupted practice at the original strength. All three now continue to learn from their own chosen outcomes. Restoration requires knowledge of both transition times. Uninterrupted practice requires a counterfactual simulator. The deployable program receives neither. For mean return work $W$, the identity on each device is

$$
W(L)-W(F) = [W(L)-W(R)] + [W(R)-W(F)].
$$

The first component measures what the changed experience added relative to resuming an earlier record. The second measures the cost of missing practice under the original response. Our comparison with an empty record on return keeps the initial calibration intact.

| Return work on 2,237 jobs | Paired difference | Devices worse |
|---|---|---|
| Live minus uninterrupted practice | −.00698 [−.01195, −.00228] | 32.8% |
| Live minus restored | −.00089 [−.00514, .00330] | 25.8% |
| Restored minus uninterrupted practice | −.00609 [−.01025, −.00216] | 32.8% |
| Live minus empty record | +.01109 [.00511, .01702] | 30.5% |

Mean work was .57236 live, .57324 restored, .57933 following uninterrupted practice and .56126 with no earlier outcomes. The penalty from missing practice was .01220 [.00517, .01959] in the first five jobs back. Its subsequent estimate was .00390 [−.00035, .00834]. Intervals use 20,000 paired draws of whole devices. They are pointwise, with a separate resampling seed from the preceding analysis. We did not select a new algorithm or draw new devices.

There was substantial variation around these averages. Compared with the restored record, live choices differed on 306 return jobs. Work improved on 34.4% of devices and fell on 25.8%. In the first favorable disagreement the live option initiated motion later but delivered 40 useful actions versus 31 after restoration. In the first harmful disagreement it delivered 9 versus 72. The first useful action in the latter case came at 33 versus 29. A four-command difference in onset greatly understated the difference in sustained rotation.

### Separating the actions experienced from the outcomes recorded

We used two additional artificial histories. In the middle period each preserved the launch sequence chosen in one simulation and assigned the outcomes those same choices earned in the other simulation. On return both policies resumed normal operation. Averaging the effect of changing the action sequence over both sources of outcomes gave +.00024 [−.00214, .00273]. Averaging the effect of changing the outcomes over both sequences gave −.00722 [−.01166, −.00310]. The interaction was −.00022 [−.00476, .00399].

These two average terms also sum to the live versus uninterrupted difference. They indicate sensitivity to the values acquired during practice. They do not show destructive interference relative to receiving no intervening evidence. This second decomposition requires knowledge of unobserved outcomes and supports only an analysis of the recorded simulation.

[Means, disagreement and misses](../tables/x24_rewind_scores.csv) · [All periods and decompositions](../tables/x24_rewind_terms.csv)

### An exact-tie failure in the independent auditor

One verification run failed because a compensated floating-point sum of previous outcomes produced .6924999999999999 where the archived sequential update had a tie at .6925. Replaying additions in the original order reproduced all 13,422 return decisions and 56 summary rows. We retained the failed audit. As a sensitivity analysis, we reconstructed the choices again with exact integer counts, independently checked with rational arithmetic, under all six possible priority orders for resolving ties. These are variants of a calculation on the same data.

With original tie priority, exact counting matched all evaluated sequential choices. Compensated summation changed two decisions in the unchanged history and zero in the live history. The live path encountered five exact ties among 6,400 recurring jobs. Switching priority altered as many as 22 decisions on five devices because earlier decisions affect later evidence. The mean change-period benefit across priorities ranged from .00491 to .00567. The return effect ranged from −.00714 to −.00661. The missed-practice contrast ranged from −.00616 to −.00609. The qualitative conclusion survived this check.

[Arithmetic sensitivity](../tables/x24_counts_sensitivity.csv) · [Exact ties and affected histories](../tables/x24_counts_exposure.csv)

Both analyses together, including the failed auditor, used 11.1 CPU seconds and 22 reserved core-seconds. They added no simulated commands, GPU use, paid API calls or solver sessions. The sensitivity audit reconstructed 204,800 decisions. Model costs remain unknown. No prior gate changes. A replication on independently synthesized policies would test whether the same decomposition applies beyond this engineered controller. Should an external comparison with an always-practicing reference count as evidence of forgetting without a matched pause-and-resume control?

### What happens before any relearning on return?

On the first returning job alone, experience during the change versus the restored record gave +.00398 [−.00398, .01320] in useful work. Relative to the group that continued practicing on the original setting, the contrast was +.00016 [−.01758, .01875]. The live controller chose a different launch from the restored controller on 16 of 128 devices. Four devices lost work and nine gained it. The immediate contrast leaves room for a small effect in either direction. Relative to erasing all records, the live program gained .02828 [.00766, .05196], while simply restoring the earlier record gained .02430 [.00250, .04828].

These are descriptive paired device intervals on the same development cohort, with no new simulation cost or multiple-testing correction. Subsequent work averages in further updates. The immediate comparison gives little evidence of destructive interference. [First-job contrasts](../tables/x24_rewind_terms.csv) · [Related measures](literature_review.md)

## Past influence and continued updating give different answers

On fresh stationary development starts, all ten final hour-budget Spin programs returned exactly the first stored state after another full support. The record still affected actions when compared to a history with only the most recent job. A different diagnostic on tongs showed that forcing observations from an incompatible control history could create apparent longer-term dependence. Both results motivate pairing a frozen-first condition with actual physical changes. [Methods, paired intervals and sensor intervention](hl_scaling.md) · [Figure](../figures/x24_history_input.png)

## A correct record can become a liability after a change

The stationary histories in [the replay diagnostic](hl_scaling.md) did not distinguish retaining an old calibration from acquiring the same value again. In development study X115 we physically changed the finger target bias between supports to separate these explanations. We expected a controller that remeasures the setting to outperform its first record. The effect on success was small for standalone programs. In all five modules the initial state survived the change unchanged.

![Post-change task success by record and discovery condition](../figures/x24_remount.png)

Each of 12 independent simulated devices received two independent settings drawn uniformly within ±0.15 radians. The change was unannounced. It deliberately violated the stationary discovery contract. The ten hour-budget programs used only allowed observations. We ran 350 commands at the original setting followed by another 350 at the new setting. A parallel control started the second support cold. Two new starts then measured official success through 1,000 commands each without updating memory. Exchanging states used the other device in each of six independent pairs. The forced history used readings recorded under a different action stream and serves only as a diagnostic.

| Observation | Five standalone programs | Five modules |
|---|---:|---:|
| Initial support successes | 55/60 | 60/60 |
| First changed support carrying memory | 57/60 | 7/60 |
| Same changed support from reset | 58/60 | 60/60 |
| Fresh starts with the live record | 120/120 | 15/120 |
| Keep the very first record | 119/120 | 15/120 |
| Reset at evaluation | 120/120 | 120/120 |
| Keep only the new calibration | 120/120 | 120/120 |
| Use a peer's live record | 120/120 | 13/120 |

On fresh starts, the live advantage over the first record was 0.8 percentage points for standalone programs [0, 5.0] and zero for modules. Against reset, it was zero and **−87.5 points** [−100, −68.3]. The gap between these two contrasts was 87.5 points [68.3, 100]. Each interval uses 50,000 crossed bootstrap draws of whole pairs and complete discovery paths. These are pointwise exploratory intervals with only six pairs and five discoveries per role. A constant observed difference produces a collapsed empirical interval. It gives no guarantee of exact equality elsewhere.

Eleven of twelve histories were worse for modules on average. No history improved. Across the 120 modular starts, 105 successes were lost and none gained. The live advantage over a peer was just 1.7 points [−2.5, 6.7]. Two wrong settings can both fail. Counting the changed support and both probes together, the live branch lost 2.63 successes out of three [2.10, 3.00] for modules versus starting that support cold. Standalone programs lost 0.017 [0, 0.10]. The initial support is common to both branches.

**What failed physically?** On both archived changes, all ten programs issued different first commands when the inherited record was cleared. Sensor differences followed one tick later. On the first change all five modules missed even the first pinch with retained state. On the second, two completed three pinches without reaching the lift threshold. Across all 120 fresh modular starts only 50 reached one pinch, 25 reached three and 40 reached lift. Milestones need not occur together. Every action passed the original validity check.

**What changed in memory?** All 60 standalone records changed materially. Mean absolute error against the new setting fell from 0.12280 to 0.00009 radians. Forcing a cold observation stream on a warm controller produced 0.06135 radians of error, within 0.00001 radians on average of the clipped additive prediction for the resulting state. This large artificial estimation error cost only one additional readout failure. All 60 modular states remained exactly fixed, with 0.12281 radians of error. Truth entered only these diagnostics.

**Limits and next experiment.** This is an exploratory challenge to ten frozen programs. The groups differ in motor, discovery history and use of memory. There was no randomized architecture assignment. Cold success reached the ceiling, leaving no room for improved success through persistence. The experiment motivates a prospective test with a stationary control and repeated post-change opportunities. Does a module repair itself after more experience, and does clearing memory sacrifice useful work when there is no change?

Simulation and verification used 1,748.1 CPU seconds, 2,051 reserved core seconds, 599,646 physical commands and 84,000 replayed actions. Exact reuse saved 242 of 1,440 logical readouts. The module discovery cost also includes the earlier motor. No new paid API or GPU resources were used. Model inference costs are unknown.

[All ten programs and milestones](../tables/x24_remount_paths.csv) · [Success](../tables/x24_remount_arms.csv) · [Paired contrasts](../tables/x24_remount_effects.csv) · [State diagnoses](../tables/x24_remount_states.csv)

## Prospective test of persistent harm from a prior setting

The [development pilot](../figures/x24_remount.png) raises a causal question. Would the same robot succeed on the same job if its only earlier experience had been at a different setting? We will vary the prior setting, match the entire current plant and all subsequent starts, and allow five genuine opportunities to revise the old record. These programs were discovered for stationary devices. The study evaluates their behavior outside that contract. It cannot show what agents would discover if asked to expect changes.

**Frozen design X116L, commitment b47ebc2fc5d247e5.** Draw 128 independent histories in 64 pairs only after public verification. Two independent finger target biases A and B are each uniform within ±0.15 radians. Compare A followed by B with B followed by B. Every controller receives a prior support, then five 350-command jobs at B. All later starts are identical across branches. No change cue, outcome or hidden parameter enters live control. Assess two additional matched layouts without writes at 0, 1, 2 and 5 post-change supports. The layouts are new relative to all supports and repeated across budgets. The official endpoint is task completion within 1,000 commands. The pilot pair standard deviation of .216 for the modular live versus reset contrast implies a planning standard error of .027 with 64 pairs. The true paired effect includes a stationary control, so its variance can differ.

Let Y(P,B,k) be mean success after the prior setting P and k subsequent jobs at B. Define D(k) = Y(B,B,k) − Y(A,B,k). A common reset term cancels. We test three effects in the fixed cohorts.

1. The modular penalty D(1) after one opportunity to revise.
2. The difference between the modular and standalone penalties at one job.
3. The modular penalty D(5) after four additional opportunities.

A lower simultaneous limit above ten percentage points indicates a meaningful penalty. Use 50,000 whole-pair resamples and two-sided 98.333% Bonferroni intervals over the three effects. Also show pointwise 95% intervals crossing pair and whole-program resampling, individual estimates and adverse outcomes. Five programs per role support limited inference about new discoveries.

**Controls and costs.** Include all ten one-hour programs, all five five-minute fixed controls, D4 unchanged, D4 with observation-based calibration, and D4 with evaluator-only correction. These references have different discovery costs. Count actual successes during support, including any failures on calibration jobs. Freeze at the prior or after one subsequent job, clear each job, clear once with an informed change cue, or exchange records within pairs. Invalid consumed histories lose downstream credit. Record state revisions, action changes, recovery, delay and failures. Stop at the planned sample without adding favorable devices. Only verified complete results may be opened.

**Preflight.** The first raw replay requested an update from a fixed policy. The second wrote into an array shared with the classical probe. Both validation attempts failed. Using the correct read-only finish and copying the command before applying physical offsets reproduced 363 trajectories and 133,224 commands against the original records. Independent scoring reproduced 588 supports and 408 evaluations on six development histories. A further check covered the two policies whose initial memory is nonempty. The test devices were still undrawn. The conditional question is whether restoration after five jobs can outperform resetting at every start and whether any new intervention has to know when the device changed.

The nonempty initializers passed 92 additional direct replays over 28,915 commands. The complete development preflight used 2,215.3 CPU seconds and 3,713 reserved core seconds including failed checks. No paid API or GPU was used. The two fixture banks contribute no independent results.

## When an obsolete calibration survives five more jobs

![Effect of changing the prior setting alone on fresh tongs trials](../figures/x24_switch.png)

**Question.** Was the remount failure in the development pilot caused by a harder new device or by the history carried into that device? The registered X116 comparison changes only the first setting. The hypothesis was that a module would retain a calibration made at A even after working at B. Its counterfactual first calibrates at B, then receives exactly the same B settings, starts and observation interface. The coding agents had been told that calibration was stationary. The hidden change deliberately tests behavior outside that contract.

**Setup.** Draw 128 fresh independent histories with two independent common finger target errors uniform over ±.15 radians. Use all five standalone and all five modular one-hour tongs discoveries. Each history has a prior job and five actual 350-action jobs. On two separate starts, measure official three-pinch and sustained lift success by command 1,000 without any memory writes. Repeat the same readout layouts at 0, 1, 2 and 5 new jobs. Every readout rate below includes 1,280 starts per adaptive role. The replication units are 64 device pairs and five programs per role. A single prior measurement is already available at zero.

| Prior and use of state | Standalone | With motor |
|---|---:|---:|
| Unchanged, after one new job | 99.77% | 100.00% |
| Changed, after one | 99.69% | 28.52% |
| Unchanged, after five | 99.69% | 100.00% |
| Changed, after five | 99.61% | 28.52% |
| Reset on every job | 99.61% | 99.92% |
| Clear once at the change and resume | 99.61% | 100.00% |
| Peer history after five | 99.45% | 25.31% |

The one-time clear is a diagnostic provided the change time. The every-job reset uses no such cue. The five shorter fixed searches achieved 28.52%. A single original motor achieved 12.11%, or 79.30% with a fresh classical position probe and 79.69% with informed subtraction. Their discovery budgets, motor improvements and calibration costs are unmatched. A classical probing job itself produces no completed grasps here.

**Registered comparisons.** Let the penalty be the success fraction with a B prior minus that with an A prior. Use 50,000 resamples of whole exchange pairs, conditional on the programs. The simultaneous 98.333% intervals address three tests. Each required a lower endpoint above ten percentage points. The final column adds uncertainty from independently drawing the five discoveries within each role and is pointwise.

| Penalty in points | Estimate | Simultaneous | Crossed 95% |
|---|---:|---:|---:|
| Module, one new job | 71.48 | [63.13, 79.38] | [63.44, 79.06] |
| Module minus standalone, one | 71.41 | [63.05, 79.38] | [63.36, 79.06] |
| Module, five | 71.48 | [63.13, 79.38] | [63.44, 79.06] |

All three passed. There were 63 positive pairs and one tie in each test. The module penalty ranged from 63.67 to 75.78 points across the five programs. After five jobs, 915 of 1,280 paired readouts lost success relative to unchanged history and none improved. The deficit occurred on 110 of 128 histories. A ceiling of 100% in this sample gives no population guarantee.

**Mechanism.** Each program returned one numerical value. For the modules, every one of 640 program-device records still equaled its prior value after five new jobs. Mean absolute error stayed at .10416 radians. Among standalone programs the error fell from .10420 to .00010 after one new job. Yet those programs also succeeded on 99.69% of fresh readouts immediately after remount, before any new support. Accurate rewriting and superior task performance are distinct observations. Both groups changed commands in every final readout relative to reset.

As the absolute offset change grew through bands below .05, .05 to .10, .10 to .20 and at least .20 radians, module success fell to 80.54%, 18.28%, 3.04% and 0% across 37, 29, 46 and 16 histories. With five new jobs the modules reached a first pinch on 845 starts and a third on 427. The object reached lift height on 776 starts but just 365 met the complete task. These milestones can occur in different orders. Unchanged calibration completed every start.

**Failure analysis.** A separate exploratory reconstruction counted 15,360 paired program-start conditions and cost 1.86 CPU seconds. With an increased target offset, 346 of 421 module failures completed one or two pinches. With a decreased offset, 364 of 494 never completed a first pinch. Direction and magnitude can be associated in this draw. In the first archived matched failure, the stale run pinched once at action 134, displaced the object by .346 m and timed out. Its matched unchanged run pinched at 141, 172 and 199, raised the tongs at 230 and finished at 259. Displacement was .047 m. [Failure stages](../tables/x24_switch_stages.csv)

**Deployment cost.** Modules completed 883 of 3,200 post-change support jobs compared with 3,196 from reset. Retaining the prior cost 3.614 completions per five-job sequence, pointwise crossed 95% interval [3.216, 3.992]. In 399 of 640 sequences no success appeared in five jobs. With six assigned to censored paths, mean time to first completion was 4.306 jobs, compared with 1.002 on reset. Relative to the informed motor, the mean shortfall was 2.738 completions. Standalone controllers completed 2,984 jobs versus 2,992 after reset. Averaging over the readout curve by trapezoids, the retention advantage over reset was −.7141 for modules and +.00055 standalone. The additional four jobs after the first changed final success by zero and −.00078 respectively.

**Audit.** Evaluation used 56,294 physical rollouts and 20,337,305 commands. Sharing 30,490 identical requests preserved every logical assignment. The direct check reran 1,409 trajectories and 500,857 commands. No invalid action was recorded. A separate calculation rebuilt the three effects. Across simulation and checks the scheduler reported 69,837.6 CPU seconds and 72,524 reserved core seconds. The eight-byte records took 1.15 to 4.05 microseconds on average to update across program and support cells. Mean final action time ranged from 25.5 to 57.2 microseconds. No GPU or added paid API use. Model inference prices remain unknown.

**Limits and next decision.** The matched prior isolates history on these programs. Motor inheritance, within-job estimation and control design vary together across roles, so the difference does not establish that modularity causes stale memory. The programs were never asked to detect remounts. Would verifying a stored calibration before relying on it preserve any useful insurance against a sensor outage? Compare with simply recalibrating every time. The next independent outage test includes cold feedback, timed waiting and a preselected controller. No cross-task cohort was opened.

[Primary](../tables/x24_switch_primary.csv) · [Per-file readouts](../tables/x24_switch_paths.csv) · [Effects](../tables/x24_switch_history_effects.csv) · [Rates](../tables/x24_switch_rates.csv) · [Actual jobs](../tables/x24_switch_jobs.csv) · [Recovery](../tables/x24_switch_recovery.csv) · [State](../tables/x24_switch_states.csv) · [Distance](../tables/x24_switch_mismatch.csv)

## Decision at the halfway review

**Recurring-start discovery.** Proceed with ten development banks and three independently initialized searches per bank. Each has 900 seconds, two cores and up to six million commands. Scope includes standalone adaptation, augmentation of a previously selected and frozen motor, and independent memoryless control. The previous researcher-designed positive example motivated this distribution. We withhold the example and earlier conclusions from the solvers. This is a capacity test on deliberately recurring starts. All 51 jobs count. Existing sample size and inference rules apply, with a separate feasibility check for the entire verification chain before testing. Assignment commitment X95L **e7731ed82b763293**.

**Does a first visit suffice?** A conditional follow-up, X127I **bc836d9051cd54c1**, requires at least one role to pass both the active versus reset and active versus frozen criteria in the full recurring-start comparison. Use 32 new independent physical groups and all 20 adaptive assignments only if there is time to verify them. Keep the whole returned record at every job, only at the initial job, on first visits, on an equal number of early visits, on alternating visits or on the first two visits per layout. Include an independent placebo schedule on fresh starts. Each branch evolves separately. The controller sees no layout or write labels. Compare full versus first and first two visits, and the recurrence interactions, separately for both roles. Require a one-point effect and a positive family-adjusted lower bound across eight contrasts. Use 50,000 crossed draws of complete discovery blocks and physical groups with exact block sign checks. Label and timing interventions are experimental controls. The conditional roster limits extrapolation. A later write can contain a counter, a refined estimate or a response to a pose. These mechanisms need separate evidence.

**Reliability.** X129L **45267311b7a49237** specifies handling of failed filings, code review and budget overruns before assignments. Preserve unavailable versions as zero, verify recorded eligibility and keep every attempt. Independently check any administrative exception before reading results. The discovery contexts share infrastructure and an account. Their instructions prohibit outside access. Deployed execution has additional restrictions. No claim of complete host isolation follows.

## Measuring which past jobs matter

The additional diagnostic X132L **f80453d4f4e32458** is locked before dedicated recurring-start searches. It uses only the verified recurring comparison if it runs. The four layout labels are independently uniform. A learner that benefits from revisiting the same configuration may gain more over its first record after seeing the current pose previously. Generic calibration could improve all poses similarly.

Measure any previous visit versus none on jobs 2 to 5, at least two versus exactly one on jobs 4 to 10, and an immediately repeated layout versus a different preceding layout on jobs 2 to 50. Job zero is separate. At job j the count of earlier matches follows a binomial law with j−1 opportunities and probability one quarter. Weight each comparison by the reciprocal of the respective event probabilities, counting other histories as zero. Average equally over jobs, histories and discovery blocks. Apply identical label schedules to fresh, unrelated starts as a placebo.

The six contrasts are these three differences in the benefit of updating over freezing, relative to the placebo, for each adaptive role. Use 50,000 crossed resamples of complete physical pairs and discovery blocks with 99.1667% limits and a one-point threshold. Check the reset control, assignment balance and whole-search signs. This secondary analysis identifies effects of prior exposure under a random order. A dependence on a repeated pose alone cannot identify what is stored. No new draws or change to the sparse-update or transfer criteria.

### Can a coding agent discover what to keep when starts recur?

After the 60 deadline assignments we began the separate thirty-session study with recurring starts. Each of ten independently drawn development banks serves three 15-minute sessions, each capped at six million commanded actions. One agent starts from scratch, one can augment the frozen AR32 motor, and one constructs a robust fixed controller. The modular condition inherits additional development and selection costs. Checkpoints at minutes one, five and fifteen are repeated observations of one search. Scoring will include unsuccessful attempts.

One physical device has two constant encoder offsets and a shared actuator gain. Observation noise and restart scatter are independent. Each sequence contains 51 paid jobs of 100 actions. After a first ordinary start, subsequent poses recur around four device-specific settings with .01 radian jitter. The comparison with independent starts, exchanges of layout and gain, freezing after one and periodic erasure will test what any advantage depends on. No hidden setting, success flag or task identity beyond the original Spin contract reaches the programs. The measured velocity can reveal whether a movement was fast enough.

A researcher-designed controller already benefited under this deliberately narrow start distribution. Can agents find a useful policy without seeing that solution? Even a positive result would need controls for identification during the first job and reuse of an initial pose. This is a new capacity test conditional on the benchmark design. It does not estimate how often physical applications repeat starts.

## Replication across sixty new programs

Can familiarity with a device help on return while costing more work over the switch as a whole? Two earlier, selected programs showed this pattern. We tested all 60 five-minute discoveries from the new deadline study, ten each in three roles at two discovery horizons. Each of the 40 adaptive programs was compared to itself. Twenty independent fixed-feedback alternatives, historical A4 and its classical and informed corrections were separate controls. The 500-action discovery groups face a shortened execution horizon here. The 100-action groups were explicitly developed for short jobs. The brief change schedule is deliberately unusual for both.

Each of 256 independent triples consists of three physical settings. Each has two independent angle biases uniform within ±.35 radian and motor multiplier uniform from .94 to 1.06, with restart and reading noise of .008 and .004 radian. Run five jobs on A or C, one job on B, and return to A or C for a fresh non-updating job. Every job has 100 actions. Starts and sensor innovations are shared across the paired histories. Average both return directions and two alternative return starts. Each physical trajectory gets credit for one return, regardless of how many readouts the evaluator executes.

The **familiarity effect** compares the returning score after starting on that device with the score after starting on the other device. Both histories passed through the same B job. The **reset advantage** compares mean work on B and return when clearing at both jobs against carrying the familiar record through both. A positive value on the second measure means that preserving memory reduced total work.

![History helps on return but can hurt on the intervening job](../figures/x24_switch_replication.png)

| Discovery role and horizon | Familiarity, points | Reset advantage, points | Both passed | Holm sign probabilities |
|---|---|---|---|---|
| Standalone 100 | +10.13 [3.85, 16.67] | +6.17 [2.64, 10.18] | Yes | .035, .016 |
| Standalone 500 | +14.61 [4.31, 26.30] | +7.44 [.83, 14.97] | Yes | .027, .094 |
| Module 100 | +.30 [−.78, 1.93] | +.76 [−.68, 2.54] | No | .828, .344 |
| Module 500 | +13.14 [2.54, 26.22] | +10.68 [3.29, 18.40] | Yes | .063, .059 |

Per the preassigned rule, both point estimates must exceed two points with both lower endpoints above zero. The eight two-sided 99.375% intervals use 50,000 shared resamples of ten complete discovery blocks and 256 whole triples. As a sensitivity test, exact flips of ten block signs under symmetry give Holm-adjusted probabilities. **Only the standalone 100 group also clears both sign checks at .05.** Common scheduling or model effects may further limit the independent replication unit. One of ten programs in this group had an adverse mean familiarity effect. None had an adverse mean reset advantage. Two of 256 triple averages had an adverse familiarity effect and 17 had an adverse reset advantage.

### What survived the switch?

For the standalone 100 group, carrying a familiar record lost 13.50 points on B compared with clearing. It gained just 1.15 points [−1.46, 3.61] on return relative to clearing. Return work was .378 with familiar history, .276 with the other history and .366 with no history. The large first comparison can arise when the competing history is actively harmful. Jobs with fewer than 20 rewarded actions accounted for 40.01% of the two-job workload with memory and 22.42% with reset.

An unchanged fifth warm record accounted for 5.56 points of the 10.13-point familiarity effect and occurred on 22.27% of these trials. The remaining contribution came from trials with changed records. This partition is descriptive because the record change depends on the trajectory. Returning with the first warm record would have gained 6.29 points over the live return [3.62, 9.25]. Giving the evaluator the power to retrieve the fifth matching record without letting B alter it gained 7.64 points [4.90, 10.22] over return from reset. This last intervention requires knowledge of device identity.

All four groups scored worse on return than with the first warm record. The module 100 group changed its record on every B job and carried almost no measured familiarity advantage. Its two-job work of .450 nevertheless beat the mean independent fixed feedback by 12.63 points [6.53, 19.06]. Those modules inherit an extra motor. The corresponding standalone 100 difference was −1.88 points [−8.08, 6.04]. Historical A4, its classical calibration and its informed correction reached .100, .248 and .343 over the two jobs. Secondary comparisons use pointwise 95% intervals.

The new data support a distinction between influence of earlier history and useful handling of a change. A credible next question is whether the program can select the right saved record without being told which device has returned. In deployments where a switch is announced, should a reset or an externally addressed memory bank be the main baseline?

[Primary family](../tables/x24_replica_tests.csv) · [Per-discovery comparisons](../tables/x24_replica_blocks.csv) · [Work and record components](../tables/x24_replica_components.csv) · [All programs](../tables/x24_replica_paths.csv) · [Additional controls](../tables/x24_replica_alternatives.csv) · [Resource accounting](../COSTS.md)

## How many past jobs does a short deadline reward?

A controller that benefits from updating after the first job might need a long history, or it might just need a recent estimate. We asked agents to optimize useful work over a sequence of short tasks on changing Finger Spin devices. Each job starts from rest. A rewarded action turns the spinner in the specified direction at the benchmark speed. Work is the fraction of rewarded actions, counting every action from the first job. A miss is a job with less than 20% useful work.

### Assignment and uncertainty

We evaluated the complete roster of 60 independent five-minute discoveries, organized as ten matched search blocks. Each block crossed two stated job lengths with three independent sessions per length. One agent wrote a full adaptive program from scratch, one received the frozen A4 motor and could add a module, and one wrote fixed feedback from scratch. All had a two-million-command allowance. Shorter jobs could expose more starts within that allowance. Every final file qualified. Frozen sources, development selection and a public sample commitment preceded all 128 new test devices. No evaluator feedback went to a solver. Fresh contexts and sandboxed runtime workers reduce exposure, with account-level file-tool isolation still dependent on instruction compliance.

Every program ran at both lengths on the same 64 exchange pairs. Each device contributes two 50-job sequences weighted equally. In one, angle offsets drift smoothly. In the other, offsets and motor strength switch at two hidden times, returning to their original setting. Both have independent .008 radian restart scatter and .004 radian reading noise. The 100-action discovery and deployment condition is primary. The interaction asks how much the gain over reset changes when the solver is told to optimize for the short deadline instead of 500 actions.

![Continuous updating, interventions and discovery horizon](../figures/x24_horizon.png)

| Continuous updating minus comparator, percentage points | From scratch | With A4 |
|---|---:|---:|
| Reset each job | +5.11 [2.23, 8.07] | +1.99 [0.99, 3.21] |
| Freeze after job 1 | +6.64 [3.04, 9.89] | +1.56 [0.46, 2.89] |
| Exchange records with a paired device | +17.43 [7.89, 25.69] | +3.29 [1.34, 5.88] |
| Independent fixed feedback | +8.96 [−0.58, 18.20] | +16.24 [8.05, 25.00] |
| Clear before each group of five jobs | −0.35 [−1.93, 0.34] | +0.14 [−0.49, 0.63] |
| Discovery deadline interaction | +0.73 [−5.83, 7.74] | +0.39 [−4.48, 5.84] |

These 12 intervals have 99.5833% individual coverage for a 5% family error rate, using 50,000 joint resamples of whole six-program discovery blocks and paired devices. Each positive decision required more than one point of gain with a lower endpoint above zero. The seven passing comparisons also had Holm-adjusted two-sided sign probabilities .02344 over the 1,024 whole-block sign patterns. That check assumes exchange symmetry. The other five decisions all failed both checks. Treat temporal and model sharing across agents as limitations on independence.

### What the primary comparisons establish

Continuous work averaged .4254 from scratch, .4983 with A4 and .3359 with fixed feedback. The historical A4 alone scored .1272, sequential classical calibration on A4 .2669 and correction using true parameters .3755. The latter corrects a specific disturbance and provides no optimum for this objective. The four planned controls support a short-horizon deployment advantage for modules. The measured 16.24-point margin over independently synthesized fixed feedback includes the inherited motor advantage. Resetting each module while preserving its motor leaves the more specific 1.99-point contribution. The same from-scratch comparison with fixed feedback was inconclusive. Its discovery-block differences fell from +13.38 points in the first five to +4.54 in the next five. Eight of ten comparisons favored the adaptive program. The conditional interval over devices alone, +8.63 to +9.30, misses that source of uncertainty.

All ten standalone gains over reset and the first record were positive. One module did worse with updating than with the first record. Averaged across each roster, 4/128 devices lost work to continued updating versus reset with A4 and 5/128 lost versus the first record. No standalone device mean lost on either comparison. The mean number of missed jobs per 50 fell from 14.88 with the first record to 9.16 with updating from scratch and from 7.39 to 6.60 with A4.

Neither group showed a clear work benefit from retaining history across every five-job boundary. A diagnostic supplying only the record made on the immediately preceding job **run cold on a parallel trajectory** exceeded full history by 1.76 points [0.86, 2.98] from scratch. All ten standalone search blocks had this sign. The analogous module difference was +0.10 [−0.27, 0.60]. These are secondary pointwise 95% intervals. The diagnostic costs an extra trajectory. It cannot be silently credited as a single-robot strategy. Periodic clearing is executable and still permits adaptation within each group. The depth of history required remains open.

For review, should claims of continued learning require an advantage over a resource-matched recent-record strategy? A target for falsification is whether a device change makes the uninterrupted record worse than a stale short history, or whether old information degrades performance even during smooth drift. We preserve the closed transfer decisions.

[Primary tests and conditional intervals](../tables/x24_horizon_primary.csv) · [All discovery blocks](../tables/x24_horizon_paired.csv) · [Work and misses](../tables/x24_horizon_arms.csv) · [Secondary differences](../tables/x24_horizon_effects.csv) · [Full roster](../tables/x24_horizon_programs.csv) · [Fresh readouts](../tables/x24_horizon_fresh.csv) · [Drift and switches](../tables/x24_horizon_laws.csv) · [Recovery](../tables/x24_horizon_changes.csv) · [Costs](../COSTS.md)

## The immediate cost and later return of clearing a record

An uninterrupted controller can look similar to one that clears its record every five jobs even when their experiences differ substantially. We reanalyzed the deadline experiment, checking 1,024,000 paid job positions against the recorded actions and assignments. No additional interaction was supplied. All 40 adaptive files, both discovery objectives, both deployment lengths, both change laws and all 128 devices remain in the tables. The focus below is the ten programs per role designed and deployed for 100 actions per job. These secondary intervals are descriptive, with no correction across the new breakdowns.

![Work by position after erasing memory](../figures/x24_paid_history.png)

### Where the mean hides opposing effects

In the drift condition, keeping the uninterrupted record gave the standalone programs 5.03 points more useful work [3.02, 7.10] on the nine jobs where the alternative erased it. On the next job the sign reversed to −2.63 [−4.18, −1.40]. The next three differences were −2.49, −2.66 and −1.95. Reacquisition therefore cost work immediately but often paid back over the next four jobs. The total contrast was −0.85 points [−1.98, −0.01] over all 50 jobs. Six of ten discoveries and 103 of 128 devices lost work on average with uninterrupted updating. The first five jobs coincide by construction. The overall drift effect with A4 was +0.07 points [−0.57, 0.54].

On sequences with abrupt changes, standalone uninterrupted memory lost 3.35 points [1.78, 5.18] on the two change jobs, lost 2.12 [0.28, 4.44] on the eight subsequent recovery jobs, and gained 0.78 [−0.03, 1.47] across the other forty. All ten programs lost on the two changes on average. The total was +0.15 [−0.83, 0.91]. Job-phase contrasts here are normalized by the number of jobs in each phase. The tables also report contributions to the full workload. In all intervals we resampled ten matched discovery blocks and 64 complete device pairs independently 20,000 times, retaining each history.

### What does it cost to obtain a recent estimate?

An executable two-job rule alternates one reset job with one job reading what the reset wrote. We reconstructed both possible starting phases and verified every memory link. Their average is exactly halfway between continuous reset and the diagnostic that reads a separate robot's previous reset record. This follows because each job uses one value of each kind across phases. It needs no additional simulation to establish. The two-phase mean lost to uninterrupted standalone control by 1.27 points [0.13, 2.43] during drift and 2.09 [0.78, 3.40] across abrupt changes. A free extra reset trajectory had made the recent estimate look better. The alternating rule pays to collect it.

A competing explanation is that a single robot could compute a replacement estimate from its own actual sensor history using a second copy of its frozen program. We will test that separately and charge both executions. The extra copy would exceed the one-motor-call condition for modules. Should the paper treat that computation as a practical alternative to physical recalibration? No new transfer eligibility follows from a secondary decomposition.

[Effects and phase weights](../tables/x24_age_effects.csv) · [Each discovery block](../tables/x24_age_blocks.csv) · [Action disagreement](../tables/x24_age_actions.csv) · [Cost](../COSTS.md)

## Can another copy of the program learn by watching?

A prior Spin comparison used a fresh record from an extra robot trajectory before each new job. That option buys physical information. We asked whether running a second instance on the current robot's observations would recover the benefit without extra movement. The second instance always began with its memory cleared. It proposed actions, but only the main program moved the robot. Its terminal record initialized the main program on the next job. The copy saw no outcomes or simulator information. This is a researcher-designed use of two copies and requires extra policy calls.

### Development evidence

We kept all twenty 100-action adaptive programs from the short-deadline comparison. Ten paired discovery blocks each contain one standalone and one inherited-motor program. Twelve new simulated devices each experienced a 50-job drift history and a 50-job switch with return. Starts and observations were paired across interventions where physically possible. Useful work is the share of commands earning Spin reward, including the first job. Fewer than 20 rewarded commands counts as a miss.

| Procedure | Standalone work | Standalone misses | Inherited work | Inherited misses |
|---|---:|---:|---:|---:|
| Clear every job | 36.68% | 21.02% | 45.87% | 16.70% |
| Hold the first record | 35.02% | 30.89% | 46.38% | 16.74% |
| Keep updating | 41.71% | 18.44% | 48.19% | 14.90% |
| Clear every fifth job | 42.16% | 17.19% | 47.97% | 14.66% |
| Record from extra reset trajectory | 43.25% | 17.10% | 48.27% | 14.68% |
| Record from passive copy | 32.51% | 35.02% | 48.01% | 15.11% |

![Differences across independent programs on twelve development devices](../figures/x24_observed.png)

The passive copy lost **9.20 points** [2.85, 16.88] relative to normal updates in standalone files. Nine of ten files and all twelve devices lost work. Against a record from an extra physical trajectory, all ten files lost work, averaging 10.74 points [4.44, 18.38]. Inherited-motor files lost 0.18 points [−0.35, 0.75] relative to ordinary updates. These are descriptive paired 95% intervals using 20,000 crossed draws over discovery blocks and devices. The two roles differ in both motor and writer. The comparison cannot isolate the benefit of inheriting code.

**A failure case.** In the fifth standalone discovery, useful work fell from 38.90% to 2.67%. On the first drift history the observer and the extra-trajectory condition initially agreed. In the second job the passive copy proposed a different command on 81 of 100 actions. The immediately following job earned zero useful commands with its record, versus 58 with ordinary updates and 48 with the extra trajectory. A record built on actions that were never applied may contradict the physical response. Changed trajectories and unstable memory are competing explanations. No invalid proposed action was detected. Losses concentrated outside the two switch jobs.

A separate driver reproduced 12,000 episodes. A new policy process reconstructed all 2.4 million passive proposals and the associated updates. The first summary check expected an explicit zero in an event counter. Its replacement verified every local counter and checked that the aggregation omitted only zero entries. No job was replaced.

[All conditions](../tables/x24_observer_cells.csv) · [Individual discovery blocks](../tables/x24_observer_blocks.csv) · [Paired differences](../tables/x24_observer_differences.csv) · [Computation](../COSTS.md)

### Prospective replication on new devices

Commitment fd7003a3ed7239a2 precedes sampling. Repeat all six procedures on 128 fresh devices with the same 20 immutable programs, two laws, 50 jobs and 100 commands. No selection. The six primary effects are passive minus ordinary updating and passive minus extra trajectory in each role, and the standalone minus inherited difference for each contrast. Resample all ten paired discovery blocks crossed with all 128 devices, retaining the two laws, 50,000 times. Require an absolute point effect of at least one percentage point and a two-sided 99.1667% interval excluding zero. Show conditional intervals across devices, the 1,024 discovery sign patterns under sign symmetry, omission tests and individual programs. A sign change upon omission or sign probability above .05 flags instability.

This repeats the environment sample. It cannot turn the ten existing discovery blocks into new discoveries. Check every observer on the executed observations, repeat every physical procedure on the first device, and reconstruct the entire comparison twice before viewing results. Defer if the projected primary run exceeds 45 minutes on 12 CPU cores or under four hours remain before the campaign stop. Review whether a future experiment should vary how many early commands the cold copy gets to execute.
