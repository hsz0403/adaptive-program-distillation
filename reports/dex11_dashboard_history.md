# Previous research dashboard

Archived on January 2, 2027. For the current questions, evidence and blockers, see the [latest briefing](../STATUS.md). The dated entries below describe the project at the time they were written.

---

# What Survives Program Distillation?

## [Dexterous manipulation frontier](../reports/dex11_overview.md)

A new state-based benchmark study covers six single-arm and five bimanual tasks. The earlier adaptation results remain frozen.


**Latest campaign**  [Can frozen programs continue learning?](../reports/campaign_24h.md) · [Current advisor briefing](../STATUS.md)


**Current study**  [Adaptive heuristic learning](../reports/adaptive_hl.md)  ·  [Paired evidence](../STATUS.md)

### Measuring adaptation and cross-task transfer in executable robot policies

**[From-scratch heuristic learning](../reports/from_scratch_hl.md)**

**[Advisor briefing](../STATUS.md)** · [Experiment index](../EXPERIMENTS.md) · [Results](../RESULTS.md) · [Costs](../COSTS.md) · [Roadmap](../ROADMAP.md)

A robot learns about its actuators while spinning a mechanism. Can the same calibration help it reach a different goal? We freeze the program, change the task and swap its memory with another device’s. The difference reveals how much the identity of the device matters.

![Turn reward gained by matching the device, with grouped confidence intervals](../figures/matching.png)

- **[Source selection](../reports/study-0006.md)** improved target reward in one program family. The extra benefit of matching a particular device is uncertain.
- **[Independent Codex writers](../reports/study-0007.md)** discovered accurate estimators even without teacher labels. The first numerical teacher was less accurate than the programs.
- **[DexJoCo](../reports/study-0010.md)** gave different answers on restored demonstrations and new scenes. Several controls failed to improve on reset.

This public dashboard contains simulation evidence and [scientific limitations](../FINDINGS.md). The original study, *Compile Once, Adapt Many?*, remains available in the [initial evaluation](../reports/finger.md). This project has no physical deployment evidence or demonstrated economic break-even.

## [Adaptive heuristic learning](../reports/adaptive_hl.md)

[Screened shifts](../tables/ahl_shifts.csv) · [Current assessment](../STATUS.md)

---

# Advisor briefing

## [Dexterous manipulation frontier](../reports/dex11_overview.md)

January 2, 2027 at 04:33 UTC. Bracing reduced peak camera displacement by 2.98 mm with live control and 3.00 mm during playback of undisturbed commands. On the same 24 layouts, late recovery could still depend on current measurements.

One ego image yielded two official assembly passes in 12 development starts. Neither passed the physical insertion audit. Exact initialization plus a single later peg measurement gave 12 entries and no complete insertions.

The 11-task observation sweep, delayed-lift study, sensor dropout study and fresh push tests are in progress. Source-only estimator discovery has begun. Next milestones are verification of the randomized instruction panel and paired timing tests. Official and physical outcomes remain separate.

[Camera](../reports/dex11_bracing.md) · [Timing](../reports/dex11_active.md) · [RGB](../reports/dex11_ego.md) · [Watering](../reports/dex11_watering.md) · [Transfer design](../reports/dex11_world.md) · [Matrix](../tables/dex11_main_results.csv)


## X24 final review and handoff

X24 is closed to new experiments. The cutoff was January 1, 2027 at 04:58 UTC. All 803 allocations have settled. The [final review](../reports/scientific_review.md) explains the evidence on motor competence, first-episode identification, continued updating and discovery budgets. The final three short sessions never started. X173D remains excluded for lack of independent verification. DEX11 is queued separately pending verification of this release and the private handoff. Earlier progress entries below are historical.

## [Adaptive HL campaign](../reports/campaign_24h.md) · December 31, 2026

**[Twelve-hour scientific assessment](../reports/scientific_review.md)** · [Main results](../RESULTS.md) · [Next experiments](../ROADMAP.md) · [Measured cost](../COSTS.md)

**Previous work before closeout.** Two independent evaluations are ready for fresh sampling after publication of the protocols below. Nine recurring-start discovery blocks finished, with all three remaining sessions interrupted before starting. The service deadline and ten-block reporting rule remain in force. The separate 11-task study is pending.

**A passive copy could lose much of a controller’s useful work.** On 12 development devices the loss averaged 9.20 points for standalone Spin programs and 0.18 with inherited motors. In a separate tongs pilot, changing contact response only late in a job hurt more than changing it throughout. Both findings need new data. [Spin](../reports/continual_adaptation.md) · [Tongs](../reports/modular_adaptation.md) · [Individual programs](../figures/x24_observed.png)

**A first reading could replace a stored one on the same hand.** Across 128 unseen hands, D4 completed 228/256 jobs after one measured action versus 45/256 without correction. A prior reading applied at the same time reproduced all 256 action sequences. Measurement noise reduced one-action completion to 177/256. Eight commands recovered 224/256. [Independent test and limits](../reports/modular_adaptation.md) · [Figure](../figures/x24_new_hand.png) · [Cost of reuse](../reports/economic_analysis.md)

**The right calibration mattered. Its age mattered less.** D4 completed 447/512 mixed-offset tongs jobs using a prior estimate and 447/512 using a fresh 32-action probe. A different device's record completed 98. Reuse saved 27.85 production commands on average before the 350-action setup. [Paired results](../reports/modular_adaptation.md) · [Costs and completion](../figures/x24_cold_hand.png)

**Sign changes exposed a limit of tongs calibration.** Across eight frozen programs and 128 unseen devices, success fell from 99.76% to 36.67% or 35.69% when offsets of unchanged magnitude differed in sign. Per-joint calibration on D4 recovered 82.03% and 91.80%. Correct memory offered no clear gain over reset. [All eight tests](../reports/modular_adaptation.md) · [Figure](../figures/x24_offset_laws.png)

**Clearing a Spin record could pay back its initial cost.** Under drift, ten short-job standalone discoveries lost 5.03 work points on each scheduled reset and recovered 1.95 to 2.66 points on each of the next four jobs. The ranking depended on how often the robot paid for a new measurement. [Secondary analysis](../reports/continual_adaptation.md) · [Figure](../figures/x24_paid_history.png)

**One action sometimes replaced a prior tongs calibration.** In a six-pair development pilot, using the first 20 ms response restored 21/24 jobs versus 3/24 after the same uncorrected wait. Current and prior estimates were identical. Adding 5 mrad noise reduced completion to 16/24. A less accurate 32-action alternative completed 24/24. [Pilot and independent test commitment](../reports/modular_adaptation.md)

**A tongs pilot reversed on 128 fresh layouts.** With slower contact response, standalone live feedback completed 410/512 jobs versus 375/512 with a substituted nominal prefix. Live commands gained 6.84 points [0.39, 13.28] and saved 47.62 actions. Conservative bounds include zero. One of four programs did worse. [Paired results](../reports/modular_adaptation.md) · [Failure cases](../figures/x24_action_rescue.png)

**Short histories improved work on changing devices.** In 60 independent five-minute Spin searches and 128 unseen devices, updating beat freezing after job one by 6.64 points from scratch and 1.56 with a motor. Neither role clearly beat clearing every five jobs. Only the modules cleared all four comparison thresholds including independently synthesized fixed feedback. [Primary results](../reports/continual_adaptation.md) · [Program selection](../reports/hl_scaling.md) · [Figure](../figures/x24_horizon.png)

**The first measured motion already carried calibration information.** On 24 new development devices the classical response estimate had 0.076 milliradian RMS error after one action. Adding 5 milliradians of measurement noise raised it to 16.755. The setup assumes highly repeatable motion and a known disturbance channel. [Identification experiment](../reports/modular_adaptation.md) · [Figure](../figures/x24_transient.png)

**Numerical search erased useful calibration in one failure case.** On 64 fresh development devices, giving the final Spin controller its earlier record restored 65.13 points [57.46, 72.45]. Both readers issued identical actions on every same-record comparison. Changing only the device in the original numerical contests erased the average advantage of the selected changes. [Three mechanism tests](../reports/hl_scaling.md) · [Search paths](../figures/x24_numerical_path.png)

**Pilot evidence on the value of waiting.** With heterogeneous finger offsets, a 32-action measurement completed the same 23/24 cases as an earlier 350-action calibration. Just eight actions gave 5/24 despite first pinch and elevation on every trial. These are six exchange pairs. [Calibration pilot and independent design](../reports/modular_adaptation.md)

An hour of search produced competent standalone controllers on both tasks. Correct records added under one point over reset in all four final groups. In three groups a wrong record cost over 75 points. The same controller can use a record extensively and still do nearly as well without it.

![The difference between sensitivity to a wrong record and benefit over reset](../figures/x24_interim_memory.png)

The startup effect replicated on new devices. Short jobs under changing dynamics also showed gains over freezing after one and over reset. The remaining questions are whether agents discover useful learning across repeated starts, and whether the expected adaptive program justifies its cost against a strong fixed alternative.

**More discovery time saved actions on tongs, even after clearing memory.** The last half hour saved 36.43 actions per attempt with the correct record and 37.50 with no record. Most of the gain preceded the first pinch. Two searches drove almost all of the change. The short-deadline result for modules depended sharply on the deadline. [Timing and reversals](../reports/hl_scaling.md) · [Figure](../figures/x24_service_deadlines.png) · [Cost sensitivity](../reports/economic_analysis.md)

**Validation protected a strong starting motor.** On 128 new Spin devices, numerical search with a validation reserve reached .930 in modules and .171 standalone. Hour-long searches reached .972 and .980. One avoided collapse explained almost the entire modular improvement over simply using the last available file. [Paired comparisons](../tables/x24_validation_a_groups.csv)

**Choosing a different program erased the measured need for a stored calibration during two tongs outages.** On 256 new devices, retention beat ordinary reset by 26.95 points [25.77, 28.06]. A cold motor selected on eight separate development devices completed all 1,024 interrupted jobs. Its own retained version did too. [Study and limitations](../reports/modular_adaptation.md) · [All eight discoveries](../figures/x24_pause.png)

**Spin records help at restart, with a setup cost.** In 15 independent hour-long searches on 128 new devices, retained minus reset over 50 actions was +34.66 points [25.54, 42.67] standalone and +26.08 [14.83, 39.81] modular. All six primary comparisons passed. A single short job could not repay discarded preparation. [Results](../reports/startup_memory.md) · [Figure](../figures/x24_restart.png)

**On tongs, a fresh hour search succeeded on 636 of 640 shifted jobs, with the same total after clearing memory.** Fixed-structure tuning from the first minute gave zero on those jobs even with validation. With an inherited motor, validation helped less once a missing file was replaced by the last available choice. [Comparison](../reports/hl_scaling.md) · [Figure](../figures/x24_validation.png)

**Zero tongs successes hid different motor skills.** Across 640 shifted starts the last available standalone numerical versions pinched at least once on 71 starts. Validation selected versions that never pinched. Neither completed three pinches. With the inherited motor, 78 of 99 validation failures reached height but fell short of a third pinch. [Exploratory analysis](../reports/hl_scaling.md) · [Event counts](../figures/x24_numeric_stages.png)

**What does one measurement carry?** In a four-pair tongs pilot, two interrupted motors completed 2/16 and 6/16 jobs. Providing a reading from earlier in the same trajectory at the decision time restored 16/16 each. Measurements from another device gave 0/16 and 4/16. Conservative bounds still include zero. [Interventions and physical audit](../reports/modular_adaptation.md) · [Paired uncertainty](../tables/x24_reading_pilot_effects.csv)

**Tongs often completed with less overlap.** On eight paired development starts, eight cold programs completed 64/64 jobs at native settings and 64/64 with a faster contact response. Mean peak collision overlap fell from 7.56 to 4.65 mm. A slower response gave 56/64. Two programs accounted for all eight losses. [Physical checks and new test](../reports/modular_adaptation.md) · [Pilot estimates](../tables/x24_compliance_pilot_effects.csv)

**A single 20 ms step exposed a limit of the previously perfect cold tongs controller.** On 128 fresh devices, extending a sensor interruption from 24 to 25 extra readings cut success from 256/256 to 18/256. Restoring one reading in a longer fault recovered 256/256. Across eight programs an informed wait beat retention by 19.04 points, with wide conservative bounds. [Interventions and failures](../reports/modular_adaptation.md) · [Figure](../figures/x24_late_timing.png) · [Costs](../reports/economic_analysis.md)

**Matching the size of the error did not preserve tongs success.** On a development screen the eight frozen programs completed 64/64 jobs with a common offset, 20/64 with opposite signs across fingers, and 15/64 with different signs inside each finger. D4 with sixteen estimates recovered 6/8 and 7/8. Only four exchange pairs. [Pilot and independent protocol](../reports/modular_adaptation.md)

**Continuing three stopped numerical searches made all three worse on fresh devices.** Retained work fell by 4.05 and 69.54 points on Spin and 30.47 on tongs relative to the first minute. These three searches had already failed command checks. [Paired estimates](../reports/hl_scaling.md) · [When the setup cost pays back](../reports/economic_analysis.md) · [Workload figure](../figures/x24_wait_risk.png)

**A familiar device can look easier even when carrying memory costs work.** Across 256 fresh Spin triples, ten standalone short-job programs gained 10.13 points on return versus a different history. Clearing memory at both jobs earned 6.17 more points across switch and return together. Three of four groups passed the primary rule. Only one passed both sensitivity checks. [Return study](../reports/continual_adaptation.md) · [Figure](../figures/x24_switch_replication.png)

**One well-timed reading was enough in two tongs outages.** On 64 new device pairs a stale same-device measurement raised completions from 12 to 255 and 70 to 256 per 256 attempts. Giving fresh information one action too early changed no action. [Sensor experiment](../reports/modular_adaptation.md) · [Figure](../figures/x24_reading_age.png)

**Most tongs completions survived a large reduction in simulated overlap.** On 128 fresh starts shared by eight frozen controllers, faster contact response reduced mean peak finger–tool overlap from 7.55 to 2.85 mm. Completion fell from 1,022 to 1,008 of 1,024. Slower response cost 9.08 points [7.13, 11.04]. Two files accounted for 85 of its 95 failures. [Contact study](../reports/modular_adaptation.md) · [Figure](../figures/x24_compliance.png)



**For advisor review.** Should evidence for learning require an advantage over the first encounter with *each* distinct start? Should we assess a typical search or the outcome of a development tournament? Our proposed tests separate these objectives.

### Evidence by research question

| Question | Strongest completed evidence | Interpretation |
|---|---|---|
| [Does the motor matter?](../reports/modular_adaptation.md) | On 128 new tongs devices, standalone nominal success was .263 versus .938 with an inherited motor. | The motor strongly constrained the short-budget comparison. |
| [Does persistence help?](../reports/modular_adaptation.md) | Shifted tongs modules achieved .907 with a record, .909 after reset and .198 with a peer's record. | Severe swap harm coexisted with no clear gain over reset. Both source transfer gates closed. |
| [Does updating beat one calibration?](../reports/continual_adaptation.md) | On 128 devices running 50 long jobs, retained programs gained 5.97 and 4.27 points over a frozen first record. | Gains against reset and robust fixed controls were uncertain. |
| [Does startup dominate?](../reports/startup_memory.md) | Five historical programs, 256 fresh Spin devices and four readouts after one 500-action support. The first 100 actions contributed 84.3% of the full gain. | This was a prefix of a 1,000-action job. The estimated share ranged from 71.6% to 102.9%. |
| [Does the benefit survive repeated deadlines?](../reports/startup_memory.md) | A separate 128-device study charged every action in 50 consecutive 100-action jobs. Five searches per role. Retention beat reset by 5.03 and 2.86 points. | Programs were developed for longer jobs. Missed jobs rose on average, and clearing every five remained competitive. |
| [What limits tongs performance?](../reports/modular_adaptation.md) | Changing only wrist motion raised success from 101 to 119 of 128 positive-shift starts. | The trajectory came from another simulation of the same start. [Crossed controls](../figures/x24_wrist.png) |
| [What did longer discovery buy?](../reports/hl_scaling.md) | Standalone Spin rose from .116 to .980 over an hour. With A4 it rose from .929 to .971. | Late gains were small and short independent attempts outscored the five-minute snapshots. |
| [Do remounted tongs need fresh calibration?](../reports/continual_adaptation.md) | On 128 histories with the same current setting, modules completed 365/1,280 with an old record and 1,279 after reset. | Every module kept the obsolete value for five jobs. Standalone controllers could identify the current setting during execution. |
| [What changed with longer tongs searches?](../reports/hl_scaling.md) | Standalone rose from zero at one minute to .977 at fifteen and .997 at sixty. With the motor the curve went from .819 to .992 to .998. | Both were near ceiling after reset. A peer record harmed the modules. |

<details>
<summary>Earlier milestones through the tongs discovery comparison</summary>

**With an hour for discovery, both tongs groups reached near-perfect success.** Standalone rose from zero at one minute to 97.7% at fifteen and 99.7% at sixty. Resetting the final program achieved 99.8%. The modules remained highly vulnerable to a peer record. [Full comparison](../reports/hl_scaling.md) · [Figure](../figures/x24_scale_d_curves.png)

**An obsolete calibration survived five opportunities to replace it.** On 128 new tongs histories, modules fell from 100% to 28.5% when only the prior setting changed. Clearing the record every job achieved 99.9%. Standalone discoveries stayed near 99.6%. This stress test used controllers developed on stationary devices. [Independent evidence](../reports/continual_adaptation.md) · [Figure](../figures/x24_switch.png)

**A short wait recovered most of the outage loss in a pilot.** On eight development devices, saved calibration won 128/128 interrupted jobs. Reset won 89 and each waiting strategy won 122. A cold program chosen on those data won all 24 of its own jobs. [Fresh test commitment](../reports/modular_adaptation.md) · [Cost scenarios](../reports/economic_analysis.md)

**A numerical search lost a working Spin controller.** On 39 development settings the same program structure fell from .932 to .001 after the last half hour of local optimization. Changing just the estimator reproduced nearly all the loss. [Trajectory and paired interventions](../reports/hl_scaling.md) · [Figure](../figures/x24_drift.png)

**A good calibration rescued two tongs programs during a sensor outage.** Across eight controllers, early interruption made a saved record worth 22.75 percentage points over reset. Two programs supplied 464 of 466 net rescues. When the support had the same fault, the advantage vanished. [Study](../reports/modular_adaptation.md) · [Figure](../figures/x24_outage.png)

**Longer discovery mainly improved Spin control.** On five independent paths and 640 unseen devices, standalone programs rose from .116 at one minute to .962 at fifteen and .980 at sixty. Reset scored .975 at sixty. Substituting a peer record cost .799 relative to the correct record. [Discovery curves](../figures/x24_scale_a_curves.png) · [Evidence and limits](../reports/hl_scaling.md)

**The longer sessions produced late revisions.** The median final file first appeared at 54.4 minutes on Spin and 43.9 minutes on tongs. The last quarter included new controller files in 10 of 10 Spin and 5 of 10 tongs attempts. [Twenty timelines](../figures/x24_occupancy.png) · [Audit and caveats](../reports/hl_scaling.md)

**At the previous milestone.** We have opened both discovery panels after verification. The comparison of saved calibration against waiting on 256 devices remains masked. Two final Spin sessions are active for a separate startup replication. The allocation review is due at 16:58 UTC. The manuscript target is January 8. [Scientific review](../reports/scientific_review.md) · [Roadmap](../ROADMAP.md)

**An obsolete calibration caused 105 additional failures in 120 tongs starts.** After an unannounced change, all five modules retained the initial record. All five standalone programs revised it. Both groups achieved 120/120 after reset. The 12 development histories deliberately violated the stationary discovery contract. [Results and physical failures](../reports/continual_adaptation.md) · [Figure](../figures/x24_remount.png)

**All 20 one-hour adaptive searches have finished.** They supplied 100 correlated versions at five deadlines. The newest numerical control has no adjustable parameters and carries the original early file forward. Both task panels have now been verified and opened. [Search accounting and memory diagnostic](../reports/hl_scaling.md)

**Decision pending.** How often is prior calibration helpful when current feedback is unreliable, and what happens if the system loads an unrelated record? The [scenario analysis](../reports/economic_analysis.md) separates those risks. Real incident frequencies are unknown.

</details>

**Limitations and corrections.** The initial fixed Spin archive exceeded its interaction ceiling. The eligible earlier archive was used in the later locked comparisons. Some candidate annotations were cumulative. We retain raw sums and report the [meter audit](../reports/hl_scaling.md). A successful replay, feedback dependence or a comparison to exchanged memory alone cannot establish persistent learning.

[Scientific review](../reports/scientific_review.md) · [Literature](../reports/literature_review.md) · [Closed transfer decisions](../reports/transfer_followup.md) · [Resource assumptions](../reports/economic_analysis.md) · [Findings](../FINDINGS.md) · [Chronology](../RESEARCH_LOG.md) · [Next experiments](../ROADMAP.md)

<details>
<summary>Earlier calibration and reliability studies</summary>

**A second experience left the first record unchanged in all ten long Spin discoveries.** That held across 24 stationary development devices. With tongs, replaying readings from a controller that had issued different commands created an apparent memory effect. [History intervention](../reports/hl_scaling.md) · [Figure](../figures/x24_history_input.png)

**What makes prior calibration worthwhile?** With 50 jobs, a charged support lost to a sensor-based wait at a 25% outage rate and won at 50%. These are hypothetical rates on one program. [Scenario figure](../figures/x24_fault.png) · [Calculations and limitations](../reports/economic_analysis.md)

**A simple delay matched the retained program’s success count on one tongs controller.** With startup readings held and fresh jitter added, a cold start achieved 1/16 at negative offsets. A prior record, a 25-tick delay and a tolerance-based wait each gave 16/16. The first used an additional 350-command support. These are development results. [Figure](../figures/x24_jitter.png) · [Outages and physical motion](../reports/modular_adaptation.md) · [When does a support pay?](../reports/economic_analysis.md)

**What changed.** Exact repeat detection failed under jitter. At positive offsets a wrong-device record harmed six jobs that cold control completed. A separate [numerical failure](../figures/x24_limits.png) arose from an invalid action limit. [Earlier progress](../reports/campaign_24h.md) · [Related work](../reports/literature_review.md)

</details>

<details>
<summary>Earlier milestone notes through December 31 at 12:42 UTC</summary>

**When does further experience help?** After a first calibration, a researcher-designed program gained 2.85 work points on nearly repeated starts and about zero on independent starts. The executable reproduced 12,800 follow-on jobs. A new test will separate physical-device matching from familiarity with a setup. [Results](../reports/continual_adaptation.md) · [Learning curves](../figures/x24_recurrence.png) · [Scientific review](../reports/scientific_review.md)

**First touch was earlier, but useful rotation came later.** A crossed study of 64 new devices isolated how posture and rotor orientation change the value of preparation. A new test now holds calibration fixed and varies recurrence of the starting conditions. [Figure](../figures/x24_grid.png) · [Mechanism](../reports/startup_memory.md) · [New development study](../reports/continual_adaptation.md)

**One fixed discovery reversed the comparison.** After equal five-way development ranking, fixed feedback won all twelve tests on 128 unseen pairs. Wide-mixture work was 50.14% fixed, 43.46% modular and 41.91% standalone. Four other fixed programs fell below 29%. The result depends on one discovery. [Full results](../reports/economic_analysis.md) · [Figure](../figures/x24_ranked.png) · [Independent tests](../tables/x24_rank_test.csv) · [Research decisions](../ROADMAP.md)

**Preparation does more than measure the robot.** Immediate release lost 4.58 points even with exact angular correction. In a 64-device screen, an earlier record beat a peer by 37.27 points but gained only .51 over recalibration. The fixed-timing proposal failed. [Evidence](../reports/startup_memory.md) · [Figure](../figures/x24_launch.png) · [Open questions](../reports/scientific_review.md)

**Can development ranking identify a strong fixed controller?** Five candidates per group ran on a fresh development bank. The best fixed candidate scored .5023. Winners and tests are locked before new evaluation. Twelve extended discovery trajectories are now archived. [Ranking procedure](../reports/economic_analysis.md) · [All candidates](../tables/x24_ranking.csv) · [Discovery timing](../reports/hl_scaling.md)

**Paying for misses can change which program to deploy.** The apparent advantage over reset vanished at an estimated .72 productive jobs per extra miss in the widest mixture. Repeatedly reconsidering the decision failed both development criteria. We are testing whether ranking each group's candidates on fresh development data identifies a stronger fixed alternative. [Failure costs](../reports/economic_analysis.md) · [Negative result](../reports/continual_adaptation.md) · [Next comparison](../ROADMAP.md)

**Independent result on 128 new pairs.** With 40% mean replacement risk, using early calibration agreement gained 1.42 points over resetting in a highly varied population and lost 2.03 when everyone faced the same risk. A decision borrowed at the same risk met equivalence. Exchanging numerical records cost 8.55 points. The engineered monitor missed more jobs, and its advantage over reset remains uncertain across independent discoveries. [Ten tests](../tables/x24_regime_tests.csv) · [Figure](../figures/x24_regime.png) · [Explanation and controls](../reports/continual_adaptation.md)

**Can the robot infer when to start over?** In development, early agreement between calibrations predicted when retaining them would help. The 100-action monitor gained 1.38 points over resetting, with .37 more missed jobs per 21. The 500-action rule failed. We locked a fresh test of what information matters. [Evidence and next test](../reports/continual_adaptation.md) · [Figure](../figures/x24_agreement.png) · [Search failures](../reports/hl_scaling.md)

**Reset timing.** A rule using motion signals tied tuned periodic clearing at 100 actions and lost .51 points at 500. Knowing the actual change time helped by 4.21 points on short jobs. No deployed program received that information. [Full comparison](../reports/continual_adaptation.md) · [Figure](../figures/x24_clear.png)

**How much does the past add?** On stable short jobs, full history changed 80% and 98% of action sequences compared with one recent calibration, yet added less than .4 points of work. This required replay. The next comparison tests decisions one robot could make. [Results and uncertainty](../reports/continual_adaptation.md) · [Figure](../figures/x24_suffix.png) · [Closest prior work](../reports/literature_review.md)

**Latest finding on Spin.** Between 0% and 50% replacement probability, the observed short-job advantage of memory over reset changed from +8.35 to −8.55 points for standalone programs and +5.62 to −8.16 for modules. At 50% both still beat freezing after one job. [Risk and recovery](../reports/continual_adaptation.md) · [Costs](../reports/economic_analysis.md)

![Risk of replacing the device between jobs](../figures/x24_hazard.png)

**Latest development result.** An extra pinch interrupted 77 previously successful grasps. Delaying ascent reduced the damage, but no variant met the low-friction threshold. [Why the search stopped](../reports/modular_adaptation.md) · [Paired effects](../tables/x24_cycle_pairs.csv) · [Figure](../figures/x24_cycle.png)

**New cost comparison.** Ending failed grasps sooner raised fixed-control throughput from 2.23 to 3.29 completions per 1,000 actions. With equal deadlines, the prior-grasp selector gave 3.27. [Independent checks and uncertainty](../reports/economic_analysis.md) · [Figure](../figures/x24_cutoff.png) · [Changing-device pilot](../reports/continual_adaptation.md)

**Current evidence.** On 256 new tongs friction settings, a previous grasp improved success from 81.90% to 84.77%. The adjusted interval crossed zero. The benefit was concentrated in the lowest quarter. Matching beat exchange by 8.81 points, most of it attributable to harmful exchanges. [Full comparison](../reports/modular_adaptation.md) · [All contrasts](../tables/x24_continuous_effects.csv) · [Costs](../reports/economic_analysis.md)

![Friction results](../figures/x24_continuous.png)

</details>


## [Adaptive heuristic learning](../reports/adaptive_hl.md)

**Spin shows a small one-time benefit.** Relative to reset, reward rose by 0.019 after one episode and stayed there. The robust fixed comparison is inconclusive. Swapping states is highly damaging, which explains most of the much larger matched-versus-swapped difference. The effect-size gate for Turn was missed. An exploratory [timing analysis](../figures/ahl_timing.png) locates most of the benefit in the first 100 actions.

**Tongs remains unresolved.** Success rose from 15.9% with reset to 19.4% with correct memory. The paired interval includes no benefit. Classical calibration with a stronger historical controller achieved 75.0%. The newly generated controllers also struggled without offsets. Neither task qualified for a transfer test. [Main adaptation curves](../figures/ahl_full.png).

**New primary study.** All 17 earlier controllers remain frozen. We screened 28 physical settings on development starts. On 16 new development devices, mean Spin reward fell from 0.937 to 0.132 with encoder shifts and returned to 0.937 with informed correction. Tongs success fell from 87.5% to 15.6% with shifted joint targets and recovered to 84.4%. These are feasibility checks. [Full screen](../tables/ahl_shifts.csv).

**Main Spin** (5 × 64). Correct memory scored 0.900 after ten episodes. Gains over reset, swapped and robust were 0.019 [0.001, 0.038], 0.766 [0.672, 0.856], 0.015 [-0.004, 0.036], respectively.

**Main Tongs** (5 × 64). Correct memory scored 0.194 after ten episodes. Gains over reset, swapped and robust were 0.034 [-0.031, 0.097], 0.113 [0.022, 0.234], 0.025 [0.000, 0.066], respectively.

**Discovery complete.** Five independent Codex sessions per task produced ten adaptive and ten robust programs. Both device banks were drawn after the respective program locks. [Discovery costs](../tables/ahl_discovery.csv).


## [From-scratch heuristic learning](../reports/from_scratch_hl.md)

First study, 15 programs tested. Follow-up, 2 additional programs tested. [Development curves](../tables/hl_learning.csv). The original calibration track remains separate.

Three fresh contexts per task produced 15 executable policies. On shared unseen starts, Spin averaged **0.876** reward and Turn Easy **0.918**. The native DexJoCo checks passed **26/48** times for tongs and **47/48** for mouse. These are nominal control results. They leave cross-device adaptation open.

**The pen metric warrants review.** One program passed the published numerical rule on 100 of 1,024 releases. None of those trajectories completed a full horizontal turn of the pen axis at the sampled rate. An additional 5 ms replay found the same discrepancy and substantial variation in which releases passed. [See the aggregate diagnostic](../figures/pen_winding.png) and [test intervals](../tables/hl_test.csv).

**Additional replication.** Spin A4 achieved 0.932 mean score and passed 64/64. Its paired gain over exchanging actions was 0.931 [0.922, 0.939]. Tongs D4 achieved 0.906 mean score and passed 58/64. Its paired gain over exchanging actions was 0.469 [0.297, 0.625]. [Comparison figure](../figures/hl_playback.png). On the published CPU check the three frozen pen programs passed 0, 12 and 0 of 128 releases. None of the 12 passing trajectories spanned a complete horizontal turn at 5 ms resolution. The extra runs stay separate from the first blind tests.


## What survives program distillation?

**30 December 2026 · Independent follow-ups · Draft due 8 January 2027**

The primary endpoint is reward with the correct device’s state minus reward with another device’s state. All student updates run locally without model calls. Two follow-ups used separate samples of 60 new devices each. The original test remains closed.

![Matched versus swapped memory across programs and donor distances](../figures/matching.png)

| Advisor question | Current evidence | Decision |
|---|---|---|
| Does fidelity help? | [Source selection](../reports/study-0003.md) reproduced all 12 archived winners. On [new devices](../reports/study-0006.md) fidelity-only versus reward-only in fresh pools changed spin by −0.0040 and turn by +0.0125. The change in the turn matching effect was +0.0073 [−0.0063, +0.0203]. | Higher average target reward is plausible. Improved device specificity is unresolved. |
| Did the model need a teacher? | The [no-label Codex writer](../reports/study-0007.md) recovered the clean dynamics. Its turn matching effect was +0.0461 [+0.0095, +0.0783]. Aligned, shuffled and corrupted conditions were similar. [Sensor noise](../reports/study-0009.md) changed estimator rankings. | Keep numerical judgments separate from model-authored estimators. One writer per arm cannot isolate label effects. |
| Is DexJoCo a better test? | [Official replay and offset screen](../reports/study-0004.md) passed eight replay checks. [Delay on restored scenes](../reports/study-0005.md) and [delay on fresh starts](../reports/study-0008.md) gave different answers. Correct lag hurt mouse clicks on the first new scenes. | [Independent replication](../reports/study-0010.md) on 64 fresh devices found −7.81 percentage points on mouse and −1.56 on glasses versus swaps. Both intervals include zero. Pause scaling. |

**Read next** · [Literature and novelty assessment](../FINDINGS.md) · [Revised roadmap](../ROADMAP.md) · [Costs](../COSTS.md) · [All results](../RESULTS.md) · [DexJoCo table](../tables/dexjoco.csv)

### Original study, retained for comparison

**30 December 2026 · Initial simulation study complete · Exploratory evidence**

The main scientific question is whether a frozen program carries **device-specific experience** across goals. The source controller spins a mechanism. The target controller aligns it to a position. Both skills exist before calibration. Only a two-number calibration state crosses the task boundary.

## What the evidence supports

| Decision | Result on independent devices | Interpretation |
|---|---|---|
| Source adaptation | +0.1044 over reset, +0.0093 over swapped memory | Large cold-start gain. Small device-specific gain. |
| Target transfer | +0.0012 over cold start, −0.0018 over swapped memory | No clear benefit from knowing which device produced the history. |
| Teacher contribution | All three matched-label fits trailed their shuffled controls on the target by less than 0.002 | No evidence that correct labels improved transfer. |
| Equal interaction | −0.0240 relative to direct target calibration | The student missed the 0.02 noninferiority margin. |
| Deployment cost | No break-even for the student against direct calibration at the modeled scales | No demonstrated cost advantage at comparable quality. |

**Why exploratory?** The target task recovered only 0.0253 reward with privileged compensation in development. The feasibility requirement was 0.05. The source hypothesis later missed its necessary practical margins as well. We retained difficult devices, all three synthesis batches and the failed screens.

## Review in five minutes

1. [Examine the paired contrasts](../RESULTS.md) and [the held-out study](../reports/finger.md). There were 48 independent pairs in the main distribution and 16 in extrapolation. The 110,592 test episodes are repeated measurements.
2. [Check the teacher ablation](../reports/labels.md). A highly accurate analytic teacher lost most of its estimation precision during compression.
3. [Inspect the cost assumptions](../reports/economics.md). The observed incremental API and rented compute charge was $0. The economic curves use hypothetical CPU prices.
4. [Compare the controls](../EXPERIMENTS.md). Puck timing mattered, pen-specific search lost to a fixed setting, and a small language model repeated the formatting example.

## Decisions for scientific review

- Should the next primary endpoint be the gain over swapped memory, with cold start as a secondary diagnostic?
- Should candidate selection require fidelity as well as source reward? What minimum useful improvement should a target controller allow before another held-out test?
- Does direct calibration need a matched estimator family in addition to the strongest available target baseline?

[Proposed experiments](../ROADMAP.md) · [Methods and limits](../FINDINGS.md) · [Milestones](../RESEARCH_LOG.md) · [Compute ledger](../COSTS.md)

## Subsequent evidence

- 2026-12-30 · [DexJoCo · Independent replication on mouse and glasses](../reports/study-0010.md) · The glasses advantage did not replicate. Matching changed success by −1.56 percentage points on glasses and −7.81 points on mouse. Both intervals include zero.
- 2026-12-30 · [How much depends on exact sensor readings?](../reports/study-0009.md) · The no-label winner’s gain MAE rose to 0.0239 at the highest noise level. The corrupted-label winner had the lowest error there.
- 2026-12-30 · [DexJoCo · Finger delay on unseen starts across six tasks](../reports/study-0008.md) · Correct lag lost 18.75 percentage points against swapped lag on mouse. Folding glasses gained 31.25 points in a secondary screen.
- 2026-12-30 · [Can a source-only model discover calibration without labels?](../reports/study-0007.md) · The no-label program transferred with match effect +0.0461 [+0.0095, +0.0783]. Correct labels added no clear benefit.
- 2026-12-30 · [What survives selection on independent devices?](../reports/study-0006.md) · In fresh pools, fidelity-only minus reward-only increased turn reward by +0.0125 [+0.0068, +0.0186] and changed the matching effect by +0.0073 [-0.0063, +0.0203].
- 2026-12-30 · [DexJoCo · Can lag be calibrated across tasks?](../reports/study-0005.md) · Matched versus swapped preview recovered 0.375 on tongs and 0.125 on mouse. The mouse interval included zero.
- 2026-12-30 · [DexJoCo 1 v1.1 · From tongs to mouse clicks](../reports/study-0004.md) · On 16 new mouse starts, matched memory scored 12/16 and swapped memory 13/16. Known calibration did not improve on reset.
- 2026-12-30 · [What does reward-only selection discard?](../reports/study-0003.md) · Fidelity-only selection reduced teacher error in both pools. Source reward also fell in both.
- 2026-12-30 · [How often does reuse hurt a device?](../reports/study-0002.md) · The student lost over 0.05 target reward against direct calibration on 27.1% [17.7%, 36.5%] of devices.
- 2026-12-30 · [What survives a memory swap?](../reports/study-0001.md) · On the primary turn task, the difference in matching effects between classical identification and the student was +0.0286 [+0.0148, +0.0437].
