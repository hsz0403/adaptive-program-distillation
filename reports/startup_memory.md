# Startup and opportunity cost

The [earlier analysis](adaptive_hl.md) suggested substantial concentration of the small Spin benefit near startup. Its evaluation cohort is closed. The independent replication is reported below.

The prospective study locked horizons of 25, 50, 100, 200, 500 and 1,000 actions. It measured the first rewarded action, first complete run of 20 consecutive rewarded actions, misses by each deadline, and useful work including the initial support. Retained and reset executions must use the same executable and matched fresh starts. Swaps, independently optimized fixed control and classical calibration will test the alternatives of mismatch damage, ordinary feedback convergence and cheap identification.

The key question is whether the gain pays back the calibration time under repeated short work windows. The early share is unstable when the full-episode gain is near zero. We prioritize absolute early and late reward differences and report the denominator alongside any ratio.

## Variance pilot

On 16 new development devices and two fresh readout starts each, the five historical adaptive programs gained 13.0 rewarded actions by step 100 after the first support. The paired device-block standard deviation was 3.95 actions at 100 steps and 45.19 actions at 1,000. At 1,000 steps the pilot gain of 15.64 actions had a fixed-program interval spanning −12.46 to 46.48. The late reward variation makes a proportion unstable. This pilot sizes a separate prospective replication. These devices are excluded from it.

## Prospective decision rule · X09A

Recorded before the independent draw. Use 256 new devices, 128 random device pairs and four fresh readouts per device after one 500-action support. Independent hidden encoder errors on both joints are uniform within ±0.35 radians. Include every historical program. The main estimand conditions on all five fixed discoveries. Resampling discoveries is an additional sensitivity analysis. At the paired pilot standard deviation, this gives an estimated standard error of 0.35 early rewarded actions and four full-episode actions.

Let D(h) be the mean retained minus reset difference in rewarded actions by step h. The co-primary outcomes are D(100) and the early advantage relative to a late window of equal length, D(100) − [D(1000) − D(100)] / 9. Require both point differences to exceed five actions and their Bonferroni 97.5% two-sided intervals to lie above zero. Bootstrap 20,000 whole pairs. Keep all starts and methods paired. No interim decision or optional stopping. Count invalid controllers as failures. All remaining estimates are descriptive. Report a share of full-episode improvement only when the 95% interval for the denominator lies above zero.

Secondary arms include swapped states, a development population mean, a zero vector that preserves the presence of state, five fixed controls, classical calibration, the frozen historical motor and an informed correction. The retained-state program is identical to its reset control. The task is simulated at 50 actions per second. Report work per unit time over 1, 2, 5, 10, 20, 50 and 100 restarts, both crediting useful support work and assigning it zero productive value. Estimates for repeated deployment assume independent fresh starts. These are modeled work rates. Failure to replicate remains an eligible outcome. This design has no authority to reopen earlier transfer tests.

## X09A results · Startup effect replicated for the frozen programs

The public protocol was recorded in revision c4a1c59 before the new draw. The five frozen adaptive policies faced the same 256 independent devices and four readouts per device. The 5,120 matched comparisons represent five prior discoveries. Both prespecified criteria passed. The two intervals in this table are Bonferroni-adjusted 97.5% two-sided intervals. The sensitivity column also resamples the five discoveries.

| Co-primary effect in rewarded actions per 100 actions | Estimate | Fixed programs | Across discoveries |
|---|---:|---:|---:|
| Retained minus reset in actions 1–100 | 16.76 | [15.86, 17.66] | [8.52, 25.99] |
| Early advantage minus late advantage per 100 | 16.41 | [15.54, 17.29] | [8.64, 25.46] |

![Paired reward gain versus deadline and work rates including support](../figures/x24_startup.png)

| Readout deadline | Extra rewarded actions | Pointwise 95% interval | Device means worse |
|---:|---:|---:|---:|
| 25 | 1.81 | [1.67, 1.95] | 0.0% |
| 50 | 8.79 | [8.44, 9.15] | 0.0% |
| 100 | 16.76 | [15.98, 17.55] | 0.4% |
| 200 | 17.30 | [15.78, 18.80] | 5.5% |
| 500 | 19.72 | [16.81, 22.61] | 19.5% |
| 1,000 | 19.88 | [15.98, 23.82] | 24.6% |

The full-horizon score rose from .8790 to .8989. The first 100 actions contributed 84.3% of the net gain, with a paired 95% interval of 71.6% to 102.9%. A share greater than 100% is possible when later actions lose reward. Actions 101–1,000 added just 3.12 rewarded steps [−.46, 6.75]. All five programs improved in the early window. Their full-horizon gains were 31.73, 36.60, 15.70, 26.34 and −10.99. Averaging over starts and programs, 63 of the 256 devices were worse by the final deadline.

### What memory changed

At 100 actions, retained memory and reset had nearly identical probabilities of registering at least one event, 87.3% in each case. The counts of misses were 649 and 652. The retained program completed a run of 20 consecutive events by then on 60.4% of readouts, versus 40.5% with reset. The mean first-event time across full readouts fell from 72.43 to 51.55 actions. The effect appears in how early useful motion starts and how quickly it stabilizes. This experiment does not test an update after a second support.

| Condition | Rewarded actions through 100 | Score through 1,000 |
|---|---:|---:|
| Retained | 43.41 | .899 |
| Reset | 26.65 | .879 |
| Swapped | 7.37 | .118 |
| Development population mean | 8.30 | .128 |
| Zero vector of the same size | 7.68 | .122 |
| Five robust fixed controls | 29.35 | .884 |
| Historical motor | 9.25 | .116 |
| Classical calibration on that motor | 36.69 | .868 |
| Informed correction on that motor | 39.09 | .928 |

The zero and population interventions entered the calibrated branch without supplying the right state. Their poor performance argues against a purely procedural benefit from skipping startup. Relative to exchange, most of the full-horizon difference still reflects the cost of using the wrong state. The retained advantage over robust control was 14.06 actions by 100, with crossed sensitivity [7.37, 20.42]. The full-horizon advantage was 15.35 with crossed sensitivity [−3.69, 30.18]. Results against classical calibration also depend on the motor and how it probes the system. The [endpoint diagnostic](continual_adaptation.md) identified a stronger alternative for a separate test.

### Does calibration pay for itself?

At a 100-action deadline the saved-state program produces 43.41 rewarded steps per restart. If its full 500-action setup displaces production, its useful fraction at ten restarts is .289, just below the .294 fixed alternative. At 50 restarts it reaches .395. The point-estimate crossover is 11 restarts against this fixed group and eight against reset. These calculations use mean work rates. They are conditional on independent restarts on one persistent device and one long calibration opportunity. A deployment limited to 100 actions even during setup cannot assume that opportunity.

The support itself earned an average 389.38 rewarded actions. Counting every one of them as useful raises the ten-restart rate to .549. This optimistic scenario credits a long, uninterrupted episode in a short-deadline comparison. Report the setup-only cost as the conservative case. The classical active probe earned just 3.36 actions during calibration. Neither comparison includes a measured monetary model price.

### Verification and limitations

The study executed 47,627 episodes and 46,859,000 commands. Exact reuse saved 24,576 duplicate readouts. There were zero invalid episodes. Native benchmark parity was checked on five separate trajectories per task before the study. A second analysis rebuilt all 5,120 retained-minus-reset differences and directly resampled whole pairs with a different random stream. Point estimates agreed to numerical precision. Primary interval endpoints differed by at most .012 actions. Including both analyses, the study used 1,276.4 CPU seconds and 1,430 reserved core seconds. No GPU or additional paid API was used.

This establishes a reproducible startup effect conditional on the five programs and this offset distribution. It leaves open whether independent new discoveries reproduce the effect, whether better feedback removes it, and whether useful work remains after genuine drift. Those questions require separate cohorts. There is no new transfer authorization.

[Primary decisions](../tables/x24_startup_primary.csv) · [All windows](../tables/x24_startup.csv) · [Paired differences by program](../tables/x24_startup_effects.csv) · [Work-rate scenarios](../tables/x24_startup_work.csv)

## X12A · Why did one program lose reward?

The fifth program's negative full-horizon result motivated a separate development intervention. On 128 new devices with two paired starts, we compared the original reset and retained executions with perfect evaluator-side sensor correction in the branch that uses stored state. We then reintroduced part of the preparation movement and restarted the motor's timer, charging all commands to the same 1,000 actions. These are supervisor-designed interventions on a fixed controller.

| Condition for program 5 | Rewarded actions | Gain over reset [95%] | Late stalls |
|---|---:|---:|---:|
| Reset | 915.72 | Reference | 0/256 |
| Retained | 896.29 | −19.43 [−28.29, −10.93] | 11/256 |
| Exact sensor correction, warm branch | 894.13 | −21.59 [−30.49, −12.93] | 7/256 |
| Restored 20 preparation actions | 909.50 | −6.23 [−13.12, .21] | 5/256 |
| Restored 30 preparation actions | 916.01 | .29 [−4.13, 4.76] | 0/256 |
| Restored 45 preparation actions | 901.74 | −13.98 [−17.62, −10.43] | 0/256 |

A late stall requires 100 consecutive misses after the first 100 actions. In one stalled trajectory the retained run earned 765 steps, reset earned 921, perfect sensor correction earned 695 and 30 actions of renewed preparation yielded 903. The 45-action intervention avoided the stalls but spent too long preparing. Sensor accuracy alone failed to explain the loss. The movement and the motor's internal clock remain confounded. The grid was exploratory. Intervals use 10,000 paired resamples of devices, with both starts kept together.

On the separate historical A4 motor, upgrading the classical probe improved the average by 19.24 rewarded actions [1.01, 42.93]. Its score was .927, close to .927 for informed correction. A comparison with only the first classical baseline would overstate the need for a learned estimator. [Every program and movement length](../tables/x24_startup_diagnosis.csv)

The intervention ran 8,320 episodes, 7,872,000 commands and 169.0 parent-worker CPU seconds in 34.2 seconds elapsed. No GPU or paid API was used.

### Causal test, recorded before the draw

X14A is a new test conditional on program 5. Cross 30 preparation actions versus 30 zero-input actions with a freshly reset versus advanced motor clock. Both arms use the same stored state. Each costs 30 of 1,000 actions. Test 256 new devices with four paired starts each and one support. Report the preparation effect averaged equally over timers and the timer effect averaged over movements. Bootstrap 20,000 whole devices and require each absolute estimate to exceed ten actions with a two-sided 97.5% interval excluding zero. The directional preparation claim requires a positive gain. Report the interaction and simple effects separately. No optional stopping or controller retuning. This tests the mechanism within one program, with no inference about its prevalence across discoveries.

### Preparation helped one program even when its stored estimate was available

The first contrast passed its prespecified test. Restoring the original motion beat spending the same 30 actions at zero input by **46.96 rewarded actions** [42.53, 51.33], averaging over the two motor clocks. Resetting the clock alone added 4.47 [1.18, 7.68]. The latter effect fell short of the ten-action threshold. These are familywise 95% comparisons using Bonferroni correction. The interaction was −8.96 [−14.70, −3.21] with a descriptive 95% interval. The movement helped under both clock settings.

| Startup with retained state | Restarted motor clock | Clock advanced 30 steps |
|---|---:|---:|
| No delay | 904.25 | 895.30 |
| 30 steps of zero input | 874.25 | 865.30 |
| 30 preparation steps | 916.73 | 916.74 |

Each cell averages 1,024 starts on 256 new devices. The cold program scored **917.23**. The ordinary warm program lost 12.99 steps [−17.40, −8.62] versus cold, with a loss on 61.3% of devices. Restoring movement with the clock restarted left a difference of −0.51 [−2.49, 1.44] versus cold. The late stall rate dropped from 4.88% warm to 0.20% with movement restored. The two cold comparisons use descriptive 95% intervals.

The cost of waiting matters. Relative to immediate warm execution, the restored movement added only 12.48 [7.23, 17.83] in a supplementary paired check. The 47-step headline is specific to an equally delayed comparator. An independent resampling implementation reproduced both primary estimates and checked 32 paired trajectory groups. The study used 7,424 episodes, 7,296,000 commands, 203.4 CPU seconds and 264 reserved core seconds. No GPU or paid API. Original discovery price remains unknown.

A calibration action can also prepare a favorable physical start. Skipping it may hurt even with an accurate estimate. One selected program cannot establish how common this mechanism is. A further control should test whether unrelated, equally energetic movement also helps. For scientific review, should startup comparisons primarily measure equal preparation time or the best immediate alternative? Both are reported here. [All arms](../tables/x24_preparation.csv) · [Paired effects](../tables/x24_preparation_effects.csv)

## Does any equally large preparation movement work?

We reused the frozen program that lost reward with retained memory. On 128 new development devices with two starts each, we changed only the initial 30 commands and charged them to the 1,000-action deadline. A reversal, two common-direction movements and alternating movements had the same sum of squared commands as the original preparation. This matches command magnitude only. Contact forces and mechanical energy can differ. Comparison arms included cold, ordinary warm and neutral waiting. We resampled whole devices and report pointwise 95% intervals.

The original preparation earned 916.70 actions and beat reversal by 88.68 [75.25, 102.50]. Reversal stalled on 20.3% of starts compared with zero observed for the original. Common-direction and alternating controls also lost 49–67 actions. Preparation beat warm by 23.02 [13.37, 32.95] and waiting by 53.02 [43.37, 62.95]. Its advantage over cold was 3.57 [−.86, 7.90]. The evidence supports a directional movement effect. We still cannot credit the stored estimate for improvement over starting cold. An open question is whether matching the physical endpoint while changing the route would preserve the benefit.

[All eight prefixes, physical diagnostics and uncertainty](../tables/x24_preparation_magnitude.csv). The 2,176 simulated episodes used 2,112,000 commands, 51.5 CPU seconds and 80 allocated core-seconds. No GPU use or paid calls. This follow-up is exploratory.

## Why did almost every short start fail away from nominal strength?

A [two-motor choice experiment](continual_adaptation.md) had a large advantage only when the gain distribution put mass exactly at unity. We considered two explanations. A change might physically prevent the required movement, or it might delay identification long enough to miss the deadline. We tested the same hour-budget standalone motor on 32 new devices with two paired readouts, 15 gain levels and an unchanged angle offset for each device. We obtained its own memory after either 50 or 500 support actions. We also reused a record obtained at nominal strength for the same offset, exchanged records, initialized a constant record and removed the angle offset externally for an informed control. No estimator received simulator state. Tiny deviations probe numerical sensitivity. They are not estimates of actual mechanical variation.

![Dependence of calibration and startup on gain precision](../figures/x24_gain_resolution.png)

At nominal gain all 32 devices produced an estimate by step 50. When gain differed by one part in ten million, only 15 did. At one part in a million, three did. At ten parts in a million none did. Both signs gave identical coverage at each of these levels. After a 500-action support every device had an estimate throughout the sweep. At gain 1.00001, giving the program its own longer record increased first-50 reward by .540 [.499, .582] over reset. Reusing the record acquired on the nominal plant produced the same mean improvement to three decimals. A nonempty record is insufficient by itself. Exchanging the 500-action record lowered first-50 reward by .398 [.356, .436]. For one predesignated trace the first rewarded event moved from step 31 to step 80. The rotor had no target-direction motion through the opening 50 steps on that perturbed trace.

At 94% strength, the longer record still helped against reset by .398 [.352, .446] during the first 50 actions. It also beat the fixed alternative by .250 [.197, .303] over that interval but lost .210 [.195, .224] over the whole 1,000-action episode. Thus a delayed estimate and degraded sustained control can occur together. These are pointwise 95% intervals over 16 pairs, conditional on selected programs. A 500-action preparation costs ten short job opportunities. We need a new test of how much preparation is actually necessary and whether further independent searches display similar sensitivity.

X39 used 8,640 episodes, 7,944,000 simulated actions, 369.9 CPU seconds and 588 allocated core-seconds. All 1,024 repeated-input checks passed. No actions were invalid. No GPU or additional paid calls. [Curves](../tables/x24_resolution.csv) · [Estimate coverage and error](../tables/x24_resolution_calibration.csv) · [Paired contrasts](../tables/x24_resolution_effects.csv)

## One extra support action changed the next start

The source of the selected standalone program suggested that an alternate calibration becomes available near action 66. We therefore tested 11 preparation lengths, including 64, 65, 66 and 67, without changing the program. These short interventions depart from the 500-action discovery contract. The separate development cohort contains 64 devices, three new readout starts per device, paired preparation inputs and four laws. We crossed nominal versus continuous strength (uniform from 94% to 106%) with noiseless versus independent angle noise of standard deviation .004 radians. Device offsets stayed fixed. Each readout ran for 1,000 actions with writes disabled.

| Hardware and sensing | Records by 65 | Records by 66 | First 50 rewarded after 65 | After 66 | After 500 |
|---|---:|---:|---:|---:|---:|
| Nominal, clean | 64 | 64 | .541 | .541 | .541 |
| Variable strength, clean | 0 | 64 | .003 | .515 | .515 |
| Nominal, noisy | 0 | 64 | .002 | .539 | .539 |
| Variable strength, noisy | 0 | 64 | .003 | .512 | .512 |

For variable strength without noise, the gain at the 66th support action was .512 [.486, .538] in the first 50 readout actions. It was .509 [.482, .536] with noise. For the former setting the record beat exchange by .298 [.256, .341] and fixed feedback by .363 [.325, .401]. Across the full 1,000 actions it lost .046 [.020, .075] against fixed feedback. A separate 66-step classical endpoint measurement with the historical motor reached .171 in the first 50 actions. All intervals are pointwise paired 95% estimates over 32 device pairs. The short classical arm uses the same number of observation steps, with a different base motor.

All records after 66 and 500 support actions agreed on every device and law, as did 768 corresponding readout sequences. We use deterministic caching when inputs coincide. The run checked 2,560 prefix and repeated-input identities, used 6,912 physical episodes, 4,435,968 actions, 172.2 CPU seconds and 276 allocated core-seconds. No invalid execution, GPU use or paid calls. [All preparation lengths](../tables/x24_window.csv) · [Effects and harms](../tables/x24_window_effects.csv) · [Reuse assumptions](../tables/x24_window_cost.csv)

This sharp change in future performance identifies when a stored estimate became available for one particular implementation. It is evidence of single-episode identification. It also shows why a benchmark made entirely of 50-action episodes can make that program look incapable of adapting. The practical question is whether the system ever gets a longer setup window. For variable strength without noise, a setup with no production credit followed by one 50-action job yields .222 rewarded actions per unit time, expressed as a fraction of actions. Fixed feedback achieves .152 under repeated 50-action restarts. An uninterrupted alternative could also produce during setup. The .070 difference assumes it cannot substitute a longer uninterrupted job, and is sensitive to that scheduling choice.

## Prospective replication across one-hour searches

We designate this motor as a development case and exclude it from the primary replication. Assign five new independent hour-budget searches each to standalone synthesis, adaptation on the historical motor and robust feedback. Keep every attempt. Agents receive the original clean discovery contract without diagnostic results or proposed strategies. On 128 new devices with three paired starts, continuous gain from 94% to 106% and .004 radians of independent angle noise, the primary outcome will be reward in the first 50 actions after one full 500-action support. Compare each adaptive family to reset, exchange and the mean of the equally budgeted fixed searches. A positive result requires gains of at least .05 with positive lower limits after correcting six comparisons. Use 50,000 crossed draws over full device pairs and independent searches. The number of independent searches limits inferential precision.

Shorter supports, including 65 versus 66, are mechanistic diagnostics. We will compare whole episodes and both credited and uncredited preparation, including a fixed motor allowed to produce during preparation. These data cannot reopen a closed transfer comparison. The current evidence does not show whether other searches discover this type of calibration.

## Interface test for the prospective hour-budget replication

We tested the evaluation pipeline on eight development devices and three fresh starts each. It used six previously available five-minute programs, the original case and the historical motor. The independent implementation reproduced all six effect estimates. All 120 support-prefix comparisons passed. The audit checked 720 repeated memory conditions, including 40 explicit readout replays. The study ran 712 physical episodes and 559,768 commands, with no invalid action, in 19.8 CPU seconds and 49 allocated core-seconds. No GPU or extra paid API use.

The first-50 reward difference relative to reset was .172 for the two standalone development programs and .062 for the two modules. The adjusted development bootstrap ranges were [.095, .363] and [−.027, .148]. These coarse estimates use only 500 resamples, four device pairs and two searches per group. Extreme quantiles cannot support a claim here. This checks measurement of first-50 reward, stability, action equality, memory changes and preparation costs. The independent hour-budget programs and devices are separate.

## What if the job ends while a record is being repaired?

In the repeated short-job study, two programs sometimes stayed below .20 reward for ten consecutive jobs. For X46 we kept all ten adaptive programs and followed those two selected cases on 48 new development devices. After five 500-action supports, we remounted the device with changed offsets and gain, or left it unchanged. We varied only the duration available for the next update. The two subsequent non-updating readouts always lasted 100 actions. We checked 8,640 matched prefixes and replayed 960 repeated readout conditions. All agreed.

![Matched support duration and subsequent work](../figures/x24_interrupted.png)

| After the remount | Standalone 2 | Module 4 |
|---|---:|---:|
| Changed record at 100 actions | 0/48 | 5/48 |
| Changed record at 140 actions | 22/48 | 46/48 |
| Next-job reward after 100 | .154 | .139 |
| Next-job reward after 140 | .363 | .444 |
| Paired difference | +.209 [.140, .284] | +.305 [.244, .363] |
| Identical extension without remount | +.004 [−.009, .019] | −.002 [−.024, .022] |
| Recalibrate cold for 100 actions at the remount | .483 | .453 |

Intervals are pointwise 95% from 10,000 whole-device resamples with both starts together. All the measured improvement in these two cases came from devices where the earlier record survived at 100 and was replaced by 140. Mean error in the two stored angle corrections fell from .348 to .162 radians and .305 to .024. We verified their meaning for these programs only. This supports a timing explanation for the selected failures. The 40 extra commands incur costs. Starting cold at exactly the event remained stronger in the standalone case and was statistically unresolved for the module. The event's timing is hidden in deployment.

In a researcher-designed control we allowed the extension only when fewer than 20 of 100 measured speeds reached the task threshold. Mean preparation cost was then 126.7 and 135.8 actions, with subsequent reward .363 and .438. Clearing the record on that same warning also helped after a remount, but cost .032 [.007, .061] and .040 [.008, .077] on unchanged devices. Across the eight remaining controllers the benefit of always extending varied from zero to .156. The two selected cases should not be treated as typical.

The intervention used 20,794 simulated episodes, 3,639,400 commands, 161 CPU seconds and 224 allocated core-seconds. All policies ran without model calls. No GPU or additional paid service. [All 10 programs](../tables/x24_interrupt_windows.csv) · [Paired contrasts](../tables/x24_interrupt_effects.csv) · [When a record changed](../tables/x24_interrupt_delay.csv)

## X47 prospective short deployments and fallback timing

We fixed **128 independent devices in 64 pairs** before sampling. This separate stress test keeps all five stream-trained searches for each of standalone, modular and fixed control. They originally expected 500-action supports. All actual deployments here last 50 jobs. The short, hard limit is 100 actions. We compare the full program with cold restart, freezing after one job, matched-time peer exchange and the mean fixed controller. The main outcome is the fraction of all commands rewarded, averaged equally over gradual drift and remount with changing gain. Include noisy stationary devices to check false alarms. Also compare clearing every five jobs, classical calibration each job and informed correction.

We independently test two **researcher-designed** fallback rules on these same programs. One clears the next record on the low-speed warning. The other allows 40 more commands in the current job, only for settings with flexible deadlines. Each gets a timing control with its own realized decisions shifted cyclically by a random nonzero amount and replayed from a cold start. This offline diagnostic matches counts and command exposure. For clearance, compare against both the unmodified program and the shifted schedule. For extensions compare against the shifted schedule and against always using 140 actions. Charge every command and report reward in the first 100 separately.

Each role contributes eight contrasts. Use 50,000 whole-pair and whole-search bootstrap draws, with two-sided 99.6875% intervals for 16 comparisons. A practical effect requires an improvement above .01 and a positive lower bound. Require all four autonomous contrasts, or both clearance contrasts, for their respective claims. An extension timing effect requires beating the shifted schedule. Superiority to always-long jobs is a separate test.

The four-device pilot generated 64,800 logical episodes and reproduced both intervention trajectories in 12,000 separate fixed-duration replays. It used 6,608,740 simulator commands, 204 CPU seconds and 254 allocated core-seconds without GPUs or paid API calls. The largest adjusted device-only half-width projected from two pairs was .00714 at 128 devices. This was below the .02 expansion rule and cannot quantify search variability. The projected main run takes 7.6 minutes on 20 cores with a 25% margin, excluding queue and analysis time.

| Pre-draw commitment | SHA-256 |
|---|---|
| Original archived programs | `2fbe8b2caa3c2c0abd60bbadfa95ce9e0429154c1db311d84f30b41c21a08ab7` |
| Measurement | `b6037d62e1460d806122dcd2ececdb1580cb6c36f7f5a52725e22d56cf943ef3` |
| Statistics | `d3cd20a087ba4cae434fd8ecb596f78fbcdde8f285ada3983bcbffb8ab0eed3d` |

## Within the 500-action continual study

On 128 new devices we divided every online job at action 100, a diagnostic specified before opening the [50-job study](continual_adaptation.md). We measured reward counts on actual trajectories, averaging the same drift, remount and combined schedules. The pointwise 95% intervals below resample whole device pairs and discoveries. This decomposition did not give programs a chance to update after just 100 actions.

| Retained minus comparator | Actions 1–100 | Actions 101–500 | Total |
|---|---:|---:|---:|
| S versus reset | +7.22 [2.85, 11.21] | −2.41 [−10.80, 7.94] | +4.80 |
| M versus reset | +5.35 [1.20, 9.67] | −6.11 [−13.75, 1.39] | −.76 |
| S versus first record | +9.16 [4.31, 12.96] | +20.69 [7.52, 33.17] | +29.85 |
| M versus first record | +9.28 [3.94, 13.62] | +12.08 [4.71, 19.15] | +21.36 |

S and M gained 28.8 and 19.5 percentage points in the chance of any rewarded action by step 25 over reset. By step 100 the differences were −2.1 and −.6 points. Getting started earlier and making a later deadline are different outcomes. The late component offsets the early gain on these point estimates. Dividing by the small total would give a misleading percentage. The independent short-job study tests actual repeated deadlines, including the consequences of ending adaptation early.

The analysis reused sealed measurements and took 13.7 CPU seconds. [By transition](../tables/x24_prefix_effects.csv) · [By program](../tables/x24_prefix_programs.csv)

## X47 results on repeated 100-action jobs

**Does a startup advantage survive when the episode actually ends early?** On 128 fresh devices, retention improved average work over resetting by 5.03 points for standalone programs and 2.86 points for modules. Continual updating also beat one record held forever. Both roles failed the planned test against the independent robust fixed family. Failure frequency and total work moved in opposite directions.

![Fifty jobs per device with a hard deadline](../figures/x24_deadlines.png)

**Scope.** This is the prospective short-job test above. The code was discovered for longer episodes. We imposed a 100-action deadline on 50 consecutive jobs, with all actions charged. Each adaptive program received only observations and a bounded state. We followed the previous program after each interrupted job. We did not infer updates from a prefix of a longer episode. The primary outcome averages actual rewarded fraction over drift and remount with gain change, with 64 independent device pairs and five searches per contract. A separate stationary noisy condition checks unnecessary interventions.

| Continuous minus comparator | From scratch | Module on the historical motor |
|---|---:|---:|
| Reset every job | +.0503 [.0024, .1220] | +.0286 [.0019, .0598] |
| Freeze after one | +.0662 [.0011, .1270] | +.0696 [.0120, .1334] |
| Exchange every job | +.2110 [.0407, .3482] | +.1801 [.0215, .3050] |
| Robust fixed feedback | +.0945 [−.0758, .2280] | +.0684 [−.0855, .1665] |

The prespecified gain threshold was .01. We used 50,000 paired bootstrap resamples over device pairs and discoveries. All 16 primary tests, including the supervisor interventions below, use 99.6875% component intervals. For the two reset comparisons none of the 128 devices declined in mean S work and 7.0% declined in M. Across individual paths, all ten reset differences were positive, from approximately .001 to .133. Small numbers of independent searches make extreme bootstrap limits fragile. The new test devices are independent of the 500-action study. The same programs appear in both.

**Does the entire history matter?** Full retention scored .4191 for S and .3930 for M. Clearing at the start of each five-job block scored .4304 and .4071. The paired differences for full retention were −.0113 [−.0494, .0136] and −.0140 [−.0459, .0057] with pointwise 95% intervals. This simple intervention discarded all previous blocks. The results are compatible with short-lived useful information. They do not establish a need for a long history.

**How strong was the competition?** The five fixed controllers averaged .3246, ranging from .2364 to .5105. The most productive adaptive path averaged .5210. Both maxima are retrospective. The historical motor without correction scored .1200, with observation-only calibration .2643 and with informed correction .3764. The frozen motor is a different policy from a new standalone discovery. The opportunity cost of classical calibration is charged in full.

**Failures.** At fewer than 20 rewarded actions per job, standalone retention failed 13.22 times per 50 jobs versus 11.57 from reset. Modules failed 15.01 versus 13.93. Two particular programs were below the threshold for the full ten jobs following a remount or return in 31 and 50 of 256 event windows respectively. Events share devices. The same programs did better with five-job clearing, improving from .4005 to .4835 and .3434 to .4203. In the noisier stationary control, the standalone average gain over reset was .0831 [.0344, .1308], a descriptive comparison. The largest gains need not involve tracking drift.

### Did human-designed recovery rules help?

Both rules use the same threshold observable from rotor speed. One clears before the following job after a low score. The other grants the current job 40 extra actions, so it requires a flexible deadline. We also shifted each intervention schedule in time without changing how many interventions occurred. Those schedules are diagnostics with access to a completed path.

| Difference in reward per action | From scratch | Module |
|---|---:|---:|
| Clear after low work minus full | +.0046 [−.0355, .0685] | +.0112 [−.0126, .0585] |
| Clear after low work minus shifted timing | +.0049 [−.0072, .0195] | +.0043 [−.0020, .0121] |
| Extend after low work minus shifted timing | −.0118 [−.0435, .0268] | −.0267 [−.0366, −.0137] |
| Extend after low work minus always 140 | −.0985 [−.1099, −.0848] | −.1072 [−.1214, −.0821] |

Neither rule met its joint or timing-specific success requirement. In modules, allocating the extra actions specifically to low-work jobs produced less total reward per action than the shifted schedule at identical cost. Its first-100 score was .4178 versus .4085, so the conclusion depends on what the deployment values. Even on the stationary control the extension fired 11.0 and 12.1 times per 50 jobs on average. A low score does not identify a change reliably.

**Cost and checks.** The evaluator processed 2,073,600 logical jobs, 1,605,286 simulated jobs and 170,858,120 commands plus 629,200 independent verification commands. All 16 primary estimates were reconstructed. Independently resampled limits differed by at most .0032. Simulation and analyses used 5,708 CPU seconds and 6,145 allocated core-seconds. No GPU or additional API purchase. Offline model cost is unknown. Tables report proposed writes even for conditions that subsequently discard them. No inference of learning is made from the number of writes.

**Next test.** Does a fresh search explicitly optimized for a 100-action deadline find better fixed feedback, better memory, or both? We will independently vary the discovery horizon and deployable memory, holding the wall time and command ceiling fixed. For scientific review, should the quality floor refer to average productive work, missed jobs or a weighted combination?

[Primary and secondary comparisons](../tables/x24_short_effects.csv) · [Every program](../tables/x24_short_programs.csv) · [Work and failures](../tables/x24_short_totals.csv) · [Failure windows](../tables/x24_short_events.csv)

## Independent discovery replication before any new program search

The initial allocation is five blocks of six new programs. We committed to **five more blocks before any new attempt**, for a total of 60 searches. A paired sign test on five blocks has a best possible two-sided probability of .0625. Ten blocks bring that bound to .00195. Increasing device count alone cannot resolve this limitation.

Every block uses a fresh development bank and six empty-context sessions. Each of the standalone, inherited-motor and fixed-feedback roles receives either a 100-action or 500-action objective in independent sessions. The assignment order is randomized within roles. All have the same five minutes, two CPU cores and a two-million-command ceiling. Equal command ceilings permit different numbers of episodes. A separate 120-episode interface check over 40 development devices reproduced all 19,200 actions' observations and scores with zero measured difference, and only the nominal model was visible. It used 2.87 CPU seconds. No new discovery outcome is included here.

The primary deployment is 50 jobs of 100 actions on paired drift and remount-with-gain schedules. Compare continuous updating at the matched discovery horizon with reset, frozen first, exchange, independent fixed control and five-job clearing, in both adaptive roles. Also test how the assigned horizon changes the effect versus reset for each role. Require an effect above .01 and a positive lower bound with adjustment across 12 contrasts. Use joint resampling of whole six-program development blocks and whole device pairs. Report exact whole-block sign tests with Holm adjustment under symmetry. A deployment claim requires the four original controls, and deeper history also requires the five-job comparison. Keep both temporal batches, failures and 500-action deployment results visible. A separate ranking based on development work must precede any test draw. We will report the final device count and evaluation commitments after the pilot.

The digests of the two assignment lists before any solver launch are `ec1ae6b3215b9f2fd5a26cceaa9d3b4bc2e3f850e5f85eda24c2ff5a92074adf` and `1a4a1249e5cc8dc536bdea5aa28875a5d1569deac9eea3416e69e76b8644e3e1`.

## Matched-horizon harness check

Before the first new search we replayed six frozen development programs and three references on four separate development devices. We exercised two deployment lengths, drift and remount with effectiveness changes, 50 online jobs, and seven non-updating readouts. The six adaptive interventions include a diagnostic using the record produced by the preceding cold episode. This intervention requires an additional shadow run. It tests recency and cannot compete on equal deployment cost.

All 26,448 logical episodes matched a full execution without caching on actions, rewards, event times, input and output state and memory size. The cached run executed 22,958 episodes and reused 3,490. An independent check reconstructed every memory assignment and verified 11,610 matched-prefix reward and event summaries when both lengths had an identical initial record. The two passes used 6,952,200 and 7,934,400 commands respectively, together costing 686 CPU seconds including checks. No new discovery or efficacy estimate enters this implementation check.

## Does earlier calibration free the full preparation interval?

The strongest fixed motor on the new development ranking briefly moves the arm while estimating angular offsets. If identification alone accounts for this delay, a correct record should allow immediate release. We took a separate copy of this motor and varied only the preparation, retaining the original calculations after release. The original program remains frozen. This was an investigator-designed development intervention. It did not inform candidate selection or see the fresh ranked test.

![Motion, timing and value of an earlier angle estimate](../figures/x24_launch.png)

A two-pair pilot preceded 32 new paired blocks. Both devices received a separate 100-action support, then four new 500-action starts without updates. Each block encountered four laws with shared starts. Both angle offsets ranged over ±.35 radians. The noisy condition added .004 reading noise and .008 restart scatter, in radians. The gain condition also varied actuator strength from .94 to 1.06. The stress condition raised scatter to .04. The evaluator-only diagnostic corrected the current offset and restart scatter exactly, leaving white noise and gain unchanged. No deployed student saw a physical label.

We compared the original motor, a previous estimate with the original timing, and a grid of eight preparation lengths from zero to 25 actions. We varied active movement, waiting with zero input, keeping an earlier record, a peer record and a zero record with its presence flag intact. Four-fold selection held out entire device pairs and pooled the first three laws to choose one duration by work through action 100. All four splits selected 12 actions for both retained and exact correction. The original motor took 23.45 actions on average in the noisy gain condition. Paired 95% intervals use 20,000 resamples of whole blocks and are pointwise.

| Noisy gain condition | Work by 100 | Difference from current estimate, points |
|---|---:|---:|
| Current measurement and original timing | .5225 | Reference |
| Retained, original timing | .5212 | −.13 [−.90, +.65] |
| Retained, immediate release | .4556 | −6.68 [−9.81, −3.43] |
| Exact, immediate release | .4766 | −4.58 [−7.96, −1.34] |
| Retained, 12 actions of motion | .5276 | +.51 [−1.66, +2.83] |
| Exact, 12 actions of motion | .5312 | +.87 [−1.76, +3.51] |

With retained calibration, moving for 12 actions beat waiting equally long by 15.59 points [12.56, 18.46]. At this timing, replacing the record with a peer cost 37.27 points [31.27, 42.87] and zeroing it cost 35.80 [31.59, 39.95]. Both numerical controls lack the original motor’s ability to remeasure. Their large deficits give a misleading impression of the gain available over competent recalibration. Against that alternative, 51.6% of devices lost work and the two-point promotion rule failed. Under high scatter the difference fell to −9.38 points [−11.77, −6.86]. We will not expand the fixed-duration intervention.

**What happened during the first contact?** In the first two blocks we retained complete trajectories for all interventions. On one start, immediate release made early contact but initially rotated the wrong way. Its first rewarded action came at 284. With 12 preparation actions it came at 19, versus 32 under the original timing. On another start the order reversed. The same 12-action intervention first scored at 207, immediate release at 18 and the original motor at 30. Exact correction still did not score until 150 with the 12-action preparation. These are selected examples from the prespecified trace sample. They motivate a check of initial posture and rotor orientation as explanations for the reversals.

In the noisy gain condition, shortening preparation with the earlier record brought the first reward forward by 3.87 actions on average but delayed the first completed run of 20 by 10.42 actions. Both metrics use 501 for no event within 500 actions. The 100-action support itself delivered .5186 work. Counting support plus four 100-action restarts gave .5258, or .4221 if calibration work is discarded. The estimate used two numbers. No autonomous discovery of this intervention is implied.

The 1,280 native paths matched their instrumented cold copies. All 256 supports produced a record. One high-scatter readout failed to release within 100 actions and remains included. An independent check reproduced all 276 rows, 244 differences and ten timing choices. Pilot and full study used 31,606,400 actions, 1,138.4 CPU seconds and 1,366 allocated core-seconds. No GPU or paid API was used. Inference cost remains unknown.

[All laws and intervals](../tables/x24_launch.csv) · [Paired contrasts](../tables/x24_launch_effects.csv) · [Duration choices](../tables/x24_launch_choice.csv) · [Preparation and support](../tables/x24_launch_gate.csv)

## When early contact starts rotation the wrong way

The preceding two examples differed in both arm posture and rotor angle. To isolate those factors, we crossed four initial postures with four orientations on each of 64 new development devices. A separate four-device pilot tested the harness. The physical offset, actuator gain, restart scatter and observation noise realization were identical within a grid. Each device supplied one separate 100-action calibration, then 16 fresh combinations with no learning during their 100 actions. We used the preceding noisy gain law. We redrew a whole grid when any start had contact, rejecting 41 grids in total. The resulting sample is balanced by construction and can differ from ordinary resets.

![Direction at startup and conditional choice of launch](../figures/x24_grid.png)

We compared the unmodified feedback motor, immediate and 12-action preparation with the previous record, the same timing with zero and exact corrections, and waiting for 12 actions with the previous record. The first motion was the first observed angular speed of magnitude at least one radian per second. The desired direction is negative. Absent events count as action 101. We retained all unsuccessful actions and used only permitted measurements for student execution.

With the prior, immediate launch made contact after 11.2 actions on average versus 17.4 with movement first. Yet the rotor initially moved the wrong way in 47.4% versus 35.5% of starts. The first reward arrived at 44.4 versus 39.1 actions. Wrong-way motion was associated with less work in both arms. Direction occurs after the intervention, so these differences cannot identify a causal effect of direction alone.

Moving first gained 2.88 points [0.72, 5.04] over immediate release with the same prior. It gained 3.22 points [1.25, 5.18] with exact correction. Against current feedback the prior with movement gained just .43 points [−1.24, 2.09]. The original timing remains a strong comparator.

**A crossed physical test.** Within each grid, subtract the mean preparation effect from each cell. Split this centered quantity into a row mean, a column mean and the remaining deviation. Summing squared terms across grids before dividing by the total gave 24.9% for arm posture, 23.2% for orientation and 51.9% for the remaining variation. The remainder includes interactions and unresolved variation. These are descriptive shares for this grid design. We do not interpret them as variance components of a physical population.

At a fixed rotor angle, varying posture produced both a gain of at least five points and a loss of at least five in 68.4% of four-start sets. At fixed posture, changing angle did so in 69.5%. Both types of reversal occurred somewhere on 62 of 64 devices each. Switching one initial coordinate group can substantially change the value of the very same memory.

**Can an observer predict the better timing?** A development-only choice among the original motor, immediate use of the prior and use after 12 actions was fitted on three of four device folds. We excluded complete grids when choosing on the others. One timing for all starts earned .5111. Choosing by observed posture earned .5219, by calibrated posture .5235 and by observed angle .5270. Angle-based choice gained 1.59 points [.19, 3.08] over constant timing. Seeing all potential outcomes of each individual start would yield .6494. This hindsight number cannot be achieved by looking at the initial observation alone unless it perfectly predicts which outcome will occur.

All reported intervals are pointwise 95% limits from 20,000 device draws holding the fitted decisions fixed. They omit training-set uncertainty. This check used one motor and two prior calibration values, with independent replay of all 7,168 menu choices and 193 aggregate checks. Support delivered .5239 mean work. The pilot, grids and checks used 884,000 commands, 101.4 CPU seconds and 147 allocated core-seconds, with no GPU or extra API spend. The next question is whether a program can learn useful launch choices from its own past experience. A fresh test must include ordinary independently sampled starts and report how often the same type of start recurs.

[Motion](../tables/x24_grid_motion.csv) · [First direction](../tables/x24_grid_first.csv) · [Factor shares and reversals](../tables/x24_grid_share.csv) · [Decision rules](../tables/x24_grid_choice.csv)

## Sealed assignment for the long-search replication

The last two hour-long searches have closed. Commitment X41L **2c4f61a6111afc28** records the fifteen assigned searches and the designated case and historical comparator. The role assignments and analysis were specified before the scaling outcomes. The programs overlap with the scaling study, except for the separately reserved search and fixed controls. We did not select eligible files on their performance in that study. We will draw new physical devices only after public verification of this commitment.

Five independently initialized searches per role had one hour and up to 24 million simulator commands each. The modular searches inherited a motor acquired earlier. Test two independent sensor offsets within ±.35 radian, strength within .94 to 1.06 and reading noise with .004 radian standard deviation. The primary question is whether 50-action work after 500 preparation actions increases by .05 relative to reset, a peer record and separately acquired fixed feedback, for both adaptive roles. Use 128 devices in 64 independent exchange pairs, three fresh starts each, 50,000 crossed bootstrap replicates and six two-sided 99.1667% intervals. Show the development-selected reference separately.

Include windows of 25, 50, 100, 200, 500 and 1,000 commands. Treat 50, 65 and 66 commands of support as separate probes outside the standard contract. Charge the preparation period including work foregone by an uninterrupted fixed policy. Changing state alone is insufficient evidence. A useful result here would still require an application with repeated starts and a stable setting.

### Independent one-hour discoveries replicate the short-job advantage

The question was whether a device record accelerates useful work across independently written motors, and whether the original sharp switch at 66 support actions reappears. We locked assignments before searching and their fingerprints before drawing 128 new devices. Each joint bias was uniform within ±.35 rad, strength uniform from .94 to 1.06, and reading noise had SD .004 rad. Each device shared its hidden parameters across a single 500-action support and three distinct readout starts. No readout updated the stored record. All 15 replication searches count, five per group with an hour and up to 24 million commands each. The modular five inherited A4. Fixed feedback could use the current episode. The earlier selected motor AS81 has its own row outside the replication.

**Primary endpoint.** Fraction of the first 50 actions earning Spin reward. Changes in percentage points and two-sided 99.17% intervals use 50,000 crossed draws over the 64 device pairs and the independent searches within each role. Shared controller comparisons use the same weights. Six Bonferroni tests required a positive lower limit and a gain of at least five points. All six passed. Discovery uncertainty remains imprecise with only five programs per role. These programs overlap the duration study, while the test devices are new.

| Program family | Retained | Gain vs reset | Gain vs exchange | Gain vs fixed |
|---|---:|---:|---:|---:|
| Standalone | 49.49% | +34.66 [25.54, 42.67] | +41.33 [32.46, 48.78] | +39.20 [21.61, 51.38] |
| Modular | 39.29% | +26.08 [14.83, 39.81] | +29.81 [22.74, 37.17] | +29.00 [10.35, 43.26] |

![Paired startup effects and decay across horizons](../figures/x24_restart.png)

Each of the ten adaptive discoveries cleared the practical reset margin individually. Averaged over starts and programs, retention harmed 0/128 devices for standalone and 1/128 for modular. Removing one discovery moved either reset estimate by at most 4.42 points. The fixed group averaged 10.29% with one at 34.02%. Raw A4 scored 7.11%, classical calibration 16.93% and informed A4 15.13%. These references keep their particular motor. The design measures reusable startup information after a single encounter. It cannot establish continued learning. The searches optimized longer jobs, so the fixed comparison could change with a deadline-specific discovery objective.

**Where replication failed.** Extending preparation from 65 to 66 actions raised AS81 from .0015 to .5181, with essentially no change in the two replication groups (.4866 to .4866 and .3754 to .3772). With 500 preparation actions the reset advantage shrank at the 1,000-action horizon to +5.23 [3.60, 6.91] and +2.72 [−.55, 5.89] points. These secondary 95% intervals condition on the discoveries. Respectively 22.7% and 35.2% of devices were worse at that horizon. A longer job gives ordinary feedback time to catch up.

**Opportunity cost.** For K fresh 50-action jobs, divide credited preparation reward plus expected job reward by 500 + 50K. With no credit for preparation, at one job standalone and modular yield .045 and .036 versus .103 for immediate fixed feedback. At ten jobs these rise to .247 and .196. A fixed motor allowed productive continuous setup still leads by .138 and .189 at ten jobs. The ordering reverses by 100. These are workload scenarios. Whether useful work is possible during setup should determine the comparator. Evaluation and audit took 643.51 CPU seconds across 18,503,296 main commands. The check rebuilt all six estimates. Inference price is unavailable.

[Primary effects](../tables/x24_restart_primary.csv) · [All windows](../tables/x24_restart_windows.csv) · [First and stable reward, latency and record use](../tables/x24_restart_profiles.csv) · [Paired effects](../tables/x24_restart_effects.csv) · [Work rates](../tables/x24_restart_rates.csv)

**Review question.** How much of the gain survives a fixed competitor independently designed for the exact short deadline?

### Can a fixed 50-action specialist catch a calibrated program?

**Conditional prospective assignment.** Lock `b6dc528a6e139ac6`. The one-hour study gave the fixed motor a longer objective during development. An agent informed of the exact deadline might find a stronger immediate response. If prior assignments close with at least 145 minutes and enough capacity for all stages, run twelve blocked sets of four independent from-scratch searches, with one fresh development bank per block. Match the objective to 50 or 1,000 actions and allow either one 500-action support or no record. Each search gets five minutes, two cores and two million simulator commands. This changes the budget from the first replication. Keep the studies separate.

All four assignments use the same noisy gain and angle-offset law as the replication, both in discovery and evaluation. After a second public file commitment, use 128 new devices, 64 pairs and three starts each. The scored fraction over a fresh 50-action job is primary. Compare the short adaptive controller with reset, exchange and the short fixed competitor. Measure specialization in fixed feedback and the corresponding interaction with permission to retain a record. The family uses two-sided 99% intervals with 50,000 crossed whole-block and device-pair draws and Holm correction of exact block sign flips under symmetry. Require .05 materiality and passage of both uncertainty checks. The deployment argument requires positive results on all first three contrasts. Compare rates with and without charging preparation, including the fixed alternative allowed to work during setup. Keep failures at zero. No evaluation-dependent replacements or extra groups.

Development replay agreed on all 80,080 observation frames for 80 starts and 80,000 actions. A separate four-file fixture checked 12 conditional summaries and five test calculations. Neither exercise measured new policy competence. Delivery depends on remaining time after the earlier resource comparison.
