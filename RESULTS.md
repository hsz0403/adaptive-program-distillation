# Results

## [Dexterous manipulation frontier](reports/dex11_overview.md)

Moving an estimated object pose with the wrist raised watering from 39/100 to 100/100 official passes. The same frozen transformation reduced hammering from 48/100 to 0/100. On a different assembly motor, updating the peg alone restored 50/50 supported insertions. On 100 fresh hammer layouts, delaying propagation until lift restored every strike with each of two related motors. A fixed clock matched it. The measured lift times varied by just one command per motor. Every successful watering trial in the transfer comparison exceeded 5 mm of sampled hand overlap. All strikes by the original hammer controller exceeded the separate self-contact threshold. The revised hammer controller passed both the strike and self-contact checks in 100/100 lift-triggered trials. [Study](reports/dex11_world.md) · [Transfer](reports/dex11_observer.md) · [RGB](reports/dex11_ego.md) · [Prior work](reports/dex11_world_review.md) · [All tasks](tables/dex11_main_results.csv)


## X24 final review

On 256 new Spin devices, 84.3% of the memory gain occurred in the first 100 actions, with a paired 95% interval of 71.6% to 102.9%. In the matched tongs identification diagnostic, fresh and stored estimates produced identical actions in 256 of 256 comparisons. See the [final assessment](reports/scientific_review.md) for scope, failures and unresolved tests.

## Current findings

**A passive copy could lose much of a controller’s useful work.** On 12 development devices the loss averaged 9.20 points for standalone Spin programs and 0.18 with inherited motors. In a separate tongs pilot, changing contact response only late in a job hurt more than changing it throughout. Both findings need new data. [Spin](reports/continual_adaptation.md) · [Tongs](reports/modular_adaptation.md) · [Individual programs](figures/x24_observed.png)

**A first reading could replace a stored one on the same hand.** Across 128 unseen hands, D4 completed 228/256 jobs after one measured action versus 45/256 without correction. A prior reading applied at the same time reproduced all 256 action sequences. Measurement noise reduced one-action completion to 177/256. Eight commands recovered 224/256. [Independent test and limits](reports/modular_adaptation.md) · [Figure](figures/x24_new_hand.png) · [Cost of reuse](reports/economic_analysis.md)

**The right calibration mattered. Its age mattered less.** D4 completed 447/512 mixed-offset tongs jobs using a prior estimate and 447/512 using a fresh 32-action probe. A different device's record completed 98. Reuse saved 27.85 production commands on average before the 350-action setup. [Paired results](reports/modular_adaptation.md) · [Costs and completion](figures/x24_cold_hand.png)

**Sign changes exposed a limit of tongs calibration.** Across eight frozen programs and 128 unseen devices, success fell from 99.76% to 36.67% or 35.69% when offsets of unchanged magnitude differed in sign. Per-joint calibration on D4 recovered 82.03% and 91.80%. Correct memory offered no clear gain over reset. [All eight tests](reports/modular_adaptation.md) · [Figure](figures/x24_offset_laws.png)

**Clearing a Spin record could pay back its initial cost.** Under drift, ten short-job standalone discoveries lost 5.03 work points on each scheduled reset and recovered 1.95 to 2.66 points on each of the next four jobs. The ranking depended on how often the robot paid for a new measurement. [Secondary analysis](reports/continual_adaptation.md) · [Figure](figures/x24_paid_history.png)

**One action sometimes replaced a prior tongs calibration.** In a six-pair development pilot, using the first 20 ms response restored 21/24 jobs versus 3/24 after the same uncorrected wait. Current and prior estimates were identical. Adding 5 mrad noise reduced completion to 16/24. A less accurate 32-action alternative completed 24/24. [Pilot and independent test commitment](reports/modular_adaptation.md)

**A tongs pilot reversed on 128 fresh layouts.** With slower contact response, standalone live feedback completed 410/512 jobs versus 375/512 with a substituted nominal prefix. Live commands gained 6.84 points [0.39, 13.28] and saved 47.62 actions. Conservative bounds include zero. One of four programs did worse. [Paired results](reports/modular_adaptation.md) · [Failure cases](figures/x24_action_rescue.png)

**Short histories improved work on changing devices.** In 60 independent five-minute Spin searches and 128 unseen devices, updating beat freezing after job one by 6.64 points from scratch and 1.56 with a motor. Neither role clearly beat clearing every five jobs. Only the modules cleared all four comparison thresholds including independently synthesized fixed feedback. [Primary results](reports/continual_adaptation.md) · [Program selection](reports/hl_scaling.md) · [Figure](figures/x24_horizon.png)

**The first measured motion already carried calibration information.** On 24 new development devices the classical response estimate had 0.076 milliradian RMS error after one action. Adding 5 milliradians of measurement noise raised it to 16.755. The setup assumes highly repeatable motion and a known disturbance channel. [Identification experiment](reports/modular_adaptation.md) · [Figure](figures/x24_transient.png)

**Numerical search erased useful calibration in one failure case.** On 64 fresh development devices, giving the final Spin controller its earlier record restored 65.13 points [57.46, 72.45]. Both readers issued identical actions on every same-record comparison. Changing only the device in the original numerical contests erased the average advantage of the selected changes. [Three mechanism tests](reports/hl_scaling.md) · [Search paths](figures/x24_numerical_path.png)

**Pilot evidence on the value of waiting.** With heterogeneous finger offsets, a 32-action measurement completed the same 23/24 cases as an earlier 350-action calibration. Just eight actions gave 5/24 despite first pinch and elevation on every trial. These are six exchange pairs. [Calibration pilot and independent design](reports/modular_adaptation.md)

**Most tongs completions survived a large reduction in simulated overlap.** On 128 fresh starts shared by eight frozen controllers, faster contact response reduced mean peak finger–tool overlap from 7.55 to 2.85 mm. Completion fell from 1,022 to 1,008 of 1,024. Slower response cost 9.08 points [7.13, 11.04]. Two files accounted for 85 of its 95 failures. [Contact study](reports/modular_adaptation.md) · [Figure](figures/x24_compliance.png)

**A familiar device can look easier even when carrying memory costs work.** Across 256 fresh Spin triples, ten standalone short-job programs gained 10.13 points on return versus a different history. Clearing memory at both jobs earned 6.17 more points across switch and return together. Three of four groups passed the primary rule. Only one passed both sensitivity checks. [Return study](reports/continual_adaptation.md) · [Figure](figures/x24_switch_replication.png)

**One well-timed reading was enough in two tongs outages.** On 64 new device pairs a stale same-device measurement raised completions from 12 to 255 and 70 to 256 per 256 attempts. Giving fresh information one action too early changed no action. [Sensor experiment](reports/modular_adaptation.md) · [Figure](figures/x24_reading_age.png)

**Matching the size of the error did not preserve tongs success.** On a development screen the eight frozen programs completed 64/64 jobs with a common offset, 20/64 with opposite signs across fingers, and 15/64 with different signs inside each finger. D4 with sixteen estimates recovered 6/8 and 7/8. Only four exchange pairs. [Pilot and independent protocol](reports/modular_adaptation.md)

**Continuing three stopped numerical searches made all three worse on fresh devices.** Retained work fell by 4.05 and 69.54 points on Spin and 30.47 on tongs relative to the first minute. These three searches had already failed command checks. [Paired estimates](reports/hl_scaling.md) · [When the setup cost pays back](reports/economic_analysis.md) · [Workload figure](figures/x24_wait_risk.png)

**A single 20 ms step exposed a limit of the previously perfect cold tongs controller.** On 128 fresh devices, extending a sensor interruption from 24 to 25 extra readings cut success from 256/256 to 18/256. Restoring one reading in a longer fault recovered 256/256. Across eight programs an informed wait beat retention by 19.04 points, with wide conservative bounds. [Interventions and failures](reports/modular_adaptation.md) · [Figure](figures/x24_late_timing.png) · [Costs](reports/economic_analysis.md)

**Tongs often completed with less overlap.** On eight paired development starts, eight cold programs completed 64/64 jobs at native settings and 64/64 with a faster contact response. Mean peak collision overlap fell from 7.56 to 4.65 mm. A slower response gave 56/64. Two programs accounted for all eight losses. [Physical checks and new test](reports/modular_adaptation.md) · [Pilot estimates](tables/x24_compliance_pilot_effects.csv)

**What does one measurement carry?** In a four-pair tongs pilot, two interrupted motors completed 2/16 and 6/16 jobs. Providing a reading from earlier in the same trajectory at the decision time restored 16/16 each. Measurements from another device gave 0/16 and 4/16. Conservative bounds still include zero. [Interventions and physical audit](reports/modular_adaptation.md) · [Paired uncertainty](tables/x24_reading_pilot_effects.csv)

**Zero tongs successes hid different motor skills.** Across 640 shifted starts the last available standalone numerical versions pinched at least once on 71 starts. Validation selected versions that never pinched. Neither completed three pinches. With the inherited motor, 78 of 99 validation failures reached height but fell short of a third pinch. [Exploratory analysis](reports/hl_scaling.md) · [Event counts](figures/x24_numeric_stages.png)

**On tongs, a fresh hour search succeeded on 636 of 640 shifted jobs, with the same total after clearing memory.** Fixed-structure tuning from the first minute gave zero on those jobs even with validation. With an inherited motor, validation helped less once a missing file was replaced by the last available choice. [Comparison](reports/hl_scaling.md) · [Figure](figures/x24_validation.png)

**Spin records help at restart, with a setup cost.** In 15 independent hour-long searches on 128 new devices, retained minus reset over 50 actions was +34.66 points [25.54, 42.67] standalone and +26.08 [14.83, 39.81] modular. All six primary comparisons passed. A single short job could not repay discarded preparation. [Results](reports/startup_memory.md) · [Figure](figures/x24_restart.png)

**Current work.** Short-deadline discoveries continue. A tongs pilot exposed a timing failure in the previously unbeaten cold program. Moving the end of a sensor interruption by one command changed 8/8 to 0/8. A new [paired test](reports/modular_adaptation.md) is locked before sampling.

**Choosing a different program erased the measured need for a stored calibration during two tongs outages.** On 256 new devices, retention beat ordinary reset by 26.95 points [25.77, 28.06]. A cold motor selected on eight separate development devices completed all 1,024 interrupted jobs. Its own retained version did too. [Study and limitations](reports/modular_adaptation.md) · [All eight discoveries](figures/x24_pause.png)

**More discovery time saved actions on tongs, even after clearing memory.** The last half hour saved 36.43 actions per attempt with the correct record and 37.50 with no record. Most of the gain preceded the first pinch. Two searches drove almost all of the change. The short-deadline result for modules depended sharply on the deadline. [Timing and reversals](reports/hl_scaling.md) · [Figure](figures/x24_service_deadlines.png) · [Cost sensitivity](reports/economic_analysis.md)

**Validation protected a strong starting motor.** On 128 new Spin devices, numerical search with a validation reserve reached .930 in modules and .171 standalone. Hour-long searches reached .972 and .980. One avoided collapse explained almost the entire modular improvement over simply using the last available file. [Paired comparisons](tables/x24_validation_a_groups.csv)

### Twelve-hour evidence summary

[The twelve-hour review](reports/scientific_review.md) separates initial competence, reusable calibration and the value of continuing to update. The programs run without model calls. Under a stationary device, replacing a correct record can be disastrous even when clearing it is harmless.

![Retaining versus clearing or swapping a record on four matched cohorts](figures/x24_interim_memory.png)

The early advantage in Spin replicated on 256 independent devices. A distinct 128-device short-deadline study found gains over reset and freezing at one, with no conclusive advantage over separately discovered robust feedback. On 128 tongs histories the modular penalty from earlier calibration was 71.48 points [63.13, 79.38] after a hidden change. Longer searches brought standalone tongs to 99.69% after support and 99.84% without it. [Current estimates](tables/x24_interim_memory.csv) · [Ongoing and completed work](STATUS.md)

## Research record in chronological order

[Paired motor interventions](reports/modular_adaptation.md) show an advantage of .531 for live feedback over exchanged vertical motion across 32 pairs of starts. [Spin screens](reports/continual_adaptation.md) show that simple informed corrections can underperform robust feedback. No new held-out learning claim follows.

The new factorial intervention isolated a .539 [.406, .672] gain from matching table height instead of matching horizontal position when borrowing vertical motion. [Crossed comparison](tables/x24_factorial.csv)

In the first [paired pilots](tables/x24_pilot.csv), keeping state gained .064 for standalone Spin and .004 for the inherited module. Neither improved on a second support. A tongs module gained zero over reset despite a large swap penalty. All results are development estimates on one discovery per method.

**Prospective result.** Retaining a first calibration gained 16.76 rewarded actions by step 100 and 19.88 by step 1,000 across 256 unseen devices. Both co-primary tests passed. One of five programs was worse by step 1,000. [Full uncertainty and controls](reports/startup_memory.md)

[Changing dynamics](reports/continual_adaptation.md) revealed large gains from renewed identification over a frozen first estimate under drift. The latest observation alone matched a more complex recency rule after abrupt changes. These are engineered baselines. [The startup counterexample](reports/startup_memory.md) persisted under exact correction on new devices.

[Preparation and timing](tables/x24_preparation_effects.csv) separated in a second prospective experiment. Active motion beat equal waiting by 46.96 [42.53, 51.33] actions. The timer effect of 4.47 [1.18, 7.68] fell short of the prespecified ten. Restoring the motion brought one underperforming warm program back to cold performance. [Design and limitations](reports/startup_memory.md)

[Online Spin work](reports/continual_adaptation.md) over 50 episodes averaged .893 retained versus .856 reset under clean offsets. The advantage reversed to −.172 under drift and −.255 under switching. Both swap contrasts stayed positive. Six programs, eight development streams per condition. [Individual paired controls](tables/x24_online_summary.csv)

[Renewal experiment](tables/x24_renewal.csv) on 16 new 50-episode trajectories per condition. Recalibrating every other episode gained .0170 over reset under drift, .0055 under switching and .0028 with switching and gain uncertainty. One robust policy outperformed all six-program renewal averages.

[Paired tongs study](tables/x24_tongs_stability.csv) on 24 new devices. The two standalone programs changed from 28 to 22 and 10 to 8 successes out of 48 after a second support. Errors decreased in both. A symmetric one-microradian state perturbation changed 11.5% and 12.5% of outcomes respectively.

[Precision audit](reports/modular_adaptation.md) reproduced 384/384 original command digests, durations and outcomes. The signed one-microradian perturbations changed 23/192 outcomes under the original interface and 2/192 after rounding. The rounding intervention also affected unperturbed outcomes.

[Initial scaling controls](reports/hl_scaling.md) favored the five-minute standalone agents over restricted tuning on both tasks in one path each. A tongs module already saturated this small panel at one minute. The standalone tongs result survived memory exchange.

**Confirmed comparison reversal.** [Six programs on 128 new streams](reports/continual_adaptation.md) achieved .565 with retention or freezing after one, .206 after swapping and .855 with reset. The informed historical controller scored .843. A fixed program reached .899. The new [tongs height test](reports/modular_adaptation.md) split failure into missed lifts and failed pinch sequences.

**First hour-budget searches.** On separate development starts, both standalone programs crossed competence by minute 15. At the last checkpoint Spin gained .0073 [.0052, .0101] over reset. Both tongs programs scored 16/16 with or without memory. These are three independent trajectories, not fifteen independent searches. [Search evidence](reports/hl_scaling.md)

**Current sensing and stored knowledge.** One frozen tongs program succeeded on 48/48 starts with intact sensing under all three memory assignments. With selected observations suppressed, it scored 48/48 retained, 16/48 reset and 13/48 swapped. Providing the relevant readings only during the first 13 observations restored the observed ceiling. [Paired experiment](reports/modular_adaptation.md)

**Budget correction.** One fixed Spin discovery exceeded the cap. Comparisons using that campaign fixed-program mean have unequal search budgets. The four primary remount contrasts and the earlier startup replication use other programs. [Affected results and correction](reports/economic_analysis.md)

**Fixed comparator and packet timing.** On 64 new devices the earlier eligible fixed Spin program improved .0123 [.0075, .0174] over the over-budget version under remounts. A tongs program lost nine of 16 successes under 40 ms of feedback delay even with retained memory. [Sensitivity](reports/economic_analysis.md) · [Sensor timing](reports/modular_adaptation.md)

A change during movement cut a fixed motor's late rewarded fraction from 1.000 to .352. A separate 32-device screen recovered jump performance with live sensing. The same correction was ineffective on a gradual change. [Paired comparisons](reports/continual_adaptation.md) · [All results](tables/x24_observer.csv)

On 32 more Spin development devices the reward gain from a sensor correction fell by .347 [.283, .412] and .343 [.301, .387] when velocity inherited angle error. These are paired differences in gains for two motors. [Measurement model test](reports/continual_adaptation.md)

**Independent stationary Spin comparison.** Fifteen adaptive programs across three contracts reused the first calibration on 256 unseen devices. Standalone programs gained .0260 [.0060, .0580] over reset and .7150 [.5566, .8182] over exchange. No method group met the deployment or transfer rules. [Full comparison](reports/modular_adaptation.md) · [State audit](tables/x24_main_a_histories.csv)

A selector that retries a motor after poor rotation gained .0328 over freezing on discrete changes and lost .0278 on continuous changes. A separate experiment traced the short-deadline sensitivity to delayed calibration in one motor. [Choice study](reports/continual_adaptation.md) · [Numerical stress test](reports/startup_memory.md)

The first-50 reward fraction increased from .003 after 65 support actions to .515 after 66 on 64 new devices with varying actuator strength. All 64 produced a record at 66 and none at 65. This mechanism test concerns one particular program. [Full results and replication protocol](reports/startup_memory.md)

The changing-device discovery stage produced 15 eligible programs in 15 attempts. This is an availability result. The held-out outcome compares actual work over 50 episodes with four controls per adaptive group. [Protocol](reports/continual_adaptation.md)

Twenty dedicated one-minute sessions submitted on time. For short tongs searches inheriting a motor, the median command count was 184 at submission and 4,234 at the deadline. The main performance panel is sealed until all search paths finish. [Timing evidence](reports/hl_scaling.md)

With a change and return in offsets and motor strength, shortening jobs from 500 to 100 actions increased the full-history advantage over reset by .040 [.005, .078] for standalone and .029 [.011, .050] for inherited modules. This development study used 24 devices, five independent searches per group and pointwise intervals. [All comparisons](reports/continual_adaptation.md)

With a matched remount, giving two selected programs 140 instead of 100 actions improved the next short job by .209 [.140, .284] and .305 [.244, .363]. Gains on unchanged devices were near zero. [All 10 programs and caveats](reports/startup_memory.md)

**Tongs primary study.** Modules on the historical motor achieved .938 nominal versus .263 from scratch. The adjusted paired difference was +.676 [.509, .842]. Under shifted conditions, retaining memory gave −.002 [−.017, .012] over reset and +.709 [.574, .826] over exchange. [Results and control comparisons](reports/modular_adaptation.md)

**Single exchange on 256 Spin devices.** Programs developed under changing conditions gained .667 [.516, .771] from scratch and .722 [.657, .774] as modules over their stationary-development counterparts in the next nine jobs. Both loss-reduction checks also passed. [Adjusted results](reports/continual_adaptation.md)

**Fifty-job main study.** Continuous updates gained .0597 [.0142, .0982] from scratch and .0427 [.0097, .0713] for modules over a frozen first record. Gains over resetting were .0096 [−.0090, .0403] and −.0015 [−.0247, .0234]. Neither role cleared all four controls. [Primary results](reports/continual_adaptation.md)

**Repeated 100-action tasks.** The adjusted gain over reset was .0503 [.0024, .1220] for standalone programs and .0286 [.0019, .0598] for modules. Both also beat freezing after one job. The robust control was unresolved, and the number of failed jobs increased. [All 16 tests](reports/startup_memory.md)

**Controlled mismatch.** Larger discrepancies increased first-job writes in changing-development programs. Later deficits at .10 versus .30 radians differed by −.001 [−.029, .020] and +.003 [−.001, .008]. The proposed reversal in damage remains uncertain. [Analysis](reports/continual_adaptation.md)

**Tongs joint limits.** Under positive offset, removing only the thumb bias raised success by .156 [.063, .266] on 32 new matched magnitudes. Lift frequency stayed at 63/64. Completed third pinches rose from 52 to 62. [Paired contrasts](reports/modular_adaptation.md)

The [search audit](reports/hl_scaling.md) now covers six hour-budget paths. Between 5.5% and 18.0% of simulator commands returned after the last selection. Held-out scaling outcomes remain masked.

On 48 new tongs offset magnitudes, restoring the thumb before closing gained 9.4 points [1.0, 18.8] for positive shifts. An observation-only change gave 2.1 [−8.3, 12.5]. [Paired failure transitions](tables/x24_thumb_transitions.csv) · [Report](reports/modular_adaptation.md)

On 128 positive-shift starts, replaying a different vertical path rescued 20 failures and lost two successes. The change was +14.1 points [7.0, 21.9]. Negative shifts gave −1.6 [−4.7, 1.6]. [Paired interventions](reports/modular_adaptation.md)

Across 24 fresh development blocks, a familiar history gained .121 and .101 over another history after one short job. Over that intervening job and the return, all ten adaptive discoveries lost mean work versus two resets. [Results](reports/continual_adaptation.md) · [Individual estimates](tables/x24_return_burden.csv)

All 10,560 return-pilot episodes and 456 common prefixes passed independent checks. The [independent study](reports/continual_adaptation.md) is fixed at 256 separate physical triples. Its pilot is excluded.

An observation-only tongs change raised success from 111 to 122 on 128 development starts. Saving an estimate also yielded 122. Exchanging same-sign estimates yielded 37. [Operational controls](reports/modular_adaptation.md) · [Figure](figures/x24_operational.png)

Both preselected Spin cases passed four prospective return tests each. Over a short intervening job and the next return, two resets gained 4.61 and 5.05 percentage points. [Independent evidence](reports/continual_adaptation.md) · [Eight adjusted intervals](tables/x24_history_tests.csv)

A one-constant intervention on two programs reduced long failure streaks at some earlier timings. The latest timings maximized average work in both. Both selected versions missed more jobs than resetting during sustained changes. [Paired results](reports/continual_adaptation.md) · [Table](tables/x24_repair_effects.csv)

Contact measurements raised development success by 7.44 points [2.08, 13.69] over a global choice under equal weight on seven friction levels. The sign reversed outside the lowest level. [Study](reports/modular_adaptation.md) · [Paired estimates](tables/x24_contact_effects.csv)

In 1,024 matched starts on 256 devices, retention gained .29 points [−.78, 1.37] over current sensing and met the ±2 point equivalence rule. It gained 50.68 points over a same-sign peer. [Three primary decisions](reports/modular_adaptation.md) · [Intervals](tables/x24_wrist_effects.csv)

**Continuous contact study.** In 64 independent blocks with 256 friction settings, prior grasp selection achieved 651/768 against fixed 629/768. The adjusted interval on the difference was [−0.26, +5.86] points. The 8.81-point advantage against exchange passed. A separate 48-start intervention found a much larger sensitivity to traction during closure for one of the two motors. [Study](reports/modular_adaptation.md) · [Rates](tables/x24_continuous_arms.csv) · [Timing](tables/x24_phase_effects.csv)

**Charging for failed attempts.** On all 768 starts, both contact policies had the same successes at 350 as at 1,000 actions. Matching the shorter limit gave 3.287 completions per 1,000 commands for fixed D4 and 3.267 for the selector before setup. [Economics](reports/economic_analysis.md) · [Paired differences](tables/x24_cutoff_pairs.csv)

Eight memory-free movement adjustments failed to improve the original tongs controller on 32 new development starts across four continuous settings each. The original achieved 109/128 and the closest alternative achieved 108. A delayed ascent raised lift counts without changing success on the lowest band. [Milestones](figures/x24_closure.png) · [All results](tables/x24_closure.csv)

**A movement that broke an existing grasp.** An extra pinch reduced tongs success from 91 to 14 of 128 paired varied settings. With a later ascent, the same comparison was 100 versus 97. No variant met the lowest-range improvement criterion. [Paired results and uncertainty](reports/modular_adaptation.md)

**Twenty-one paid jobs under an unknown replacement rate.** On 48 paired development histories, the actual advantage of retention over reset changed from +8.35 to −8.55 points for standalone programs and +5.62 to −8.16 for modules when per-job replacement probability went from zero to 50%. Both comparisons counted the cold start. [All seven risks](reports/continual_adaptation.md)

**History length.** Across 16 role, deadline and turnover combinations the largest positive full-history gain over one recent job was 0.51 percentage points. Under 50% turnover and a 100-action deadline, the full history lost 4.99 points for standalone programs and 3.24 for modules. These are paired development diagnostics. [All contrasts](reports/continual_adaptation.md)

**Learning when to clear state.** Under an equal mixture of four replacement rates, the best motion-triggered rule cleared at every opportunity on short jobs. At 500 actions it lost .51 points against tuned periodic clearing. The same-rate informed scheduler and full remount notification achieved .3813 and .3973 versus .3551 for periodic selection on short jobs. [Results and uncertainty](reports/continual_adaptation.md)

### Calibration consistency on short jobs

Across ten programs and 24 paired development settings, a monitor gained 1.38 points of useful work over tuned resetting, with .37 additional missed jobs per 21. Transplanting only the decision from a history with the same turnover probability changed mean work by less than .1 point. The longer deadline failed the development rule. [Paired estimates](tables/x24_readout_effects.csv) · [Study](reports/continual_adaptation.md)

### Equal average turnover can give opposite conclusions

On 128 fresh pairs, the short-job monitor gained 1.42 points [1.13, 1.70] over reset with wide differences in replacement risk. Uniform 40% risk instead lost 2.03 points. The difference of these effects was 3.45 [2.98, 3.92]. The monitor and a same-risk donor decision met equivalence within one point. Exchanging actual calibration values cost 8.55 points. All intervals above are adjusted for ten comparisons and conditional on the fixed program portfolio. [Discovery sensitivity](tables/x24_regime_tests.csv) · [Figure](figures/x24_regime.png)

### Is it worth revisiting the decision?

In the wide mixture, using a donor decision at an unrelated rate lost 1.65 points vs reset. Matching the replacement rate added 2.99. The recipient's own decision added another .08. A separate development test of clearing after slow motion and trying again did not pass. [Decomposition](tables/x24_allocation.csv) · [Negative result](reports/continual_adaptation.md)

### Ranking before deployment

The highest development work was .4230 for standalone adaptation, .4354 for a module and .5023 for robust fixed control. These are development numbers on a separate bank. The comparison on 128 fresh pairs is locked. [Full ranking](tables/x24_ranking.csv)

### Preparation as part of the motor skill

The 64-device development comparison found +.51 points [−1.66, +2.83] for earlier release with the previous estimate over feedback on the noisy gain law. A fixed release after 12 actions beat waiting the same time by 15.59 points. The screen did not qualify. [Report](reports/startup_memory.md) · [All estimates](tables/x24_launch.csv)

### Fair ranking changes the answer

On 128 unseen pairs the selected fixed feedback program won all twelve comparisons against selected adaptive programs. Wide risk work was .5014 versus .4191 standalone and .4346 modular. Mean random fixed work was only .3107. [Adjusted comparisons](tables/x24_rank_test.csv) · [Ranking and sensitivity](reports/economic_analysis.md) · [Figure](figures/x24_ranked.png)

### Startup reversals

In a 64-device crossed experiment, moving before release gained 2.88 points [0.72, 5.04] over immediate use of a stored estimate and only .43 points [−1.24, 2.09] over current feedback. With arm posture fixed, changing the rotor angle reversed the effect in 69.5% of four-angle sets. [Study and interpretation](reports/startup_memory.md) · [Figure](figures/x24_grid.png)

### Continued launch learning on development settings

After the first calibration, an engineered rule gained 2.85 points [1.69, 4.19] on nearly repeated starts, .92 [.09, 1.81] on broader repeats and approximately zero on independent starts. Only the tight schedules passed the development criterion. All 12,800 action sequences on the follow-on jobs matched in live replay. [Evidence](reports/continual_adaptation.md) · [Learning curves](figures/x24_recurrence.png)

### Crossed donor pilot verified

The observation-only program matched all 3,696 original motor controls in the pilot. The study of device and layout identity has 64 independent blocks and eight tests. Pilot data do not enter the main comparison. [Frozen design](reports/continual_adaptation.md)

### Offline information and live outcomes

On tightly repeated development starts the same live rule reached .5414 without an initial table and .5603 with it. Holding the full initial rule gave .5319. On independent starts the full fixed and live rules both reached .5339. [Experimental controls](reports/continual_adaptation.md) · [Curves](figures/x24_offline.png)

### Matching the starting layout and the physical device

The locked comparison on 128 devices and 128 layouts found +3.26 points [2.40, 4.19] from continued updates at tight recurrence, versus −.017 [−.042, .007] on independent starts. On tight starts, matching the device with layout fixed gained 1.14 points [.67, 1.68]. The conditional layout match gained 3.00 [2.16, 3.91]. [Eight tests](tables/x24_fixture_tests.csv) · [Interpretation](reports/continual_adaptation.md)

### Resource and audit evidence

All 15 archived long searches have been checked at every deadline. Independent performance remains sealed. A new physical match pilot reproduced every chosen launch. [Exposure by cutoff](reports/hl_scaling.md) · [Pilot audit](reports/continual_adaptation.md)

### What does a matched history contribute?

[Independent factorial replication](reports/continual_adaptation.md) on 128 blocks found .57856 work with continuing updates versus .55050 after freezing the initial state. The paired improvement was .02807 [.02055, .03630]. Matching actuation yielded .00937 [.00543, .01380]. Matching the donor's encoder bias yielded .00077 [−.00073, .00248]. Intervals account for eight comparisons. These results describe one researcher-designed learner on tightly recurring starts. The [Turn gate closed](reports/transfer_followup.md). [Figure](figures/x24_property.png) · [All estimates](tables/x24_property_tests.csv)

### Temporary actuator changes on 128 development devices

The same engineered controller scored .56268 [.54456, .58063] across 51 paid jobs. Retaining later experience gained .02298 [.01591, .03039] over freezing the initial calibration, but only .00172 [−.00080, .00438] over freezing at the change. The gain over practice on an otherwise identical unchanged robot reversed sign on return. No rule advanced. [All intervals](tables/x24_switchback_effects.csv) · [Control logic](reports/continual_adaptation.md)

### Return loss and missed practice

The [restoration control](reports/continual_adaptation.md) on the same development sequences found −.00089 [−.00514, .00330] for learning at the changed setting versus pausing and resuming. Lost practice at the original setting contributed −.00609 [−.01025, −.00216]. An arithmetic discrepancy changed two decisions in a control history. Exact counts under all six tie orders preserved the main pattern. [All contrasts](tables/x24_rewind_terms.csv) · [Figure](figures/x24_rewind.png)

### Numerical budget audit

Four development branches attempted 14,603 new programs. There were 525 invalid proposals and 3,365 valid ties with the incumbent. The two tongs branches attempted 708 and 1,170 proposals with almost identical command limits. [Exact breakdown and limitations](reports/hl_scaling.md) · [Figure](figures/x24_search_use.png)

At 14:07 UTC, 18 one-hour searches had supplied all 90 checkpoints. The held-out comparison remains masked. On the earlier return screen the first job with live history gained 0.40 points [−0.40, +1.32] over the restored record, despite a 2.83-point advantage [0.77, 5.20] over erasure. [Evidence](reports/continual_adaptation.md) · [Clock audit](reports/hl_scaling.md)

**Tongs startup pilot.** Early loss of 12 finger updates caused no retention advantage on six new devices. Both adaptive programs achieved 12/12 with their own record or reset. A persistent 40 ms delay reduced standalone performance to 7/12 in both conditions. Three independent pairs cannot demonstrate equivalence. [Report and next protocol](reports/modular_adaptation.md) · [Figure](figures/x24_packet_dev.png)

In 24 paired layouts at 11 tongs actuator offsets, retaining memory rescued 56/72 large negative cases and 0/72 matched positive cases during an initial interruption. Restoring one fresh reading reproduced all 264 intact command paths. This source-informed intervention concerned a single program. [Diagnostic](reports/modular_adaptation.md) · [Figure](figures/x24_packet_sign.png)

**New tongs diagnostics.** On the negative side of 24 matched layouts, a one-tick wait equaled the observed success count of retention during the shorter tested startup fault. A targeted wait lost seven starts under a longer interruption. Separately, a numerical candidate could complete 34 of 39 cases after simulator clipping while earning valid credit on 14. [Waiting](reports/modular_adaptation.md) · [Bounds](reports/hl_scaling.md)

**X109.** Equal 18-tick pauses yielded 0/20 and 20/20 tongs successes on 20 negative-offset layouts. Holding sensed wrist position rescued 16 over cold and matched the observed retained success count. [All interventions](reports/modular_adaptation.md) · [Figure](figures/x24_pose.png)

**X110.** Jitter after buffering changed success of a wrist hold triggered by identical packets from 16/16 to 1/16 at negative offsets. Waiting a fixed 25 commands preserved 16/16. Opposite-sign memories harmed six positive-offset cases with no recovery above cold. [Paired results](reports/modular_adaptation.md)

**X112 scenarios.** With 50 subsequent jobs and a charged support, retention lost .020 completions per thousand commands at 25% faults and gained .051 at 50% versus a tolerance-based wait. [Economic analysis](reports/economic_analysis.md) · [Figure](figures/x24_fault.png)

**Search availability.** The 20 long adaptive paths supplied 100 deadline versions, and one fixed path supplied five more. The final completed numerical branch had no eligible parameter at its starting point. [Measurements and new history diagnostic](reports/hl_scaling.md) · [Outage cohort commitment](reports/modular_adaptation.md)

**X113 and X114.** Across five final standalone tongs searches and 24 development devices, an earlier support changed 0/120 physical-history prefixes but 120/120 forced-history prefixes relative to the latest support alone at the stated action threshold. All ten Spin programs returned the first record unchanged after a second support. [Report and aggregate results](reports/hl_scaling.md)

In the [tongs remount pilot](reports/continual_adaptation.md), live modular memory lost 87.5 points [68.3, 100] versus reset on 12 new development histories. Live standalone control and reset both achieved 120/120.

The [matched calibration design](reports/continual_adaptation.md) passed 455 direct replay comparisons on development inputs. Performance for the 128 new histories is unobserved. The [risk analysis](reports/economic_analysis.md) will reuse only the published sensor aggregates.

The [discovery audit](reports/hl_scaling.md) found that the final source first appeared after 30 minutes in 20 of 20 hour-budget adaptive sessions. Only 14 of 20 still filed new syntax in the final quarter. The clock alone cannot establish improved held-out performance.

[Numerical Spin development](reports/hl_scaling.md) issued 229,802,654 commands in 15,447 rounds and selected 9,132 proposals. Two of twenty branches stopped on an invalid incumbent. No independent score is inferred from the training criterion.

A single coefficient change caused illegal actions in 12/39 and 17/39 Spin development settings. Reverting it in isolation removed every observed violation. [Limits and paired intervals](reports/hl_scaling.md)

**Longer discovery mainly improved Spin control.** On five independent paths and 640 unseen devices, standalone programs rose from .116 at one minute to .962 at fifteen and .980 at sixty. Reset scored .975 at sixty. Substituting a peer record cost .799 relative to the correct record. [Discovery curves](figures/x24_scale_a_curves.png) · [Evidence and limits](reports/hl_scaling.md)

**A good calibration rescued two tongs programs during a sensor outage.** Across eight controllers, early interruption made a saved record worth 22.75 percentage points over reset. Two programs supplied 464 of 466 net rescues. When the support had the same fault, the advantage vanished. [Study](reports/modular_adaptation.md) · [Figure](figures/x24_outage.png)

**A numerical search lost a working Spin controller.** On 39 development settings the same program structure fell from .932 to .001 after the last half hour of local optimization. Changing just the estimator reproduced nearly all the loss. [Trajectory and paired interventions](reports/hl_scaling.md) · [Figure](figures/x24_drift.png)

**A short wait recovered most of the outage loss in a pilot.** On eight development devices, saved calibration won 128/128 interrupted jobs. Reset won 89 and each waiting strategy won 122. A cold program chosen on those data won all 24 of its own jobs. [Fresh test commitment](reports/modular_adaptation.md) · [Cost scenarios](reports/economic_analysis.md)

**Matched history.** On 128 new tongs histories, keeping an obsolete record reduced success by 71.48 percentage points [63.13, 79.38] after five new jobs for modules. The matched standalone loss was .08 points. [Readouts, support work and controls](reports/continual_adaptation.md) · [Three primary tests](tables/x24_switch_primary.csv)

**Independent tongs search.** Across 320 new devices, standalone programs reached .9969 with prior calibration, .9984 from reset and .9984 with a peer record. With the inherited motor the respective rates were .9984, .9953 and .2453. [Full comparison](reports/hl_scaling.md) · [Primary intervals](tables/x24_scale_d_effects.csv)


## [Adaptive heuristic learning](reports/adaptive_hl.md)

**Spin shows a small one-time benefit.** Relative to reset, reward rose by 0.019 after one episode and stayed there. The robust fixed comparison is inconclusive. Swapping states is highly damaging, which explains most of the much larger matched-versus-swapped difference. The effect-size gate for Turn was missed. An exploratory [timing analysis](figures/ahl_timing.png) locates most of the benefit in the first 100 actions.

**Tongs remains unresolved.** Success rose from 15.9% with reset to 19.4% with correct memory. The paired interval includes no benefit. Classical calibration with a stronger historical controller achieved 75.0%. The newly generated controllers also struggled without offsets. Neither task qualified for a transfer test. [Main adaptation curves](figures/ahl_full.png).

**New primary study.** All 17 earlier controllers remain frozen. We screened 28 physical settings on development starts. On 16 new development devices, mean Spin reward fell from 0.937 to 0.132 with encoder shifts and returned to 0.937 with informed correction. Tongs success fell from 87.5% to 15.6% with shifted joint targets and recovered to 84.4%. These are feasibility checks. [Full screen](tables/ahl_shifts.csv).

**Main Spin** (5 × 64). Correct memory scored 0.900 after ten episodes. Gains over reset, swapped and robust were 0.019 [0.001, 0.038], 0.766 [0.672, 0.856], 0.015 [-0.004, 0.036], respectively.

**Main Tongs** (5 × 64). Correct memory scored 0.194 after ten episodes. Gains over reset, swapped and robust were 0.034 [-0.031, 0.097], 0.113 [0.022, 0.234], 0.025 [0.000, 0.066], respectively.

**Discovery complete.** Five independent Codex sessions per task produced ten adaptive and ten robust programs. Both device banks were drawn after the respective program locks. [Discovery costs](tables/ahl_discovery.csv).


## [From-scratch heuristic learning](reports/from_scratch_hl.md)

First study, 15 programs tested. Follow-up, 2 additional programs tested. [Development curves](tables/hl_learning.csv). The original calibration track remains separate.

Three fresh contexts per task produced 15 executable policies. On shared unseen starts, Spin averaged **0.876** reward and Turn Easy **0.918**. The native DexJoCo checks passed **26/48** times for tongs and **47/48** for mouse. These are nominal control results. They leave cross-device adaptation open.

**The pen metric warrants review.** One program passed the published numerical rule on 100 of 1,024 releases. None of those trajectories completed a full horizontal turn of the pen axis at the sampled rate. An additional 5 ms replay found the same discrepancy and substantial variation in which releases passed. [See the aggregate diagnostic](figures/pen_winding.png) and [test intervals](tables/hl_test.csv).

**Additional replication.** Spin A4 achieved 0.932 mean score and passed 64/64. Its paired gain over exchanging actions was 0.931 [0.922, 0.939]. Tongs D4 achieved 0.906 mean score and passed 58/64. Its paired gain over exchanging actions was 0.469 [0.297, 0.625]. [Comparison figure](figures/hl_playback.png). On the published CPU check the three frozen pen programs passed 0, 12 and 0 of 128 releases. None of the 12 passing trajectories spanned a complete horizontal turn at 5 ms resolution. The extra runs stay separate from the first blind tests.


[Advisor briefing](STATUS.md) · [All study reports](EXPERIMENTS.md)

## Finger on new devices

Mean per-step reward on a 0 to 1 scale. Positive contrasts favor the first matched-label student. Intervals resample whole device pairs 5,000 times. Each of 96 devices has 16 fresh starts per condition in the primary distribution.

| Comparison | Student | Control | Difference [95% paired interval] |
|---|---:|---:|---:|
| Spin vs reset | 0.2492 | 0.1449 | +0.1044 [0.0840, 0.1243] |
| Spin vs swapped state | 0.2492 | 0.2399 | +0.0093 [0.0040, 0.0154] |
| Spin vs tuned fixed | 0.2492 | 0.2322 | +0.0171 [0.0122, 0.0224] |
| Turn vs cold | 0.3263 | 0.3251 | +0.0012 [−0.0064, 0.0088] |
| Turn vs swapped state | 0.3263 | 0.3281 | −0.0018 [−0.0071, 0.0032] |
| Turn vs direct target calibration | 0.3263 | 0.3503 | −0.0240 [−0.0371, −0.0122] |
| Turn vs classical identification | 0.3263 | 0.3512 | −0.0250 [−0.0379, −0.0131] |

![Source calibration curve with controls](figures/adaptation.png)

**Tail risk.** On 10.4% of devices, the student lost more than 0.05 target reward relative to cold start. Against direct calibration, this fraction was 27.1%. The primary student failed the 0.20 episode threshold in 63.0% of target episodes. No execution exception or calibration fallback occurred.

**Extrapolation.** Across 16 additional pairs with greater attenuation, the student improved on cold start by 0.0861 [0.0582, 0.1170]. Its advantage over swapped memory was 0.0056 [−0.0036, 0.0160]. This distinction changes the scientific interpretation.

## Other measured outcomes

| Study | Outcome |
|---|---|
| Analytic slider | Correct and shuffled fits both achieved 99.97% target success. |
| Simulated puck | Removing timing reduced target success from 100% to 52.73%. |
| Pen | Per-object search trailed the tuned global action by 2.68 percentage points [−8.93, 2.23]. |
| Small language model | One of 18 open candidates passed the restricted interface after normalization. It always returned the neutral state. |

## Aggregate tables

- [Finger means, intervals and risk](tables/finger.csv). Every row is a condition mean. The last three contrast columns subtract the named condition from the first matched-label student.
- [Cost sensitivity](tables/costs.csv). Values are hypothetical dollars per threshold success. Lower and upper bounds use paired device resampling.
- [Pen outcomes](tables/pen.csv). Success differences compare against the global fixed setting.
- [Puck outcomes](tables/puck.csv). Differences compare correct state with the named control.

## Subsequent results

- 2026-12-30 · [DexJoCo · Independent replication on mouse and glasses](reports/study-0010.md) · The glasses advantage did not replicate. Matching changed success by −1.56 percentage points on glasses and −7.81 points on mouse. Both intervals include zero.
- 2026-12-30 · [How much depends on exact sensor readings?](reports/study-0009.md) · The no-label winner’s gain MAE rose to 0.0239 at the highest noise level. The corrupted-label winner had the lowest error there.
- 2026-12-30 · [DexJoCo · Finger delay on unseen starts across six tasks](reports/study-0008.md) · Correct lag lost 18.75 percentage points against swapped lag on mouse. Folding glasses gained 31.25 points in a secondary screen.
- 2026-12-30 · [Can a source-only model discover calibration without labels?](reports/study-0007.md) · The no-label program transferred with match effect +0.0461 [+0.0095, +0.0783]. Correct labels added no clear benefit.
- 2026-12-30 · [What survives selection on independent devices?](reports/study-0006.md) · In fresh pools, fidelity-only minus reward-only increased turn reward by +0.0125 [+0.0068, +0.0186] and changed the matching effect by +0.0073 [-0.0063, +0.0203].
- 2026-12-30 · [DexJoCo · Can lag be calibrated across tasks?](reports/study-0005.md) · Matched versus swapped preview recovered 0.375 on tongs and 0.125 on mouse. The mouse interval included zero.
- 2026-12-30 · [DexJoCo 1 v1.1 · From tongs to mouse clicks](reports/study-0004.md) · On 16 new mouse starts, matched memory scored 12/16 and swapped memory 13/16. Known calibration did not improve on reset.
- 2026-12-30 · [What does reward-only selection discard?](reports/study-0003.md) · Fidelity-only selection reduced teacher error in both pools. Source reward also fell in both.
- 2026-12-30 · [How often does reuse hurt a device?](reports/study-0002.md) · The student lost over 0.05 target reward against direct calibration on 27.1% [17.7%, 36.5%] of devices.
- 2026-12-30 · [What survives a memory swap?](reports/study-0001.md) · On the primary turn task, the difference in matching effects between classical identification and the student was +0.0286 [+0.0148, +0.0437].
