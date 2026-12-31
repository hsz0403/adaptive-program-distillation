# Separating a motor skill from the ability to calibrate it

## Can a short wait or better cold controller replace the saved record?

**Development study X124.** The timing experiment showed that two programs dominated the benefit of stored calibration. We kept all eight programs frozen. Advisors should ask whether waiting for better readings can achieve similar performance and whether just choosing a feedback controller by development results is sufficient. Every wait was charged against the original 1,000-command tongs deadline. No intervention received an interruption flag.

We tested a fixed pause of 19 commands before starting the controller, and a monitor that holds the current wrist pose and keeps the previous finger target when the finger packet repeats early in a job. The fixed delay was given a bound on the outage duration. The monitor assumes exact duplicates, which may fail with sensor noise. These are researcher-designed execution controls, outside the autonomous policy. All alternatives use the same frozen motor for each comparison. Retention pays one 350-command support with healthy sensing. Cold alternatives have no support.

| Eight programs on eight development devices | Intact | First 12 updates missing | First 18 updates missing |
|---|---:|---:|---:|
| Correct retained record | 64 | 64 | 64 |
| Cold start | 64 | 48 | 41 |
| Fixed pause | 61 | 61 | 61 |
| Repeat monitor | 64 | 61 | 61 |

Each column uses the same 64 starts. Retention exceeded cold performance under the two interruptions by 30.47 points [28.13, 31.25] and both pause controls by 4.69 points [0, 9.38]. The 98.75% intervals use 50,000 paired device resamples and condition on these eight programs. These pilot limits are unstable. The six remaining failures under each pause all involved module 84. Cold module 85 succeeded once in eight with the longer interruption, down from eight with the shorter one. Healthy supports themselves achieved 59/64.

We ranked the eight unmodified cold programs by successes on all three schedules, then lower time charged through completion or deadline, then identifier. Five achieved 24/24. The selected program, DM83, required 5,463 commands. It receives no new tuning. Counting these same 24 trials as independent validation would be optimistic. Its repeated appearances in the aggregate comparisons do not add devices or discoveries.

**Audit.** The primary run used 229,022 commands, with 720 executions and 112 deterministic reuses. An initial independent checker added a physical offset to a held command before converting to the platform's double precision. It failed the action comparison. After matching the original conversion order and retaining every original case, independent replay verified 16 supports and 192 readouts with another 66,337 commands. A second calculation verified all 768 assignments, 144 contrasts and the selected program. The pilot and checks including the failed check cost 962.8 CPU seconds and 1,215 reserved core seconds. Failed replay commands were not fully metered. No GPU, new paid service or runtime model.

**Prospective test X125.** Commitment df04a488078d9342 precedes sampling. Run the same eight frozen programs on 256 new devices, one support and two fresh starts each. Independent offsets are uniform within ±.15 radians. The largest pilot device SD of .0647 suggests a 1.01-point half-width at this sample size. Primary effects subtract unmodified cold, fixed delay, repeat monitor and the pilot-selected cold controller from correct retention. Average the two interruptions within each device. Hold all starts, schedules and programs together during 50,000 bootstrap draws of devices. Use 98.75% two-sided limits for four primary comparisons. Require a retention advantage of at least five points and a lower bound above zero. For a competitive alternative require the upper limit below five points and inspect clean performance separately. Also show a conservative simultaneous bound for the frequency of rescues to guard against zero-width empirical intervals at ceiling. The selected controller represents the cost of searching all eight. Do not update policies, replace devices or stop for interim outcomes. The test applies to these programs and fault schedules only.

[Development cells](../tables/x24_pause_dev_cells.csv) · [Paired outcomes](../tables/x24_pause_dev_contrasts.csv) · [Support](../tables/x24_pause_dev_support.csv)

## When a saved calibration prevents a startup failure

![Tongs success differences and paired uncertainty by sensor timing](../figures/x24_outage.png)

**Question and design.** Can a correct prior record replace sensor information that gets lost as work begins? After conflicting pilot results, X103 locked 128 new tongs devices in 64 exchange pairs, two fresh starts per device and eight hour-budget programs excluded from the pilots. Four were standalone, four inherited frozen D4. Each had one 350-command healthy support. Each hidden finger command offset was constant and uniform within ±.15 radians. Score official completion by 1,000 commands with read-only memory. Each program contributes 256 jobs per cell. The 2,048 paired jobs within a schedule share devices and four discovery indices.

At 50 Hz, the first finger sample was repeated for the next twelve readings, a maximum age of 240 ms. The matched later interruption began after reading 13. A separate schedule always delivered the finger measurements two samples late. Flange observations remained current throughout. No status flag, outcome or simulator information reached the programs. The deliberate interruptions are diagnostic stress conditions. Their field prevalence is unknown.

| Sensor schedule | Correct record | Reset | Peer record | Correct minus reset in points |
|---|---:|---:|---:|---:|
| Intact | 2,046 | 2,044 | 1,284 | +0.10 |
| Early hold | 2,046 | 1,580 | 1,034 | +22.75 |
| Later hold | 2,043 | 1,937 | 1,174 | +5.18 |
| Two-sample lag | 1,782 | 1,506 | 966 | +13.48 |

**All three fixed-cohort tests passed the five-point criterion.** After 50,000 paired bootstrap draws of intact exchange pairs, Bonferroni 98.33% intervals put the early retention advantage at +22.75 points [21.68, 23.73], the extra advantage over intact sensing at +22.66 [21.58, 23.63] and the extra advantage over later interruption at +17.58 [15.38, 19.63]. Early retention rescued 467 jobs and cost one. One alternative explanation is benefits from any record. Peer success actually fell 26.66 points relative to reset, almost entirely in modules.

**Two programs explain 464 of the 466 net rescues.** This limits generalization. Crossing discovery indices and device pairs gave intervals of [0, 47.27], [0, 47.27] and [−0.44, 39.57] points for the same three effects. The corresponding two-sided sign probabilities were .25, .50 and .375. With four discovery indices the minimum possible probability was .125. Several programs did just as well starting cold.

| Independent index | Standalone retain / reset | With D4 retain / reset |
|---|---:|---:|
| 82 | 255 / 254 | 256 / 255 |
| 83 | 256 / 8 | 255 / 255 |
| 84 | 256 / 256 | 256 / 40 |
| 85 | 256 / 256 | 256 / 256 |

**Mechanism and falsification.** When the support also suffered the early interruption, the mean advantage over reset was exactly zero with a pointwise 95% interval of [−0.24, +0.24] points. Three rescues and three losses remained. Healthy support itself succeeded in 981 of 1,024 jobs, compared with 750 with the interruption. A good record can replace missing current information in some controllers. This design cannot establish updating beyond the first support.

The first discordance in the prespecified trace order involved standalone 83. At the first command, wrist targets matched and finger commands differed. By action 50, wrist positions differed by 56 mm. The retained run reached its third pinch at 251, lifted at 269 and completed at 298. Reset achieved none of those milestones in 1,000 commands. On all 256 cold early starts for this program, only 30 reached a first pinch and eight reached the third. For module 84, 253 lifted but only 40 reached the third pinch. Each reached all three pinches on all 256 starts with clean support. Counting lifts alone would miss the latter failure mode.

**Competing controls.** Under early hold, unmodified D4 achieved 31/256, classical calibration 200/256 and informed correction 204/256. The five earlier five-minute fixed programs achieved 341/1,280 in total. They have much smaller discovery budgets. Six hour-budget adaptive programs already scored at least 254/256 after a reset. A development-selected robust alternative may avoid the interruption loss without paying for calibration. No deployment recommendation or transfer gate follows.

**Checks and resources.** A separate reconstruction checked 34,816 readouts. Independent reexecution checked 96 supports and 408 readouts. No invalid actions were recorded. The main allocation ran 35,744 physical episodes and 17,193,641 commands with 1,280 exact reuses. The main run and checks used 55,177.9 CPU seconds and 58,129 reserved core seconds. Each adaptive record used eight numerical bytes. No GPU or paid API. Model costs and inherited motor costs remain separate. The next analysis prices a mistaken record against the probability of losing early feedback. Before deployment, how should sensor faults be weighted and how often can the identity of a saved record be verified?

[Program counts and milestones](../tables/x24_outage_cells.csv) · [Paired intervals](../tables/x24_outage_effects.csv) · [Discovery dispersion](../tables/x24_outage_index.csv) · [Support cost](../tables/x24_outage_support.csv)

## Where did tongs controllers fail?

The motor may dominate the score of an adaptive program. We predicted that failures in the earlier from-scratch controllers would occur before the final lift. X02 is an exploratory diagnosis on 12 new starts per condition. D4 is the historical motor. We compared it with the same motor deprived of two thumb readings during approach, with common finger command errors sampled uniformly within ±0.15 radians and with the corresponding bounded, parameter-aware correction. We also reran the five historical adaptive policies at reset and their five fixed counterparts on nominal physics. No new policy was selected on these starts.

| Condition | Trials | Sustained grasp | Third pinch | Lift | Success |
|---|---:|---:|---:|---:|---:|
| D4 nominal | 12 | 12 | 12 | 12 | 12 |
| D4 thumb readings masked | 12 | 12 | 2 | 12 | 2 |
| D4 shifted | 12 | 5 | 0 | 5 | 0 |
| D4 with known correction | 12 | 12 | 9 | 12 | 9 |
| Historical adaptive at reset, nominal | 60 | 36 | 12 | 44 | 10 |
| Historical robust, nominal | 60 | 35 | 11 | 46 | 9 |

All arms made contact with multiple digits on every trial. Sustained grasp means at least two digits in contact with the object lifted by at least 2 cm for 25 consecutive steps. Lift counts reaching the height threshold at any time. Success requires three qualifying hinge closures followed by 30 consecutive steps at least 10 cm above the table. The component events can overlap and need not be nested. An object can be raised without completing the manipulation.

Masking after 65 actions reduced success by .833, paired 95% interval [.583, 1.000]. Correcting the shifted commands recovered .750 [.500, 1.000]. Intervals use 10,000 percentile bootstrap samples of the 12 paired starts and are exploratory. Small samples and boundary rates make this uncertainty estimate optimistic. The historical groups share starts. Sixty trials correspond to five distinct programs. The historical controllers had unequal search costs.

The first masked failure we inspected crossed the first pinch threshold at action 166 and the second at 184. Its unmasked counterpart crossed at 142, 164 and 183. Both lifted the object. This motivated an independent test of whether the timing needs to depend on current contact. It also suggests evaluating a learned module around the same motor before attributing score differences to the quality of its estimates.

X02 consumed 168 trials, 136,144 actions and 403.6 worker CPU seconds. No GPU or paid API was used. [Milestones](../tables/x24_milestones.csv) · [Screening intervals](../tables/x24_screen.csv)

## Discovery comparison and review

Dedicated empty-context sessions receive either the task alone, the task and an immutable motor, or the task and a newly discovered nominal controller frozen by a different session. A separate robust control receives the development variations and no persistent state. Each has five minutes and two CPU cores for the first comparison. Two-stage discovery spends two such budgets. Historical motor discovery is charged separately. All attempts count, including missing submissions. The next question is how much of a modular advantage survives after conditioning on the same motor and matching observations. A second question is how often a fresh nominal discovery achieves enough competence for any of the adaptation mechanisms to matter.

## X04 · Does a generic vertical motion suffice?

We replaced only the vertical command trajectory, leaving the frozen motor and the rest of the action intact. This tests the possibility that masking simply produced a bad trajectory and that a single well-timed movement could work as well as feedback. We paired 64 new nominal starts into 32 independent blocks. Each pair exchanged the trajectories recorded on its two starts. The fixed trajectory was the pointwise median from the 12 earlier nominal development starts. Every arm used the same starts. The replay of a start's own trace had to reproduce the exact outcome and milestone times.

| Arm | Successes | Feedback advantage [95%] | Third pinch | Sustained grasp |
|---|---:|---:|---:|---:|
| Live D4 | 63/64 | Reference | 64 | 63 |
| Own trace replay | 63/64 | .000 [.000, .000] | 64 | 63 |
| Exchange between starts | 29/64 | .531 [.359, .703] | 32 | 47 |
| Fixed development median | 28/64 | .547 [.438, .656] | 38 | 51 |
| Mask thumb readings | 24/64 | .609 [.484, .734] | 24 | 64 |

All replay checks passed. A generic trajectory retained less than half of the original success rate. Masking again allowed 64 lifts but lost 40 third pinches. Exchange damaged both sustained grasp and pinch completion. The paired pointwise intervals use 10,000 bootstrap resamples of 32 whole pairs. This development experiment conditions on a single motor and does not distinguish table height from object position or contact forces. It measures dependence on feedback within a trial. There is no persistent state.

The 396 rollouts include 12 construction runs, 64 donor recordings and 320 comparisons. They cost 178,245 actions, 577.5 worker CPU seconds and 70.0 seconds of elapsed simulation work with 12 cores. No GPU or additional paid API was used. [Paired contrasts](../tables/x24_timing.csv)

The next falsification should hold table height constant while changing lateral placement and then reverse those roles. Which part of the motor needs to be inherited to keep the calibration comparison interpretable?

## X05 · Which part of the current start matters?

![D4 success with feedback or exchanged height trajectories](../figures/x24_height.png)

One explanation for the failure of exchanged trajectories is a mismatch in table height. Another is that the contact response depends on where the tongs sit on the table. We independently sampled two heights and two horizontal positions per block from the nominal randomization. We then crossed them to form four starts. The experiment used 32 fresh blocks, the same frozen D4 motor, and a predeclared contrast between borrowing motion across positions at the same height and borrowing it across heights at the same position.

| Vertical commands | Success | Three pinches | Lift |
|---|---:|---:|---:|
| Live feedback | 122/128 | 124 | 125 |
| Own replay | 122/128 | 124 | 125 |
| Different horizontal position only | 122/128 | 125 | 123 |
| Different height only | 53/128 | 64 | 93 |
| Different position and height | 46/128 | 57 | 94 |

The paired advantage of matching height over matching position was **.539 [.406, .672]**. Twenty-five blocks favored matching height, seven tied and none favored matching position. The interval uses 10,000 resamples of complete four-start blocks. The comparison cleared the predeclared development threshold of .10 with the interval above zero. The feedback advantage over exchanging position alone was .000 [−.047, .039]. This narrow comparison does not establish invariance to all possible placements.

Every own-replay check passed. The 640 trajectories used 280,795 actions and 803.3 worker CPU seconds in 69.3 seconds elapsed on 16 CPU cores, with no GPU or paid API. [Aggregate table](../tables/x24_factorial.csv)

Table height changes at each ordinary benchmark reset. A device-specific memory cannot predict a fresh independent height. This makes current-start sensing a plausible bottleneck for newly synthesized motors. The result is specific to one controller and the nominal placement range. A stronger mechanistic test would restore only the height-dependent alignment and test whether success returns while keeping the donor's timing intact. That intervention would use privileged information solely for diagnosis.
 
## X07D · The modular program is strong even after reset

Before choosing the size of a separate independent evaluation, we ran an operational pilot on six new validation devices paired in draw order. All methods faced two nominal and two shifted starts per device. The same two shifted starts were used across memory conditions. Two 350-command support episodes had separate starts. The controller observed no scores or outcomes. Readouts were unable to save state. We measured official success by 1,000 actions.

| One discovery per method | Nominal | Shifted reset | After one | After two | Exchanged after two |
|---|---:|---:|---:|---:|---:|
| From scratch | 5/12 | 7/12 | 8/12 | 10/12 | 8/12 |
| Module around D4 | 11/12 | 11/12 | 11/12 | 11/12 | 5/12 |
| Nominal first stage | 2/12 | 1/12 | — | — | — |
| Independent second stage | 5/12 | 3/12 | 2/12 | 2/12 | 3/12 |
| Robust fixed | 0/12 | 0/12 | — | — | — |
| D4 with classical identification | 11/12 | 4/12 | 9/12 | 9/12 | 2/12 |

Informed correction of D4 scored 9/12. The strongest shifted result came from the D4 module. Its gain from keeping the correct memory was zero. Exchanging memory cost six successes. This distinction matters because a large exchange penalty can coexist with no gain over starting fresh.

The from-scratch policy gained .250 versus reset, .167 versus frozen after one, and .167 versus exchange after two supports. The respective descriptive paired 95% bootstrap intervals were [0, .500], [0, .250] and [0, .250]. There are only three independent device pairs. These are unstable intervals conditional on one discovery. Nominal and shifted starts differ. The higher shifted score does not establish that a perturbation helps.

In the two readouts that improved between supports one and two, the object already rose above the height threshold under the earlier state. The new state allowed a third closure. On one other start, retaining the first state lost the third closure compared with reset. The second support shifted the stored scalar by less than .002 radians on every device. All 12 action sequences changed. Contact sensitivity, small sample variation and improved calibration could each contribute. A larger test must include all discoveries, estimate how often a change makes behavior worse and perturb the stored estimate independently of its accuracy.

The pilot used 330 executed episodes, 197,027 actions and 589.2 parent-worker CPU seconds in 66.1 elapsed seconds. There were zero invalid episodes. Exact deterministic reuse avoided 312 duplicate readouts. Actor and infrastructure costs are additional. The six distinct controller paths also passed a repeated action-digest check. No GPU or additional paid service was used.
 
## X07AR · High Spin scores need little persistence

We froze the first independent five-minute attempt in each condition and evaluated two readout starts on each of 16 development devices. Two 500-action supports ran before the last readout. Device pairs shared start assignments across methods and budgets. The mean is the fraction of 1,000 rewarded actions. The last column gives the after-two minus reset difference with a pointwise 95% percentile interval from 10,000 resamples of eight paired-device blocks. This is a resource and variance pilot with only one new discovery per method.

| Method | Nominal | Reset | One | Two | Swapped | Two minus reset [95%] |
|---|---:|---:|---:|---:|---:|---:|
| From scratch | .833 | .825 | .889 | .889 | .072 | .064 [.003, .126] |
| Module around A4 | .942 | .946 | .950 | .950 | .109 | .004 [−.003, .011] |
| New nominal stage | .971 | .352 | — | — | — | — |
| Independent second stage | .960 | .952 | .963 | .963 | .235 | .011 [.001, .025] |
| Robust fixed | .919 | .909 | — | — | — | — |
| A4 with classical identification | .924 | .201 | .869 | .817 | .100 | .616 [.435, .787] |

The strongest adaptive program was already strong at reset. None of the three new adaptive programs changed its stored state after the first support. The from-scratch controller gained the most from a first support but fell below the robust fixed controller after calibration. The second classical sample made performance worse on average. Its paired change was −.052 [−.165, .011]. Informed A4 scored .922. Nominal and shifted starts are distinct.

The Spin pilot also included all ten historical adaptive and robust submissions on the new validation starts to size an independent startup study. The entire pilot used 2,000 executed episodes, 1,856,000 actions and 33.0 parent-worker CPU seconds in 6.0 elapsed seconds. It avoided 1,952 identical deterministic readouts. No invalid episodes occurred. The evaluation harness initially imposed an unneeded equality between a module's internal phase and the external clock. We withdrew the pending run before allocation or evaluation, preserved the complete draw and all program hashes, and kept the one-motor-call-per-action rule. Each controller passed a repeated reset action-digest check. No GPU or additional paid API was used.

### Scope and costs of both pilots

The [pilot table](../tables/x24_pilot.csv) lists all sessions and estimates. A and D indicate Spin and tongs. S is from scratch, M uses an inherited controller, N is the first nominal stage, T is the second adaptive stage, and R is robust fixed. H4 combines the frozen historical controller at reset with classical identification during support. L and F denote historical adaptive and fixed programs used for the Spin variance estimate. Changed states and actions compare support one with support two. Memory bytes count the numeric payload. An action time includes policy computation, excluding simulator and communication. Mean update time counts only the end-of-support operation. An update can also do work during control. Latencies from this pilot are machine-dependent.

[Discovery accounting](../tables/x24_discovery.csv) covers the ten new programs. Each adaptive or robust attempt received its own five minutes, with a separate first stage for T. M inherited the cost of an earlier motor discovery. No inference price is inferred from elapsed time. Different session-specific methods cannot yet support a population-level comparison. Additional independent sessions remain necessary.

## Prospective stationary comparison

The first two waves constitute development evidence. Keep those discoveries and every subsequent attempt. Freeze the independent cohort only after all submissions close. No test feedback enters synthesis.

| Discovery role | Sessions per task | Incremental budget | Other cost |
|---|---:|---:|---|
| S, simultaneous discovery | 5 | 5 minutes | None inherited |
| M, module on historical motor | 5 | 5 minutes | Historical motor discovery |
| N, nominal motor | 5 | 5 minutes | None inherited |
| T, module on its linked N | 5 | 5 minutes | Five-minute nominal stage |
| R, robust fixed control | 5 | 5 minutes | None inherited |

Every stage gets two CPU cores and a limit of two million commands on Spin or 100,000 on tongs. The historical controller, a classical calibration on it and a parameter-aware correction are separate controls. On Spin retain the original and strengthened classical probes with the strengthened probe as the principal classical comparison. Include both cold and warm performance of each adapter. A module may repair motor behavior even if memory does nothing.

Use **256 independent Spin devices with three starts each** and **128 tongs devices with two starts each**. Hidden settings are constant on a device. Spin has two independent offsets uniform in ±.35 rad and tongs one shared command offset uniform in ±.15 rad. Nominal starts, shifted starts and supports are separate. Draw new starts after freezing. Use a separate trajectory of ten supports per device. Budgets 0, 1, 2, 5 and 10 share the same fresh readout starts across conditions. Charge 500 Spin or 350 tongs actions for every support. The outcome is official reward fraction on Spin and official success by 1,000 actions on tongs. Pair devices before evaluation for memory exchange. Illegal actions count as failed trials. A missing or unusable submission counts as a failed discovery. A hardware interruption reuses the identical locked draws.

In the initial pilots the largest paired-block standard deviations of gains over reset were .096 and .250, respectively. The new sizes aim for conditional 95% half-widths near .017 and .061. The corresponding planning values for swap are .051 and .106. The pilots were small and neither calculation captures variability between programs.

**Primary contrasts.** The motor family consists of M minus S on nominal starts in each task. Require a point advantage over .05 and a two-sided 97.5% interval above zero. The ten-support family consists of S, M and T crossed with two tasks and three comparisons with reset, swapped and R. Use Bonferroni intervals at 1 − .05/18 confidence. A practical adaptation claim requires all three advantages over .05 and positive lower bounds. A new transfer screen requires both matched versus reset and matched versus swapped above .05 with both adjusted lower bounds positive. The fixed comparison remains visible. For continued updating use retained minus frozen-one for the same six task and role combinations with a threshold of .01 and confidence 1 − .05/6.

Use 50,000 bootstrap draws resampling whole device pairs and independent discoveries within role. Keep N linked with T, repeat measurements together, historical programs fixed and device resamples common across methods. Report conditional device-only uncertainty, individual attempts, directional harms and task failures. With only five searches per role even these adjusted intervals may have poor coverage. No stopping on accuracy. No extrapolation to other coding models. The unresolved question is how often an apparent modular advantage comes entirely from higher starting competence.

## The two-support tongs gain did not repeat

The first standalone discovery improved from 8/12 to 10/12 on a second support in the opening pilot. Would a more accurate estimate reliably produce better contact? X17D tested **both** first-wave and second-wave standalone discoveries on a separate development panel of 24 new devices, two fresh readout starts each and ten supports. Use of a common start across interventions is essential for identifying reversals. Each controller obtained its state from observations. Only the evaluator compared it with hidden truth.

![Paired calibration error and tongs success across support budgets](../figures/x24_calibration.png)

| Program | Cold | One | Two | Five | Ten | Peer after two | Two minus one [95%] |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | 23 | 28 | 22 | 28 | 27 | 24 | −.125 [−.188, −.063] |
| 2 | 12 | 10 | 8 | 10 | 8 | 6 | −.042 [−.125, .042] |

Every count is out of 48. Intervals are descriptive, from 10,000 paired resamples of 12 device pairs. Two programs cannot determine the reliability of discovery. Program 1 reduced mean absolute offset error from 1.179 to .497 milliradians after the second support. Seventeen of 24 estimates improved. Yet one start changed from failure to success and seven changed in the other direction. Program 2 improved from 2.014 to 1.905 milliradians, with three gains and five losses. One more supporting episode changed both policies' actions. It did not reliably improve the task.

### How small a change can matter?

Starting with the actual state after one support, we separately added and subtracted a small constant without accessing hidden truth. At just one microradian, Program 1 flipped the outcome in 11.5% of paired direction and start combinations [7.3%, 15.6%]. Program 2 flipped 12.5% [8.3%, 16.7%]. Both rates are averages over the two directions with all dependencies retained. At two milliradians the corresponding rates were 19.8% and 22.9%. The signed effects of real second updates relative to the average two-milliradian perturbation were −.073 [−.188, .042] and −.042 [−.135, .052]. These intervals overlap zero. The diagnostic does not establish that actual updates and random perturbations are equivalent.

In one failed reversal a change of about .045 milliradians led to a hinge difference over .02 radians around action 93. Both runs lifted the object. Only one completed the third pinch. A different pair reversed favorably after a .162-milliradian change. Physical sensitivity can mask the direction of a small informational improvement. It is still possible that implementation or simulator precision contributes.

All 42 identity replays matched including the selected reversals. Exchanging the later part of the two action sequences was inconclusive. Some original episodes terminated early. Holding the last command to finish a hybrid trial contributed 7 and 10 successful padded trials in the two exchange directions for Program 1. The table flags them explicitly. There is no attribution of failure to one action phase from this test.

The run used 1,866 episodes, 1,194,996 commands, 9,032 CPU seconds and 13,312 reserved core seconds. Aggregation added .53 CPU seconds. No paid service or GPU. The next audit runs the same open development cases on another allocation and varies the precision of actuator commands. For review, how much robustness to command discretization is necessary before calling a small success gain transferable information?

[All scores and milestones](../tables/x24_tongs_stability.csv) · [Estimator accuracy](../tables/x24_tongs_accuracy.csv) · [Signed and unsigned changes](../tables/x24_tongs_jitter.csv)

## Precision audit, X22D

Does the apparent sensitivity come from inconsistent replay? On a separate allocation we re-executed the **same open development cases**, using a new evaluation loop. All **384 of 384** unaltered runs reproduced the complete command digest, termination step and outcome. These included one and two supports and both signs of the smallest perturbation for every program and start. The audit independently counted hinge crossings and the subsequent hold. Replay repeatability appears strong on this setup. This is not a new sample of devices.

Next we rounded the sixteen requested finger angles to a 0.0001-radian grid in the evaluator, before the hidden actuator error. The wrist pose was unchanged. This diagnostic changes the plant interface. We compared the two signs of a one-microradian state perturbation with the unperturbed state under each interface. Each row has two signs on 48 starts.

| Program | Command interface | Distinct command sequences | Changed outcomes [95%] |
|---|---|---:|---:|
| 1 | Standard | 96/96 | 11/96, 11.5% [7.3%, 15.6%] |
| 1 | Rounded | 16/96 | 2/96, 2.1% [0%, 5.2%] |
| 2 | Standard | 96/96 | 12/96, 12.5% [8.3%, 16.7%] |
| 2 | Rounded | 2/96 | 0/96, 0% [0%, 0%] |

The intervals keep all starts and both signs together within 12 paired-device blocks. The degenerate empirical bootstrap for zero flips gives no population guarantee. Rounding **itself** changed 12/48 and 8/48 outcomes when applied to each program's original one-support state. The rates were 25.0% [16.7%, 33.3%] and 16.7% [8.3%, 25.0%]. Rounding suppressed many input differences, but also changed the reference behavior. No hardware conclusion follows. The [literature note](literature_review.md) distinguishes contact sensitivity from reproducibility.

The audit consumed 672 rollouts, 510,875 commands, 1,973.3 CPU seconds and 2,618 reserved core seconds. Additional paid API and GPU use were zero. A key review question is whether success effects survive realistic, individually specified sensor and actuator precision. A new hardware-informed distribution would require evidence about the device before testing. Keep the original benchmark intact.

[Replay checks](../tables/x24_precision.csv) · [Perturbation sensitivity](../tables/x24_precision_events.csv) · [Direct cost of rounding](../tables/x24_precision_change.csv)

## Tongs failure at opposite ends of the table range

Does weak nominal competence arise from tuning to one height? We froze the first two independent standalone and nominal discoveries, along with D4. At each of 24 new development locations we applied the official reset at three controlled table rises and at the naturally drawn height. Object and table moved together. The controller received only its ordinary observations. We measured the official task outcome and physical milestones, pairing by location. These are exploratory pointwise 95% location bootstrap intervals for fixed controllers.

![Pinch completion, lift and success by table height](../figures/x24_failure_modes.png)

The second nominal discovery achieved 17/24 at the middle height and 0/24 at either end. Its middle advantage over the average extreme was .708 [.542, .875]. At 5 mm it completed three pinches 16 times, yet never lifted. At 45 mm it lifted 23 times but never completed three pinches. The historical D4 achieved 21/24, 22/24 and 24/24. Its middle advantage was −.021 [−.146, .083]. A zero-width empirical interval at a floor or ceiling reflects a constant sample, with substantial uncertainty remaining about the population rate.

Wrist position at action 126 responded to table height with a slope of .870 [.833, .902] for D4 and .904 [.862, .945] for standalone discovery two. The latter succeeded only 5, 11 and 3 times. A single wrist measurement does not identify a competent strategy. The next diagnostic should separate grasp timing from surface tracking across independent programs. Review whether phase alignment is needed before comparing common-clock kinematics.

[All 20 cells](../tables/x24_height_grid.csv) · [Paired differences and wrist response](../tables/x24_height_response.csv). The 480 development episodes required 334,448 commands, 1,288 CPU seconds and 1,452 allocated core-seconds. No GPU allocation or paid API calls.

## When live observations substitute for retained information

The first long standalone tongs discovery succeeded even with a peer's record on a small development check. Is that because the offset is harmless, or because the program can reacquire a useful estimate while working? We inspected the frozen program's dependence on observations and tested this explanation on 24 fresh development devices, paired at random. Each had one normal 350-action support and two fresh 1,000-action tests. We intervened only on the observations during those readouts. Simulator physics, initial positions and the official score remained identical across conditions.

![Live measurements and retained calibration can substitute for one another](../figures/x24_reacquisition.png)

**Observed substitution.** With ordinary observations all 48 readouts succeeded after retention, reset or swapping. Suppressing selected joint readings for the entire readout reduced success to 16/48 with reset and 13/48 with swapping. Correct memory maintained 48/48. The change in the retention advantage was +.667 [.500, .833] relative to intact sensing. Under the same intervention retention beat swapping by .729 [.521, .917]. Suppressing unrelated readings preserved all 144 corresponding action sequences exactly.

**Timing of recovery.** Exposing the selected readings only in the first 13 observations restored 48/48 in each arm. Exposing them only later gave 34/48 with reset or swap, versus 48/48 when retaining the device estimate. The retention advantage was .292 [.167, .417]. The compensation error of the reset arm averaged .079 radians at startup and .0012 by action 13 with full sensing. When the readings arrived late, the average error fell below .001 by action 65, yet 14 starts still failed. In a representative failure the object crossed the lift threshold but never completed even the first qualifying pinch. The paired intact episode completed all three closures before the lift. A late correction can come after a missed opportunity.

**Limits.** Intervals are pointwise 95% paired bootstraps over 12 independent device pairs, conditional on this discovery. There is no population certainty at a sample ceiling. This deliberate sensor intervention tests a mechanism suggested by the inspected policy. It establishes neither naturally occurring dropout rates nor continued learning after the first episode. Subsequent tests should assess independent discoveries using a policy-independent interruption schedule. A scientific review should consider whether the likely reliability of current measurements makes stored information valuable enough to justify support costs.

[All 15 cells and milestones](../tables/x24_reacquisition.csv) · [Contrasts and interactions](../tables/x24_reacquisition_effects.csv). The 744 episodes used 262,604 commands, 754 CPU seconds and 912 allocated core-seconds. There was no GPU allocation or paid API call. Inference cost remains unknown.

**Eligibility correction before the independent draw.** Reconstructed interaction counts changed the eligible incumbent for one fixed Spin search. The stationary comparison will use the latest submission that met both limits. All previous programs and study results remain archived. [Counter evidence](economic_analysis.md)

## Whole-packet lag challenges the substitution result

The selected-channel result could reflect the diagnostic mask itself. To test that objection we delayed the complete packet of 16 finger readings while leaving the wrist observation current. Each trial used the true initial packet when history was unavailable. We froze both initial long tongs discoveries, two fixed discoveries and D4 before drawing eight new development devices in four pairs. Each device supplied two fresh readouts with the same physical parameters, starts and intact support across memory assignments. Scores use official success within 1,000 actions. All 44 zero-delay checks reproduced task events and actions.

| Program and state | Intact | 20 ms | 40 ms | 100 ms | 240 ms | Startup hold | Slower updates |
|---|---:|---:|---:|---:|---:|---:|---:|
| Standalone retained | 16 | 16 | 7 | 4 | 1 | 16 | 16 |
| Standalone reset | 16 | 16 | 7 | 4 | 1 | 10 | 16 |
| Standalone exchanged | 16 | 16 | 5 | 3 | 1 | 13 | 16 |
| Module retained | 16 | 16 | 16 | 16 | 16 | 16 | 16 |
| Module reset | 16 | 16 | 16 | 16 | 16 | 16 | 16 |
| Module exchanged | 6 | 6 | 5 | 5 | 5 | 6 | 6 |
| Classical identification | 15 | 16 | 16 | 15 | 13 | 15 | 16 |
| Known offset | 16 | 16 | 16 | 15 | 13 | 16 | 16 |
| D4 alone | 2 | 2 | 3 | 1 | 0 | 2 | 2 |
| Fixed discovery one | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Fixed discovery two | 7 | 8 | 7 | 6 | 4 | 7 | 8 |

Each cell counts successes out of 16. Startup hold repeats the initial packet for 13 actions and then restores current measurements. Slower updates deliver a fresh packet every 100 ms with no fixed lag. The first four delays are sustained throughout the readout. Longer delays are deliberate stress conditions. All times refer to the simulator's 20 ms command period.

**What survived the change of intervention.** With the startup hold, the retention advantage for the standalone program was .375 [0, .750]. Its advantage over exchange was .188 [0, .375]. Under sustained delays, retention and reset had identical aggregate success in every cell. Both lost over half of their successes by 40 ms. The module remained at the ceiling with both retention and reset. These results narrow the interpretation. A stored record may bridge a gap at startup, while delayed feedback can impair subsequent manipulation even with a correct estimate. Four independent pairs give little precision. Equal totals can hide individual reversals. Neither effect establishes post-deployment updating beyond the first episode.

**Next test and scientific review.** A defensible replication would distinguish early packet loss from ongoing delay using new discoveries and paired starts. How often do such outages occur, and should the practical question be robustness to missing information rather than benefit under continuous sensing? The study used 1,300 episodes, 694,182 commands, 2,010 CPU seconds and 2,500 allocated core-seconds. No GPU allocation or new paid service. [Every cell and milestone](../tables/x24_packet_timing.csv) · [Paired effects and uncertainty](../tables/x24_packet_effects.csv)

## Stationary main comparison sealed

All 50 five-minute attempts yielded eligible programs. We independently verified the 20 inherited motor links, eligibility times and the previous correction to the first fixed Spin program. No chosen version was marked while a simulator request was still running. The 50 attempts consumed 51,379,826 commands after correction, of which 47,965,132 had been completed at the corresponding selected submissions. Totals include work after the last mark. Seven simulator requests failed during the searches. In the 18 stationary sessions using the revised meter, every local worker file was re-counted. We could also cross-check a duplicate final receipt for 226 of 352 workers. Some multiprocessing workers do not run the normal exit handler.

We sealed both studies and submitted evaluation and independent recomputation together. The independent draws follow source and analysis commitments. Each digest prefix below identifies a private record for future reproducibility checks. No program or device identifier can be recovered from the table.

| Study | Unseen devices | Readout starts per condition | Source and design commitment | Draw commitment |
|---|---:|---:|---|---|
| Spin | 256 | 3 | 01726a93c157645b | 6ede9436f50555fd |
| Tongs | 128 | 2 | c060a6a94b5992bd | 8e57f83da61b4f00 |

Sessions cross two tasks and five contracts, five per cell. Each paired two-stage method consumes two linked searches. There are no 50 independent repetitions of any single method. Each task remains blinded until it completes both checks. We will report nominal competence first, then outcomes with matching, reset, frozen and exchanged memory and the robust and classical alternatives. [Conditional transfer rule](transfer_followup.md)

[Eligibility, failed requests and counts at selection for all 50 attempts](../tables/x24_eligibility.csv). The original first fixed Spin search was the only total above its ceiling. The eligible archived version is used in this study.

## Independent Spin result · X19A

**All 15 adaptive programs made a one-time calibration. None changed its stored state again on any of 256 devices.** A bad record caused a much larger loss than the gain from keeping the correct record. The strongest average held-out score came from adding a module to a historical motor. Most of that performance was already available on a cold start.

We evaluated all five attempts in each contract on the same 256 new devices with three fresh readouts per condition, ten separate 500-action supports per learner and no updates from evaluation. Score is the fraction of 1,000 actions meeting the official velocity criterion. Starts were matched over interventions, and devices were paired before exchanging records. No success labels were supplied. All fresh outcomes are averaged over the five searches without selecting a winner. One historical motor and its classical controls are individual references.

| Discovery contract or control | Nominal | Shifted, reset | Retain 10 | Freeze at 1 | Exchange at 10 |
|---|---:|---:|---:|---:|---:|
| From scratch (S) | .9011 | .8987 | .9248 | .9248 | .2097 |
| Historical motor plus module (M) | .9398 | .9392 | .9461 | .9461 | .1719 |
| New nominal motor (N) | .9279 | .2445 | | | |
| Same new motor plus a second search (T) | .9297 | .9294 | .9404 | .9404 | .2210 |
| Robust fixed feedback (R) | .9103 | .9077 | | | |
| Historical motor (H) | .9269 | .1520 | | | |
| Classical endpoint probe on H | .9269 | .1520 | .9265 | .9273 | .1360 |
| Classical symmetric probe on H | .9269 | .1520 | .7948 | .8701 | .1476 |

Informed correction on H scored .9268. This is one corrected motor, so it is possible for a different control law to outperform it. The modular versus standalone nominal difference was +.0388 [.0007, .0860] after adjusting for two tasks. This fell below the prespecified .05 practical threshold. All five standalone programs reached the .80 nominal competence criterion. The motors in T are paired with N. Adding their second-stage modules improved shifted cold performance by .685 [.642, .725] while changing nominal performance by just .002 [−.004, .009]. Adding modules to H improved its shifted cold performance by .787 [.756, .817]. These two conditional comparisons are descriptive. A program can solve most of the offset problem before it has any cross-episode record.

![Correct versus exchanged memory decomposed into a reward gain and a mismatch cost](../figures/x24_stationary_spin.png)

| After ten supports | Matched minus reset | Matched minus exchange | Matched minus robust fixed | Matched minus frozen at one |
|---|---:|---:|---:|---:|
| S | +.0260 [.0060, .0580] | +.7150 [.5566, .8182] | +.0170 [−.0310, .0635] | .0000 [.0000, .0000] |
| M | +.0069 [−.0053, .0144] | +.7742 [.6931, .8405] | +.0384 [.0020, .0726] | .0000 [.0000, .0000] |
| T | +.0110 [.0040, .0207] | +.7194 [.6220, .7996] | +.0327 [−.0266, .0784] | .0000 [.0000, .0000] |

The first three columns use two-sided Bonferroni intervals across 18 tests. The last uses a separate family of six. We crossed 50,000 resamples of the 128 device pairs and five independent searches per contract, preserving N and T links. These are bootstrap intervals with limited resolution for variation across discoveries. The zero-width intervals describe invariance in the observed programs. They do not bound the chance that a new program would update.

Every one of 3,840 program–device histories changed at the first support. None of the 34,560 subsequent state transitions changed the record. Every one of 11,520 matched final action sequences differed from both reset and exchange, and none differed from freezing at one. This directly distinguishes reuse from continued revision. In the standalone group, the .7150 exchange gap consists of a .0260 gain over reset plus .6890 damage from a wrong record. In the three groups the reset benefit accounted for only 3.6%, 0.9% and 1.5% of the respective gaps. Those are ratios of group means.

**Variation and harms.** Standalone gains over reset ranged from .0060 to .0645. One modular program lost .0069 on average, declining on 54.7% of devices. Averaging within each contract before comparing devices, matched memory lost to reset on 10.2% of devices for S, 27.3% for M and 13.3% for T. No group met the .05 rule for advancement to transfer. We will not open a Turn holdout for this series. The next question is whether discovery under changing conditions produces revisions that help relative to both a frozen first estimate and a fresh calibration.

**Audit and resources.** A second implementation verified all 13 primary estimates, accounting for 121,883 physical simulations, 100,123,000 actions and 160,512 cached uses. No invalid rollout was recorded. Evaluation, summaries, verification, history checks and workload analysis together used 4,641 CPU seconds and 4,970 allocated core-seconds. No GPU or extra paid calls. Discovery and inherited costs are separate. [Economic sensitivity](economic_analysis.md) · [Source gate](transfer_followup.md)

[All contrasts](../tables/x24_main_a_contrasts.csv) · [Individual searches](../tables/x24_main_a_programs.csv) · [Curves including area](../tables/x24_main_a_curves.csv) · [Action and state changes](../tables/x24_main_a_changes.csv) · [Full history audit](../tables/x24_main_a_histories.csv) · [Support outcomes](../tables/x24_main_a_exposure.csv) · [Recovery relative to H](../tables/x24_main_a_recovery.csv) · [Size and latency](../tables/x24_main_a_resources.csv)

## Tongs on 128 previously unseen devices

**Does a strong motor make its learned memory useful?** The five modules on D4 were highly competent. Their success was already 90.86% after a reset. Ten supports changed it by −0.16 percentage points. The gap to an exchanged record exceeded 70 points.

![Tongs success with reset, retained and exchanged records](../figures/x24_stationary_tongs.png)

**Design.** We retained all 25 five-minute searches. Each had two CPU cores and a limit of 100,000 commands. M inherits D4. The two-stage T arm inherits the corresponding independently frozen N motor, giving that path twice the time of S. The underlying motor is immutable within each module. No initial solution was supplied to S, N or the robust fixed family R. Discovery budgets are incremental. Historical D4 development is an additional cost.

The hidden shift is a common hand setpoint error uniformly drawn within ±.15 rad, a deliberately broad stationary stress test. For each of 128 devices we paired two fresh starts over methods and support counts. Support episodes allowed 350 commands. Separate readouts from cloned records allowed up to 1,000 commands to complete the official third pinch, lift and hold. No readout updated memory. Policies received observations without scores or true parameters. All 13 planned contrasts were independently recomputed with zero difference. Checks covered 48,634 executed episodes and 27,697,620 commands, including 26 replay checks.

| Contract | Nominal | Shifted reset | After 1 | After 10 | Exchanged at 10 |
|---|---:|---:|---:|---:|---:|
| S, from scratch | .2625 | .2703 | .2672 | .2703 | .2414 |
| M, D4 module | .9383 | .9086 | .9070 | .9070 | .1977 |
| N, new nominal motor | .1617 | .1234 | | | |
| T, second stage | .2313 | .2219 | .2313 | .2313 | .1359 |
| R, robust fixed | .2844 | .2820 | | | |
| Historical D4 | .9336 | .2227 | | | |
| Classical with D4 | .9336 | .2227 | .8555 | .8555 | .2148 |

M exceeded S by .6758 [.5094, .8422] on nominal physics, passing the motor threshold with the planned 97.5% interval. All five modules cleared .50 nominal success. One S and one R cleared it, as did zero N and zero T. The linked second stage changed nominal success relative to N by +.0695 [−.0148, .1359] and shifted reset success by +.0984 [.0297, .1594], both descriptive 95% intervals. This establishes an advantage of the inherited package under this budget. Its historical search cost and strong starting skill prevent attributing that advantage to modular design alone.

| Retained at ten supports minus comparator | Reset | Exchange | Robust fixed | Frozen at one |
|---|---:|---:|---:|---:|
| S | .000 [−.062, .065] | .029 [−.043, .122] | −.012 [−.398, .355] | .003 [−.044, .055] |
| M | −.002 [−.017, .012] | .709 [.574, .826] | .625 [.327, .886] | .000 [.000, .000] |
| T | .009 [−.047, .081] | .095 [.025, .174] | −.051 [−.368, .238] | .000 [.000, .000] |

Intervals use 50,000 crossed draws of searches and 64 whole device pairs, preserving starts, support histories and linked stages. The first three columns use 99.722% intervals across 18 planned contrasts. The last uses 99.167% across six tests. Five searches give limited information on tail probabilities. No role passed all deployment comparisons. At the device level, retention reduced mean success relative to reset for 35.2% of S, 3.1% of M and 26.6% of T devices. Ties are common with two starts.

**What actually changed?** For M, the retained gain plus damage from exchanging records is −.00156 + .71094 = .70938. A bad record largely disabled an otherwise capable program. All M and T paths changed their actions relative to reset. None changed their record again after one support. Four S programs changed records at every later transition, but only three changed the resulting actions relative to a one-support record. None of the families established a benefit from continued updating. This device test assesses a stationary error.

**Where failure starts.** Across 1,280 nominal program-start combinations per role, 1,056 S trials achieved lift height but only 375 reached the third pinch and 336 completed the task. The corresponding M counts were 1,237, 1,226 and 1,201. Height can be reached before completing the pinches. Counting lifts alone would have substantially overstated competence. The paired device design, rather than these pooled counts, determines uncertainty.

**An unexpected comparison.** Parameter-aware bounded subtraction on D4 reached .8320 [.7813, .8828]. M exceeded it by .0750 [.0367, .1180] and classical calibration by .0516 [.0141, .0922], descriptive 95% intervals. The informed control only corrects commands within joint limits. A module can also alter motion and interpretation of observations. An equal-information intervention on new development devices will check whether the bottleneck is saturation, changed motor behavior or uncertainty in calibration. Can a simpler correction close the gap while leaving D4 unchanged?

**Cost.** The searches used 1,324,816 measured commands in 7,449 resets with two failed requests. Evaluation used 86,820 CPU seconds and 90,208 allocated core-seconds. Statistical, independent and accounting checks added 12.4 CPU seconds. No GPU or newly purchased API service was used. Model inference prices and per-session tokens are unknown. See [deployment accounting](economic_analysis.md).

[Curves](../tables/x24_main_d_curves.csv) · [Adjusted comparisons](../tables/x24_main_d_contrasts.csv) · [All programs](../tables/x24_main_d_programs.csv) · [Actions and memory](../tables/x24_main_d_histories.csv) · [Milestones](../tables/x24_main_d_milestones.csv) · [Resources](../tables/x24_main_d_resources.csv) · [Exposure](../tables/x24_main_d_exposure.csv) · [Changes](../tables/x24_main_d_changes.csv) · [Recovery](../tables/x24_main_d_recovery.csv)

## Why did a controller with known parameters leave room for improvement?

**Hypothesis.** Subtracting a common setpoint error from a desired position only works if the corrected command is feasible. The earlier tongs trial suggested that a calibration module may recover some of the remaining loss by altering movement. We asked which joints limit the reference. This exploratory follow-up uses entirely new development draws.

![Thumb and other finger offset interventions](../figures/x24_thumb.png)

**Design.** Draw 32 independent offset magnitudes uniformly up to .15 rad, pair both signs and use the same two new readout starts per magnitude. This produces 128 signed trials but only 32 independent clusters and 64 distinct readout starts. D4 uses bounded subtraction with the true offset. Independently restore the thumb or the other fingers by eliminating bias from those joints in the simulator and updating the evaluator correction accordingly. For a desired command $u$, feasible projection $P$ and bias $b$, the delivered target under simple correction is $P(P(u-b)+b)$. It can differ from $u$ even when $b$ is known exactly.

| Intervention | Positive | Negative | Both |
|---|---:|---:|---:|
| Nominal D4 | .922 | .922 | .922 |
| Untreated D4 | .188 | .094 | .141 |
| Parameter-aware D4 | .797 | .938 | .867 |
| Remove physical thumb bias | .953 | .922 | .938 |
| Remove bias from the other fingers | .797 | .953 | .875 |
| D4 with each module's estimated correction | .813 | .941 | .877 |
| Five actual modules on D4 | .859 | .959 | .909 |
| Replace vertical commands only | .838 | .944 | .891 |

The modules received observations and one 350-action support. Physical interventions were confined to reference trials. The last row replays the module's vertical motion while keeping D4's other commands with the same estimated offset. We used 20,000 paired magnitude resamples preserving sign, trial and all five modules. Uncertainty conditions on these modules. Intervals are descriptive.

**Location of the loss.** With positive bias, removing only the thumb error added .156 [.063, .266]. Removing the other twelve errors changed success by .000 [.000, .000] on these starts. With negative bias the effects were −.016 [−.063, .031] and +.016 [−.031, .063]. A zero sample interval reflects identical observed results. It cannot exclude effects on other devices.

**Trajectory evidence.** With positive bias the mean contact signal arrived 5.2 commands later with simple correction than with restored thumb authority. Both arms lifted the object on 63 of 64 starts. The third pinch count rose from 52 to 62. In one matched failure the signal arrived six actions later, the wrist was about 9 mm lower at the end of the approach and the final pinch never occurred. The restored condition completed it. These observations implicate a constraint that affects the contact signal. Later closing mechanics could also contribute. The next intervention restores authority selectively before or after closure begins.

**Limits of the explanation.** Averaged over signs, modules beat known correction by .042 [−.008, .097]. This smaller follow-up did not independently establish the earlier difference. Substitution of the estimated offset alone gained .009 [−.006, .028]. Replaying vertical motion added .014 [−.031, .067] over using only the estimate and left a gap of .019 [.006, .034] to the original module. Only 30 of 640 vertical substitutions reproduced every command exactly, and 22 changed final success. When a counterfactual outlasted its recorded trajectory we repeated the final vertical command, needed in 119 cases. Other motion differences and numerical precision can both affect contact.

**Audit and costs.** We checked all 2,880 episodes, 981,754 commands and 160 stored trajectory segments. Main evaluation and analysis took 3,177 CPU seconds and 4,022 allocated core-seconds. A four-magnitude pilot took 1,141 CPU seconds and 168,241 commands. An initial pilot submission was cancelled before allocation to correct a vector comparison in the experimental wrapper. No new model calls or GPU. Can observation-only calibration compensate for the lost contact signal without changing physical authority?

[Success and milestones](../tables/x24_reach_arms.csv) · [Paired interventions](../tables/x24_reach_effects.csv)

## Does the tongs failure begin before closing?

The previous intervention restored the thumb throughout the trial. If the damage is done on approach, restoring authority only before closing should recover much of the observed loss. A second hypothesis was that a deployable module could obtain a similar benefit by correcting the reading that guides the approach. We tested both on 48 new development magnitudes drawn uniformly between 0 and .15 rad, each with both signs and two paired starts. The outcome was official success by 1,000 commands. Intervals below are exploratory pointwise 95% intervals from 20,000 resamples of magnitudes, preserving signs, starts and intervention pairs.

The first four rows use the true offset for bounded command correction. In three conditions the simulator also removed the offset at four thumb joints for part or all of the trial. We defined the boundary as the start of closing after the first 128 commands. In the other rows all physical offsets remained. The motor itself stayed frozen.

| Intervention on 96 positive starts | Success | Third pinch | Lift |
|---|---:|---:|---:|
| Bounded command correction | 80 | 82 | 94 |
| Restore thumb before closing | 89 | 92 | 92 |
| Restore thumb from closing onward | 82 | 83 | 94 |
| Restore thumb throughout | 88 | 91 | 93 |
| Observation-only calibration | 78 | 81 | 94 |
| Calibration plus adjusted reading | 80 | 86 | 85 |
| Reverse the reading adjustment | 69 | 70 | 96 |
| Adjust reading with perfect knowledge | 80 | 87 | 85 |

![Success and component events on tongs](../figures/x24_phase.png)

**Physical restoration.** With positive shifts, the early intervention gained 9.4 percentage points [1.0, 18.8]. The late intervention gained 2.1 [−3.1, 8.3] and the full intervention gained 8.3 [1.0, 16.7]. Restoring authority before closing rescued 13 failures and lost four successes. Of 13 starts that lifted without reaching the third pinch at baseline, 11 succeeded with early restoration. Negative shifts gave −2.1 [−6.3, 2.1] for early and +3.1 [−1.0, 7.3] for late restoration. The pooled early effect was +3.6 [−1.0, 8.9]. These comparisons do not establish a unique critical period or a sign interaction.

**The implementable change fell short.** A separate 350-action observation-only calibration estimated the offset with mean absolute error .00153 rad. A researcher-designed transformation adjusted the perceived thumb position when clipping would leave a residual. On positive shifts this moved the approach signal earlier by 7.0 commands [5.2, 9.0]. It gained only 2.1 points of success [−8.3, 12.5] over calibration alone. The transformation rescued ten failures while breaking eight successes. Five additional third pinches coincided with nine fewer lifts in aggregate. Reversing the adjustment preserved lifting but produced 26 lifts without a third pinch. Giving the adjustment exact parameter knowledge left success at 80/96. On negative shifts the observation-only adjustment changed no success outcomes.

This is a failure of a specific observation transformation. Other feedback or motion changes could still help. An earlier signal alone is a poor design objective. We will cross early actuator restoration with replay of the vertical command path from the same start, separating physical contact changes from changes in commanded motion. Which mechanism should guide the next observation-only intervention?

**Verification and cost.** The main study used 96 calibration episodes plus 1,728 measurements, totaling 595,554 simulator commands. An independent reconstruction of the three-pinch and sustained-height criterion agreed throughout. All 192 baseline replays matched the original commands, and pre-switch prefixes agreed. A four-magnitude interface pilot used 44,295 commands. A pilot analysis dispatch failed before scoring and was corrected on those same outputs. All checks, the pilot and the main study used 2,019 CPU seconds and 2,671 allocated core-seconds. No GPU or additional paid API use. A hardware intervention cannot be credited to the executable program.

[Arm estimates](../tables/x24_thumb_arms.csv) · [Effects, declines and uncertainty](../tables/x24_thumb_effects.csv) · [Disjoint failure classes](../tables/x24_thumb_failures.csv) · [Paired transitions](../tables/x24_thumb_transitions.csv)

## Why does the early thumb intervention help?

A change in finger actuation also changes the trajectory chosen by the motor. We used a fresh development experiment to separate the two effects. In each of 64 independent blocks, we drew one bias magnitude uniformly between 0 and .15 rad and used both signs and two matched starts. On each start we recorded the vertical commands with normal bias and with thumb bias removed before closing. We then crossed the two trajectories with both physical conditions. The bounded correction knew the offset in every arm. All other commands matched the parent for that physical condition. We verified this at every step.

![Success in the crossed intervention](../figures/x24_wrist.png)

| Early physical restoration | Vertical path | Positive success | Negative success |
|---|---|---:|---:|
| No | Original | 101/128 | 121/128 |
| No | Restored | 119/128 | 119/128 |
| Yes | Original | 109/128 | 122/128 |
| Yes | Restored | 122/128 | 119/128 |

**On positive shifts**, replaying the restored trajectory alone rescued 20 failures and lost two successes, a gain of 14.1 points [7.0, 21.9]. Restoring physical thumb authority alone rescued ten and lost two, a gain of 6.3 points [0.8, 12.5]. Combining both gained 16.4 points [8.6, 25.0]. Their interaction was −3.9 [−9.4, 1.6] points. The two gains need not be additive. With replay alone, the maximum horizontal displacement fell by 3.92 mm on average [2.51, 5.43]. The third-pinch count rose from 101 to 120, yet the lift count fell from 125 to 124. On negative shifts replay alone changed success by −1.6 points [−4.7, 1.6]. All intervals are pointwise 95% intervals from 20,000 resamples of whole blocks.

**What this establishes.** A substantial part of the failure is recoverable by changing vertical motion on the original hardware. There is a separate mechanical contribution. The other simulation supplies a path that is unavailable at deployment. We cannot attribute its performance to a real student. In an exploratory breakdown, the replay gain was concentrated above +.09 rad, with typical increases in the commanded wrist height near 8 mm. We will test an observation-only rule on fresh starts, including same-episode calibration, a retained estimate, a peer estimate, uniform adjustments and a reversal. Does the record improve anything that cannot be identified during the approach?

**Audit and resource use.** A four-block pilot and the subsequent 64 blocks used 31,902 and 459,444 simulated commands. The latter included 1,536 physical trials and 14,692 additional controller calls to check or extend the terminal wrist targets after a successful stop. No physics ran after the stop. All 512 same-condition replays matched their original trajectories, and a second event counter matched the native score. We preserved detailed traces for every changed outcome. The pilot, study and checks used 1,594 CPU seconds and 2,154 allocated core-seconds. No GPU or additional paid API use. [Component outcomes](../tables/x24_path_arms.csv) · [Paired effects and harms](../tables/x24_path_effects.csv)

## Can the controller choose the motion without a second simulation?

**Origin.** We designed a small observation-only change after seeing the replay experiment and inspecting earlier autonomous modules. It uses the unmodified D4 motor, estimates the command offset during approach, and changes vertical movement when the estimate indicates a large positive offset. This is researcher-guided engineering. The policy executes with ordinary observations, no calibration labels or online model assistance.

**Development design.** We tested 32 new bias magnitudes in 16 independent pairs, both signs and two starts per magnitude and sign. Each exchanged estimate came from the paired device with the same sign. Each readout ran to official success or the 1,000-command limit. The policy could use its current observations or an estimate kept from a 350-action production episode. A separate classical calibration used a dedicated 350-action episode. We compared uniform changes of two sizes, the reversed change, the same five independent modules from reset, and parameter-aware variants.

![Current estimates, stored estimates and motion choice](../figures/x24_operational.png)

| Comparison, 128 matched starts | Successes | Difference in percentage points |
|---|---:|---:|
| Conditional motion versus plain calibration | 122 vs 111 | +8.6 [3.9, 13.3] |
| Versus a small uniform change | 122 vs 113 | +7.0 [1.6, 13.3] |
| Versus a larger uniform change | 122 vs 109 | +10.2 [3.9, 16.4] |
| Versus the reversed change | 122 vs 104 | +14.1 [6.3, 21.9] |
| Stored versus current measurement | 122 vs 122 | 0.0 [−2.3, 2.3] |
| Stored versus same-sign peer | 122 vs 37 | +66.4 [53.1, 78.9] |
| Dedicated calibration with versus without the change | 124 vs 113 | +8.6 [3.9, 13.3] |

Pointwise 95% intervals use 20,000 bootstrap draws of entire pairs. The conditional motion rescued 13 starts and spoiled two versus ordinary calibration. All of the net gain came from 22 large-positive starts, where success rose by .500 [.273, .786]. This small, deliberately targeted subgroup cannot characterize general robustness. The earlier five modules averaged .941 from reset. The guided rule differed from their recorded mean by +.013 [−.016, .036] conditional on those programs. We have no evidence of superiority over autonomous synthesis.

**Where did persistence help?** Saving the estimate rescued one start and cost one. The mean absolute error was .00038 rad for both current and retained measurements, compared with .05694 rad for a peer. A current estimate took advantage of a period before contact when sensing was already informative. An erroneous record was costly. The interval on the matched comparison is too wide to conclude equivalence within two points.

**Operational costs.** Plain and conditional current-start calibration averaged 331.3 and 264.9 actions to termination, counting every failure as 1,000. Mean policy latency was 25.6 microseconds per action for the latter. A single saved scalar used eight numerical bytes. The 350-action episode that produced it achieved success on 60 of 64 devices, while the dedicated hold produced none. The main development study used 2,048 non-writing readouts and 128 supports for 712,985 simulator commands. A separate four-magnitude pilot added 76,272 commands. The studies and checks used 2,632 CPU seconds, 3,608 allocated core-seconds, no GPU and no paid API call.

[All arms and latency](../tables/x24_operational_arms.csv) · [Paired effects and losses](../tables/x24_operational_effects.csv) · [Estimation errors](../tables/x24_operational_errors.csv) · [Support costs](../tables/x24_operational_support.csv)

### Planned independent motion comparison

A grid of eleven constant changes will be ranked on 64 different development devices. We will freeze the best by success, then total commands and change size. On 256 fresh devices in 128 same-sign pairs with four independent starts per device, test the conditional motion against plain calibration and the tuned constant. Also ask whether saved minus current success is practically negligible. For the two improvements require the lower endpoint of a 98.333% interval to exceed two percentage points. For the saved estimate require the whole interval within ±2 points with a second interval check and enough independent discordant pairs. The margin means one completion per 50 starts. This is an engineering judgment. Is that tolerance meaningful given the different calibration opportunities?

## Constant-motion baseline chosen independently

We evaluated eleven uniform vertical adjustments on 64 separate development devices with two starts each, holding calibration and the remaining motor constant. Two settings tied with 109 successes in 128 starts. The predeclared command tie-break chose the smaller adjustment, using 43,832 commands versus 43,839. Both improved on the unchanged baseline's 102 successes on these same development cases. The grid required 1,408 episodes, 532,624 commands and 1,585 CPU seconds with verification. The selected baseline is now fixed. Its score still needs independent evaluation. [Full development grid](../tables/x24_wrist_grid.csv)

## Locked test of current measurement versus retained calibration

On an eight-device integration pilot, each of the plain and globally tuned motions achieved 26 successes in 32 starts. Current and retained conditional motion each achieved 28. These four independent pairs suffice to check the interface only. The pilot used 177,135 simulation commands and 65,043 replay commands. We reconstructed every native success from post-action physics, checked the observation and action histories, repeated 180 episodes and reproduced all three contrasts with a separate counter.

**Prospective commitment.** The next draw contains 256 unseen devices in 128 independent pairs with four fresh starts per device. Pair members share a sign and have independently uniform offset magnitudes up to .15 rad. Each sign has 64 pairs. Fifteen conditions share the same frozen motor. Compare a conditional movement chosen from ordinary current observations against the plain and development-tuned global movements with identical early calibration. Also compare carrying a single estimate from 350 production actions with remeasuring it at the start of each job. Fresh readouts cannot write memory. Count dedicated calibration and productive calibration separately. Include the five autonomous modules, reverse movement, same-sign peer, dedicated classical calibration and informed references.

We will use 50,000 sign-stratified whole-pair bootstrap draws and three Bonferroni-adjusted two-sided 98.333% intervals. Both motion improvements must have lower limits above .02 to pass individually. For negligible saved benefit, require the bootstrap and paired stratified t intervals inside ±.02 and at least five pairs with nonzero net differences. Report both directions of outcome changes and exact bounds on any within-pair discordance separately. Discovery effort was unequal. These statements condition on fixed programs and the stationary offset law.

The SHA-256 commitments before independent sampling are **fc8696deb426576c** for the controller manifests and **7e43ade407b9c777** for the protocol, evaluator and analysis, shown as prefixes. No interim selection. A low discordance count can prevent an equivalence conclusion even with identical observed rates.

## Can a previous grasp tell us which controller to run?

**Motivation.** A current joint measurement can reveal a command offset before touching a tool. Contact friction may remain hidden until after the move has begun. We tested whether a preceding grasp could guide the next one. This is a researcher-designed choice among four frozen historical controllers. It uses a single earlier experience. No coding agent discovered this selector.

**Design.** We varied sliding friction on the interacting hand and tool surfaces at seven multipliers from 0.40 to 1.60, with equal weight. These include stress settings, with unknown frequency on real hardware. After a four-block pilot, each of 48 new blocks shared one calibration start and a different production start across all seven levels. Every motor ran on every production start. The native criterion requires three pinch cycles and a sustained lift. All five arms, including the support, received valid actions and made contact. A separate check verified the recorded extremes of 2,173,365 sampled active contact coefficients.

We held out whole blocks in four folds of twelve. The global choice and a privileged choice for each friction level used only the other 36 blocks. The sensor-based selector used 128 finger-angle readings from a 350-action D4 trial to compare performance on similar development examples. Training used the production outcomes of other blocks. Deployment got no task outcome, object state or coefficient. The early control had the same number of readings before contact, which were identical within every block across friction levels. The exchanged control averaged the choices made after each other friction level on the same support pose. Choosing an arm on a new start is evaluated by looking up that independently executed arm on that exact start. This measures a decision rule offline. It does not demonstrate a running closed-loop selector.

![Tongs success by contact friction](../figures/x24_contact.png)

| Choice on the next start | Success | Pointwise 95% interval | Mean commands |
|---|---:|---:|---:|
| One fixed motor, always D4 across folds | 72.9% | 66.4–76.8% | 436.3 |
| Friction supplied to selector | 85.1% | 78.0–89.6% | 359.3 |
| Early sensor readings | 72.9% | 66.4–76.8% | 436.3 |
| Readings during manipulation | 80.4% | 72.9–86.3% | 396.0 |
| Readings from a different friction level | 67.9% | 61.7–71.7% | 492.5 |

The sensor choice gained 7.44 percentage points [2.08, 13.69] over global and 12.50 [9.42, 16.32] over exchange. It hurt the mean versus global in 5 of 48 blocks. Supplying the actual level gained 12.20 points [5.65, 17.86] over global. Intervals refit the decisions for 5,000 whole-block bootstrap draws within folds. The seven levels are repeated measurements. These are exploratory comparisons, conditional on four motors and the specified grid.

**A single level drove the benefit.** At 0.40 the fixed controller completed 0 of 48, the informed choice 29 and the observation-based choice 28. D4 reached the third pinch on only one start and the lifting height on one. D1 reached them on 32 and 44 respectively. At nominal friction D4 succeeded on 45 of 48 and D1 on 29. Across the grid the observation-based choice raised the count from 245 to 270 of 336. Restricting the same choices to the other six levels gives three fewer completions out of 288. This last sensitivity check is post hoc and does not refit the selector. The zero observed D4 rate also makes a percentile interval at that level degenerate. It does not establish impossibility.

**Cost and next test.** The pilot and study used 988,029 simulation commands plus 51,598 verification commands, 3,634 CPU seconds and 3,903 allocated core-seconds. No GPU or new paid API. The independent calculation reproduced 1,344 choices and all 48 paired effects. A continuous distribution with the same endpoints places less probability near the lower edge than this grid. We will test that change without tuning to new outcomes. Does this contact regime justify paying for a measurement when starts are scarce?

[Motor outcomes](../tables/x24_contact_controllers.csv) · [All choices](../tables/x24_contact_selection.csv) · [Paired effects](../tables/x24_contact_effects.csv) · [Setup scenarios](economic_analysis.md)

The level numbers in the tables correspond in order to 0.40, 0.55, 0.70, 0.85, 1.00, 1.20 and 1.60. The retrospective best outcome on the actual scored start is unavailable to any controller.

## Independent tongs result on 256 unseen devices

**Keeping an earlier measurement and recalibrating on every start met the predeclared equivalence standard.** Their success rates were 937 and 934 in 1,024 starts. On those same starts, replacing the saved measurement with a same-sign peer record yielded only 418 successes. A large loss from substituting memory can coexist with a small benefit from retaining it.

![Independent tongs comparison with two-point margins](../figures/x24_wrist_test.png)

Results condition on the fixed motor, the frozen engineering rule and a stationary command-offset distribution. Each device contributed four matched production starts. The independent sampling unit was a pair of devices with the same bias sign, 64 pairs per sign. The 50,000 bootstrap draws resampled intact pairs within sign. The three prespecified tests used 98.333% two-sided intervals. Effects are percentage points.

| Paired comparison | Effect [adjusted interval] | Rescued / lost starts | Decision |
|---|---:|---:|---|
| Conditional movement minus plain calibration | +11.62 [8.30, 15.14] | 122 / 3 | Exceeded two points |
| Conditional minus tuned global movement | +3.42 [.78, 5.96] | 57 / 22 | Two-point margin unresolved |
| Saved value minus measuring again | +.29 [−.78, 1.37] | 11 / 8 | Equivalent within two points |

The second estimate was positive but its lower bound fell below the required margin. A global movement adjustment achieved 899 successes, compared with 815 for plain calibration. The conditional movement improved third-pinch completion by 11.82 points versus plain calibration and reduced lifting by .39 points. Its net gain over plain calibration was confined to positive offsets. The five independently discovered modules averaged 90.39% from reset, ranging from 86.82% to 93.16%. Their results in this bank are comparisons among fixed programs. We did not choose a new winner.

**What equivalence means here.** The second, stratified paired t interval for saving versus remeasuring was [−.80, 1.39] points. Eighteen of 128 pairs had a nonzero net difference, exceeding the minimum of five. Seven pairs lost net successes. At least one outcome differed in 12 of 64 positive and six of 64 negative pairs. One-sided 97.5% exact binomial upper bounds for those discordance probabilities were 30.5% and 19.3%. These describe any disagreement across eight starts in the pair. They do not bound the net benefit. Retention changed the action digest on every start. Net equivalence does not imply identical behavior or the absence of individual harm.

The saved-minus-peer contrast was +50.68 points [44.43, 56.74] in a secondary 95% interval. Remeasuring instead of using the peer accounted for 50.39 points of that difference. With the actual parameter supplied, the plain and conditional motions achieved 79.98% and 91.41%. Perfect knowledge alone did not match a better movement. A dedicated classical calibration with the conditional motion reached 91.80%. The predeclared decision concerns only the particular measured value and tolerance. Would the cost of eight lost successes outweigh the value of eleven rescues in a real application?

The study used 15,360 production readouts and 512 supports, 5,609,307 commands and 32,986 additional commands in 120 repeat runs. Both checks passed. The independent computation confirmed all three decisions, checked motion and state provenance and inspected 596 stored trajectories. The study and checks used 16,669 CPU seconds and 18,270 allocated core-seconds. No GPU or new paid API. [All arms](../tables/x24_wrist_arms.csv) · [Outcomes and intervals](../tables/x24_wrist_effects.csv) · [Milestones](../tables/x24_wrist_secondary.csv) · [Discordance](../tables/x24_wrist_discord.csv) · [Support cost](../tables/x24_wrist_support.csv)

## Locked transfer from a friction grid to continuous settings

**Question.** Does the preceding grasp improve work on fresh starts when the most extreme setting no longer has a point mass? A gain may be limited to deliberately slippery tools. We froze the lookup on the 336 development examples from the previous screen. The selector is an engineering comparator trained with development outcomes. It receives ordinary sensor readings at deployment. Its 710,388-byte reference library and a single retained motor choice are different storage costs. The two measurement times each use 128 finite joint readings. Independent measurements never share an online choice or an outcome.

**Prospective design.** Draw 64 independent blocks. Each has four new multipliers, one uniformly distributed within each of the four equal subintervals of [.40, 1.60], and a support start plus three distinct production starts. Share starts across the four multipliers in a block. This gives 256 new friction settings and 768 scored production starts per method, with 64 independent units. Each block preserves a matched support pose when a record comes from a different stratum. This stress distribution carries no claim of physical prevalence. None of the 16 pilot settings enter the test.

A 350-action support is charged whether or not it succeeds. A separate frozen process selects the next motor before any production trajectory for that setting. On each production start, run the measurement-based choice first and run every other motor from that same physical start. Repeat a prespecified subset independently to check all action and trajectory digests. Compare with a globally fixed choice, the early reading, and a donor averaged over the other three individually measured settings. The donor control deliberately crosses strata. Include a diagnostic using the closest known grid setting, all four historical controllers and a lower-range specialist. No actor sees the coefficient or the outcome. The informed assignment is external to those actors.

**Primary decision.** The later reading must beat global, donor and early choices by more than three percentage points each, with all three lower confidence limits positive. Use 50,000 whole-block bootstrap draws and two-sided 98.333% intervals. Include the exact distribution obtained by flipping entire block signs under a symmetry assumption. Report rescues, losses, frequency of worse blocks, sensitivity to lower-range prevalence, and calibration costs with productive or discarded support. No retuning on any independent outcome. This is a single measurement with a frozen motor bank. There is no discovery-level inference or repeated online updating in this experiment.

The four-block pilot used 208 episodes and reproduced all 48 selected production trajectories from fresh process starts. The late reading achieved 40 successes in 48 trials versus 37 with the global choice. Four blocks only test feasibility. We independently checked all 32 decision inputs, 192 motor readouts and three primary contrasts. Total pilot use was 139,642 commands including reruns, 907 CPU seconds and 1,260 allocated core-seconds. The SHA-256 commitments begin with **1058674dad86c121** for the selector and motor manifests and **597e8832283d79c1** for the protocol, simulator and analysis. No independent coefficient has been sampled at this commitment.

## Which physical event changed when the wrist adjustment helped?

We examined every success disagreement in the two specified contrasts from the locked 256-device tongs comparison. There were 1,024 paired starts. The same start can enter both contrasts. The simulator supplied milestone labels only to the evaluator. The retained traces use single precision. First differences are visible command indices starting at zero. They can follow smaller changes below that precision. The comparison describes the changed outcomes and cannot estimate mediation from the subset alone.

| Comparison | Successes gained | Successes lost | Median first changed action on gains / losses | Median first changed vertical action |
|---|---:|---:|---:|---:|
| Conditional wrist motion against plain calibration | 122 | 3 | 80 / 75 | 80 / 75 |
| Saved calibration against a new reading | 11 | 8 | 0 / 0 | 73 / 77 |

All **122 rescues** with conditional motion were failures to finish the third pinch despite raising the tool high enough. The fixed movement also succeeded on 87 of these starts. In the three losses, two reached neither milestone and one reached both without satisfying the joint hold. All 125 disagreements occurred on the side of the shift that activated the adjustment. The first hand reading changed one action after the first visible command difference at the respective medians.

Saving the calibration changed the action sequence on all 1,024 starts. Only **19** success labels changed. Seven pickups gained the missing pinch and four gained the missing lift. In the eight losses, two missed the pinch, five missed the lift and one failed to hold. This explains how widespread action dependence can coexist with a narrow population effect. The experiment does not establish that one particular finger or contact caused all rescues. The next mechanical check separates phases with scheduled changes in traction.

[All four discordance groups](../tables/x24_wrist_events.csv) · [Full-sample outcomes](../tables/x24_wrist_arms.csv) · [Simultaneous paired intervals](../tables/x24_wrist_effects.csv)

## Which part of the grasp needs traction?

We expected loss of traction to prevent lifting an already closed tool. A competing explanation was that it disrupts the earlier pinch sequence. In 48 new development starts we crossed nominal and low sliding friction in three periods, on two unmodified historical controllers. Each motor ran all eight combinations and two single-surface controls. We used the official three pinches and 30-command elevated hold. The scheduled boundaries followed each controller's movements. The last period for D4 includes a final closing motion. The abrupt switches are evaluator interventions and cannot be triggered by a deployed policy.

![Paired friction interventions](../figures/x24_traction_phase.png)

**D4 needed traction during closure.** Restoring nominal traction only during the squeeze raised completions from 0/48 to 35/48. Restoring it only in the final phase yielded 0/48. With nominal traction throughout, 46/48 succeeded. Restoring traction during the squeeze reduced mean lateral displacement at the start of ascent from 57.6 to 37.7 mm, and increased mean completed pinches there from 1.19 to 1.94. Across the four matched settings of the other phases, the gain from restoring squeeze traction was 86.98 percentage points [79.69, 93.23]. The corresponding effects were 5.73 [2.60, 9.38] at approach and 7.81 [3.65, 11.98] in ascent. These intervals resample the 48 whole starts and are pointwise.

**D1 had a different failure pattern.** It finished 30/48 at low traction and 29/48 at nominal traction. Each average phase estimate was −.52 points. Even a roughly 50 mm change in lateral displacement during grasp formation produced little mean change in completions. Restoring a physical condition can help one motor far more than another.

**Checks and limitations.** Reducing only the tool coefficient left the mixed contact at its nominal value. Both motors reproduced every nominal action digest and outcome over 96 comparisons. The initial development pass stopped when success came earlier than a scheduled snapshot. The corrected pass reused 236 completed records unchanged, kept the terminal state for that snapshot and took no further actions. Ten D1 trajectories across the factorial arms ended by the later boundary. All 960 shared-prefix checks and four independent constant-setting replays passed. The four-start pilot had another 16 replays. Exact zero intervals at the observed floor cannot exclude rare successes elsewhere.

**Question for review.** Can feedback correct the closing movement on the first attempt, eliminating the need to store a choice? Compare that possibility with prior-grasp selection and a robust motor before assigning the gain to persistent learning.

[Every condition and milestone](../tables/x24_phase_controllers.csv) · [Paired effects](../tables/x24_phase_effects.csv)

## Independent contact test on 256 continuous settings

**The prior grasp did not pass the population criterion.** A seven-level development result motivated a fresh comparison across a continuous friction distribution. We froze the selector and sample plan publicly before creating 64 blocks. Each block contributed one uniform draw from each of four equal-width strata between .4 and 1.6. Within a block, all settings shared the same support pose and the same three distinct production starts. The 768 production comparisons therefore represent 64 independent units. The stress distribution has no known hardware prevalence.

One 350-action D4 grasp supplied joint readings to a supervised engineering selector trained on 336 earlier development examples. It chose one of four unchanged programs before any production outcome. Three subsequent starts reused the choice with no updates, outcomes or physical parameters. The exchange control averaged choices from the three other coefficients on the identical support pose. Earlier readings preceded contact and always selected the global motor. The informed reference had the true coefficient, used only by the evaluator.

![Continuous friction comparison](../figures/x24_continuous.png)

| Production comparison | Success | Difference favoring prior grasp | 98.333% paired interval | Passed |
|---|---:|---:|---:|---|
| Previous grasp | 651/768 | | | |
| Fixed D4 | 629/768 | +2.86 points | [−0.26, +5.86] | No |
| Exchanged choice | 75.95% | +8.81 points | [+6.08, +11.76] | Yes |
| Early readings | 629/768 | +2.86 points | [−0.26, +5.86] | No |

All three contrasts required a point estimate above three points and a positive adjusted lower limit. We resampled complete blocks 50,000 times. The sign-reversal sensitivity gave unadjusted probabilities .0380 against fixed and early and approximately 1.00 × 10⁻¹¹ against exchange under symmetry. Measured choice rescued 51 starts and lost 29 versus fixed, improving 22 blocks, tying 31 and worsening 11. Exchanging the choice lost 5.95 points relative to fixed. That loss accounts for most of the matching advantage.

**Where the effect came from.** The lowest interval gained 35 successes out of 192 versus D4, or 18.23 points [10.42, 26.56]. A specialist fixed on development data for that band still beat the selector by 5.21 points [−0.52, 11.46]. In the three higher intervals the net changes were −8, −4 and −1 successes. Averaging those three gives −2.26 points [−3.99, −0.87]. A privileged coefficient-based choice reached 88.15% overall. The stratum and mixture intervals are descriptive 95% intervals. No case was removed or reweighted for the primary decision.

**Verification and costs.** Independent checks covered 512 observation views, 3,072 fresh motor readouts and 48 uncached replays. All commands were valid. The first secondary verification failed because summing counts of 2⁶⁴ sign assignments overflowed a machine integer. We preserved the error, tested the arbitrary-precision replacement on 18 full-size fixtures and ten exhaustive small cases, and verified all original decisions without changing samples, scores or estimators. The main simulation used 1,844,513 commands including replays. The deployment amortization depends on whether a grasp made for calibration would have been performed anyway.

**Decision for review.** No general gain was established. Are the costs of an occasional failed first grasp large enough to justify separate operating regimes? First compare a simple fixed motor designed to tolerate the entire range. The supervised choice does not establish autonomous discovery or continued adaptation.

[Rates and all motors](../tables/x24_continuous_arms.csv) · [All 55 contrasts](../tables/x24_continuous_effects.csv) · [Composition sensitivity](../tables/x24_continuous_mixture.csv) · [Support](../tables/x24_continuous_support.csv) · [Economics](economic_analysis.md)

## Does a fixed movement remove low-friction failures?

The contact study motivated a competing explanation. A single change during closure might recover much of the loss before a prior measurement could be useful. We kept the original D4 feedback and tested eight researcher-designed variations of wrist height or ascent timing. There was no memory, device label, task signal or model call. On each of 32 independent development starts, all nine movements ran at nominal friction and at four fresh continuous settings, one per band. We kept all 1,440 trajectories in the analysis, with 160 independent executions of the original motor to verify parity. All actions were in bounds and 1,280 prefix checks passed.

![Grasp movement screen](../figures/x24_closure.png)

D4 won both unrestricted selection and selection requiring at most one additional nominal failure. It succeeded in 109/128 continuous trials and 30/32 nominal trials. None of the eight alternatives improved on 109. The strongest alternative, a later ascent, achieved 108/128. Its paired change of −.78 percentage points had a 99.375% interval of [−3.91, 0.00]. We used 20,000 resamples of entire starts with adjustment over the eight movement comparisons. No candidate reached the development thresholds of three extra points overall and ten in the lowest band. The planned escalation for these variations has stopped.

**Two failure mechanisms.** A later ascent raised the number of starts reaching the height threshold from 112 to 122 and those reaching a third pinch from 110 to 112. Joint success still fell by one. Within the lowest band, it increased lifts from 18/32 to 29/32 with no change in the 18 completions. The largest downward movement reached the height threshold on 114/128 attempts but finished three pinches in only 35. The largest upward movement retained 104 third pinches but reached the height threshold in only 76. Inspection of paired trajectories confirmed both distinct failures. Raising either milestone frequency is an unreliable way to optimize the required simultaneous hold.

This screen tested one bounded family of fixed changes. It leaves more general fixed feedback and a different sequence of closing movements open. Before another synthesis budget, determine whether a missing pinch can be recovered without compromising an already stable grasp. [All measurements and intervals](../tables/x24_closure.csv)

## Does another pinch help if we give the hand more time?

We tested an alternative explanation for missed third pinches. A further opening and closing movement might help complete the sequence. It might also release a grasp that was already working. This researcher-designed comparison crossed an extra pinch with a later ascent, holding the frozen D4 motor constant. No condition used memory, a privileged signal or a demonstration.

After two pilot poses, 32 fresh development poses each supplied a common start at nominal friction and one random setting in each of four intervals spanning .4 to 1.6 times baseline. The table separates the 128 varied settings from nominal. All movements used the same 1,000-action limit with official early termination. The earlier study had a different sample, so only comparisons within this table are paired.

| Movement | Third pinch | Lift | Both reached but no sustained hold | Success | Lowest range | Nominal |
|---|---:|---:|---:|---:|---:|---:|
| Original | 108 | 91 | 0 | 91 | 12/32 | 27/32 |
| Extra pinch | 108 | 89 | 74 | 14 | 0/32 | 1/32 |
| Later ascent | 111 | 116 | 3 | 100 | 14/32 | 28/32 |
| Both changes | 111 | 98 | 1 | 97 | 13/32 | 27/32 |

![Grasp outcomes with and without movement retiming](../figures/x24_cycle.png)

At the original timing the extra movement lost 77 successes and gained none. Of the losses, 74 reached both milestones at some point. In the first saved low-friction example, both versions had already recorded three pinches. The added movement broke the hold after ten frames. The object fell roughly six centimetres over four actions while the original continued upward. This is one observed mechanism. The aggregate failure category also allows milestones at different times.

With ascent postponed, the added movement gained one and lost four relative to postponing alone. The interaction was +57.8 points [41.4, 73.2]. Delaying ascent alone gained 7.03 points [0, 19.53]. All nine gains involved a missing lift under the original movement, and they occurred on only three starting poses. Intervals resample the 32 whole poses 20,000 times, with two-sided 99.167% coverage for each of six comparisons. The tables also give pointwise 95% intervals. Little independent evidence supports a general improvement from the delay.

**Decision.** A variant had to gain three points overall and ten in the lowest range while losing at most one nominal success. The best low-range gain was 6.25 points. Stop the movement search. These stress intervals have no known field prevalence. For scientific review, which combination of end-task success and drop risk should qualify a changed grasp for more testing?

We checked all 170 original-motion replays and 1,360 pre-intervention trace comparisons, counting the pilot. All 680 study episodes were valid. The pilot and study with verification cost 434,566 simulator actions and 1,380 CPU seconds. No GPU or paid API was used. [All conditions](../tables/x24_cycle.csv) · [Six contrasts](../tables/x24_cycle_pairs.csv) · [Gained and lost outcomes](../tables/x24_cycle_failures.csv)

## The first tongs interruption effect did not repeat on six new devices

In the earlier timing screen, one standalone controller retained all 16 successes after the first packet repeated, while the same controller after reset retained 10. The X102 development pilot held that program fixed and compared two interruptions of equal length on new physical configurations. The original hypothesis was that a prior measurement would cover the loss of an early measurement opportunity. We also tested a module with the historical D4 motor.

![Outcome counts across the two matched interruptions, intact sensing and sustained lag](../figures/x24_packet_dev.png)

**Design.** Three random pairs of devices had a constant command offset drawn uniformly from ±.15 radians. Each had a 350-command healthy support and two fresh readouts, with updates disabled. The same starts were used for all controls. Each hold repeated the latest packet of 16 finger readings for the next 12 updates. One began with the initial reading, the other with the reading at tick 13. The last repeated packet was 240 ms old at the 50 Hz command rate. A separate condition imposed a two-tick lag throughout. Wrist readings remained current. Every program was frozen, had observation-only deployment and received no outage flag. Success required three hinge closures and a lift of at least ten centimeters sustained for 30 consecutive commands, within 1,000 actions.

**The surprising result.** With either hold, the standalone and the module each achieved 12/12 with retention and 12/12 with reset. A support subject to the same early fault also produced 12/12 for both. Memory did change action sequences. The unrelated donor lost 3 successes for the standalone and 7 for the module during the early hold. The pooled retained-minus-donor difference was .417 [0, .750]. No improvement over reset was observed. All three paired early advantages were zero, so the empirical bootstrap for that contrast collapses. Even with zero observed discordant pairs in three trials, a one-sided exact 95% upper bound on the probability of any discordance within a new pair is 63%. These data provide no useful equivalence guarantee.

**Failures.** Under sustained 40 ms lag, the standalone fell to 7/12 with both retained and reset memory, a loss of .417 [.250, .500] relative to intact sensing. Three failures never recorded the first pinch. One completed only two. One pinched three times and lifted but failed the hold requirement. In contrast, the module still achieved 12/12 in both conditions. Known and classically estimated corrections of D4 each gave 10/12 intact and 9/12 under sustained delay. D4 without correction gave 1/12 in each. An earlier short fixed discovery gave 1/12 intact and 0/12 with lag. The pilot is conditional on individual controllers. Intervals are pointwise paired 95% bootstrap intervals over three pairs.

**Measurement.** An independent direct simulator loop reproduced all 126 designated test runs and 24 supports, including action digests and event timing. A separate statistical check reconstructed the 504 readouts and all nine primary or role-specific timing contrasts. Including replays, the work used 324,767 commands, 952.3 CPU seconds and 1,443 reserved core-seconds. There were no new model sessions for this screen, GPU allocations or paid services. Discovery resources are historical and unmatched. [Every condition and milestone](../tables/x24_packet_dev_cells.csv) · [Calibration and memory](../tables/x24_packet_dev_support.csv) · [Paired estimates](../tables/x24_packet_dev_effects.csv) · [Discovery effects](../tables/x24_packet_dev_index.csv)

### Why the samples may disagree

All six early reset failures in the first screen belonged to three devices with negative offsets beyond .09 radians in magnitude. The second sample included no such devices. This is a retrospective observation. A separate development intervention will compare both signs at the same magnitude and initial pose. It will also test whether changing just one reading can reproduce or reverse the full interruption on that one controller. Should robustness be measured under an explicit outage mixture, or should the fault remain solely a mechanism diagnostic?

### Prospective independent replication

The protocol and measurement commitment is **ce46b641398c64d8**. We will use four other one-hour standalone attempts and four other one-hour modules, including every eligible outcome regardless of scaling performance. The first controllers in each role are excluded. Five five-minute fixed discoveries, uncorrected D4, a classical calibration and an informed reference will also be scored. The agents receive no interruption results. The primary test uses all eight adaptive attempts equally. Report each individual result.

Use 128 fresh devices, 64 random pairs and two starts per device. Retain the offset law, observation schedule, support, motor budgets and score above. The seven development pairs across both screens gave an estimated standard deviation of .197 for the two-role mean early advantage. At 64 pairs a nominal simultaneous half-width is about .059, with considerable uncertainty. The interaction with the later hold was measured only in the second pilot. The projected simulation cost is about 51,400 CPU seconds for 34,816 scored readouts, using the pilot rate. This is a forecast.

Let the net gain be retained success minus reset success for each sensor schedule. Require the early gain itself, its difference from the intact gain and its difference from the later gain each to exceed .05 with a positive lower bound from two-sided 98.333% intervals, using 50,000 whole-pair bootstrap samples. These are three Bonferroni-adjusted comparisons conditional on the recorded discoveries. Resample discovery indices and physical pairs jointly as a sensitivity analysis and show all four index effects. The smallest two-sided discovery sign probability is .125. Preserve all losses. No interim outcome can change inclusion or sample size. The entire bank and independent checks must finish before reporting.

Even a positive test concerns a single retained record under deliberately interrupted sensing. It cannot establish continual learning. A recommendation for deployment would also require a comparison with a fixed controller and the cost of obtaining the record. [Related work](literature_review.md)

## Why the small interruption tests disagreed

**One stale observation was sufficient to reproduce every command of the 12-update interruption in the standalone program.** This finding concerns one inspected executable. The independent study with eight other discoveries remains unchanged.

![Tongs success by offset sign and a one-reading intervention](../figures/x24_packet_sign.png)

The earlier samples differed in how many devices occupied the negative end of the command-offset range. To separate a device effect from a fortunate start, X104 paired each of 24 independent layouts with 11 offsets from −.14 to +.14 radians. The sign pairs had identical physical starts and equal magnitudes. Each layout provided a different support and production start. We evaluated six timing and memory conditions per combination. The outcome was full official task success within 1,000 commands. Prior records cost one intact 350-command support. All other diagnostic conditions started cold.

At magnitudes of .10, .12 and .14 radians, a cold controller exposed to the initial 12-sample interruption succeeded on **16/72 negative** and **72/72 positive** cases. With a retained device record, success was 72/72 for each sign. The difference between the two retention effects was .778 [.611, .917]. On 19 of 24 layouts the negative side benefited more, on five it tied and none reversed. Under intact sensing every condition succeeded from reset. At .08 magnitude the sign interaction fell to .208 [.042, .375]. At .04 it was zero.

### A controlled intervention at one reading

The first calibration decision in this executable provided a way to distinguish broadly impaired feedback from an error made at a particular time. We could restore one current packet while leaving the preceding readings stale. Conversely we could replace only that one packet with a copy of the initial reading, after otherwise healthy reception. These interventions were selected from inspection of one program. They give no estimate of ordinary hardware fault rates.

| Test condition | Successes in 264 paired cases | Complete command sequences identical to a comparator |
|---|---:|---:|
| Cold with normal sensing | 264 | Reference |
| Cold with initial hold | 203 | Reference |
| Prior record with initial hold | 264 | 0 identical to cold with initial hold |
| Restore only the final update of the hold | 264 | 264 identical to normal sensing |
| Replace only that update with the initial reading | 203 | 264 identical to the initial hold |
| Replace it with a packet only one step old | 264 | 0 identical to normal sensing |

One-step staleness changed all command paths without changing any success. Restoring the final update rescued the same 61 cases as retention, .231 [.178, .277] on this grid. This contrast is conditional on a uniform weighting of a deliberate grid. All intervals are pointwise 95% paired bootstrap intervals over the 24 layout blocks, each preserving all signs, settings and treatments. A ceiling cannot establish a zero failure rate.

### Recovery of the estimate came too late

On the negative .14 setting the mean absolute residual on a nominally neutral command component fell from .140 radian at command 13 to .000021 at command 56 after the outage. Nevertheless only 7 of 24 layouts produced even one pinch and 5 succeeded. At positive .14 the later residual was larger at .00181, yet every layout succeeded. In the first archived layout the negative-offset wrist command departed from the fully observed reference by more than 30 cm around command 101 and never achieved the first closure. The corresponding positive setting differed by about 1 mm at that time and succeeded. This failure occurred after the motor had already begun a different approach. Improving a late scalar estimate would be a poor proxy for recovering the grasp.

### Validation, cost and next comparison

All 1,584 readouts had valid actions. We checked 792 paired prefixes before changing the relevant observation. The first replay check compared double precision archival actions against values rounded to single precision and failed. The unchanged archive passed at its actual precision. The audit reproduced 150 recorded cold action paths with 54,300 controller calls. A separate check reran 30 supports and their 30 retained trials from the simulator. Including the failed audit and replays, the study used 606,764 physical commands, 3,912.1 CPU seconds and 4,306 reserved core-seconds, no GPU or paid API. Model discovery costs were incurred earlier and remain incompletely priced.

The next alternative is a controller that waits briefly for a fresh packet using only its own observations. Every wait command counts under the original deadline. A successful substitute would limit the economic value of an earlier support even when retention wins over an immediate restart. How much of an apparent memory benefit should be attributed to an avoidable dependency on one observation?

[Scores, milestones and residuals](../tables/x24_packet_sign_score.csv) · [Paired signs and effects](../tables/x24_packet_sign_effects.csv) · [Exact trajectory agreements](../tables/x24_packet_sign_timing.csv)

## Can a short pause replace a saved calibration?

The one-packet intervention identified a possible cheaper competitor. Instead of carrying an estimate between episodes, a controller could spend some of its current time waiting for a measurement. X105 tested this idea using the same immutable standalone motor. Researchers added deterministic observation-only controls. The solver had no role in designing these wrappers. This is an exploratory follow-up on the earlier program and is separate from the eight-discovery study.

![Success with and without a delay at the point of calibration](../figures/x24_packet_wait.png)

For each of 24 independent layout blocks we drew a magnitude uniformly between .08 and .15 radians and compared both signs using common support and deployment starts. The first three alternatives used no previous support. One paused on every repeated packet early in the job. One paused only at the calibration decision when a stale initial packet persisted. The third paused once at that decision regardless of sensor values. The latter two benefited from source inspection. We also ran immediate reset and the retained state from 350 healthy support commands. Every repeated command used part of the 1,000-command production budget. No program received an interruption flag or a physical parameter.

| Negative-offset trials | Immediate reset | Pause on repeats | One tick | Targeted pause | Prior record |
|---|---:|---:|---:|---:|---:|
| Intact | 24 | 24 | 24 | 24 | 24 |
| First 12 updates missing | 10 | 4 | 24 | 24 | 24 |
| First 18 missing | 10 | 0 | 13 | 17 | 24 |
| Later 12 missing | 24 | 5 | 24 | 24 | 24 |
| Sustained two-tick lag | 11 | 15 | 14 | 11 | 11 |
| Single old packet at calibration | 10 | 10 | 24 | 24 | 24 |

Each cell counts successes out of 24. Under the shorter initial interruption, the targeted wait cost one step and rescued 14 starts versus immediate reset, +.583 [.375, .792]. An unconditional one-step pause gave the same result. Under the longer hold the targeted pause cost seven steps, gained eight successes and lost one versus reset, +.292 [.083, .500]. It lost seven versus retention, −.292 [−.500, −.125]. Its advantage over a single tick was .167 [−.042, .375]. The positive-offset side retained 24/24 during both initial outages even from immediate reset. Its generic pause fell to 2/24 and 0/24. These are pointwise 95% bootstrap intervals over 24 paired blocks, with no selection or multiplicity claim. Agreement at 24/24 cannot prove equivalence.

**Failure mechanism.** The generic pause cost six successes beyond the shorter initial hold's reset losses on the negative side. A later interruption alone caused no loss after reset, yet this wrapper reduced success to 5/24. During the longer hold none of the negative jobs progressed to the first closure. In the first recorded example, the wrist continued to descend during a pause. The motion controller had stopped advancing through its decisions, while the earlier command was still active. The next experiment will alter what the robot physically does during the wait.

**Verification and costs.** All 1,440 readouts on 48 settings were valid. We checked 624 prefixes before a pause and exact identities in 240 cases with no pause. A second implementation reproduced 24 archived paths and audited all 144 paired estimates and 300 throughput scenarios. The study used 624,951 commands including 48 charged support episodes, 3,944.0 CPU seconds and 4,892 reserved core-seconds. No GPU time, additional model discovery or paid API service. Existing model inference remains unpriced. How should a source-inspected wait compare with a learned record when a physical device may buffer, duplicate or alter packets in different ways?

[All schedules, signs and milestones](../tables/x24_packet_wait_trials.csv) · [Paired success and time differences](../tables/x24_packet_wait_effects.csv) · [Cost scenarios](economic_analysis.md)

## What did it mean to pause the motor?

A surprising failure in X105 prompted X109. Was stopping on every repeated packet intrinsically damaging, or was the hand still moving? In this development experiment we kept one autonomous tongs program frozen. Supervisors changed only how its commands were issued during an interruption. Two responses detect the same repeated finger data and suspend the motor for the same number of ticks. One holds the old target. The other holds the sensed wrist position. Neither uses a prior episode. The evaluator verified 120 matching action prefixes and 160 comparisons against uninterrupted execution when no pause was taken.

We drew 20 independent layout blocks. Each used a common support and production layout across opposite actuator offsets, uniform magnitudes .08 to .15 radians. We paired six alternatives on intact readings, startup interruptions of 12 or 18 updates, and 12 missing updates later in the sequence. Success requires a valid action sequence and the simulator's task event within 1,000 commands. Every wait counts. Only retention uses a healthy 350-command support. A separate readiness control waits at the initial posture for a changed reading. All detection relies on permitted sensor values.

![Equal pauses and measured motion](../figures/x24_pose.png)

| Negative offsets | Intact | Early 12 | Early 18 | Later 12 |
|---|---:|---:|---:|---:|
| Cold start | 20 | 4 | 4 | 20 |
| Retained calibration | 20 | 20 | 20 | 20 |
| Repeat prior command | 20 | 2 | 0 | 3 |
| Wait at calibration | 20 | 20 | 10 | 20 |
| Hold sensed wrist position | 20 | 20 | 20 | 20 |
| Wait before moving | 20 | 20 | 20 | 20 |

Each entry is a count out of 20. For positive offsets the old command gave 20, 0, 0 and 2 successes in this order. Every other method achieved 20 in each condition. Under the longer early interruption, both mid-motion alternatives waited exactly 18 ticks. Repeating the old target allowed the wrist to descend 362.0 mm on average. Holding the observed position limited descent to 6.8 mm. For negative offsets, the latter rescued all 20 relative to repeating the target, 16 relative to cold starts and 10 relative to waiting only at calibration. No reverse losses occurred. The latter two gains were +80 [60, 95] and +50 [30, 70] percentage points. These are descriptive pointwise 95% intervals from 50,000 paired block resamples. All-identical outcomes give zero bootstrap width and cannot establish equivalence or reliability.

The physical response during a pause can account for a large apparent cost of waiting. This is a supervisor-designed control on a single discovery. It makes no claim about autonomous discovery of a sensor monitor, real hardware tolerances or safety. Does a fixed delay also suffice when duplicate packets are hard to recognize? That question motivates testing sensor jitter and interruption length independently. The separate multi-program test remains unchanged.

The 960 comparisons and 40 supports used 378,142 commands. The first independent check compared a rounded millimetre value to its raw value at excess precision. It stopped. A second check matched the export precision without changing measurements and verified 96 archived trajectories, 48 pauses, 80 paired effects and 480 throughput cells. Including the failed check, the study used 1,066.2 CPU seconds, zero GPU seconds and no paid API. Inference cost is unknown. [All cells](../tables/x24_pose_trials.csv) · [Paired effects](../tables/x24_pose_effects.csv) · [Costs](economic_analysis.md)

## Does a tiny amount of jitter eliminate the no-support option?

The wrist hold in X109 relied on recognizing an unchanged reading. X110 tested whether the pause still works when a stale reading differs by a small amount from one tick to the next. We expected the exact check to fail. A fixed startup delay provides a test of whether detection is even required. These are supervisor interventions on the same frozen standalone program and new development layouts. The independent multi-program evaluation remains sealed.

**Setup.** We drew 16 independent layout blocks. Within each block the positive and negative offset magnitudes matched, uniform from .08 to .15 radians. The missing-update count was drawn uniformly from 12 through 24, with a mean of 19 in this sample. We added independent Gaussian error with standard deviation .001 radian per finger channel. In one condition the buffer repeats a noisy packet. In the other it repeats the underlying measurement and the output has fresh jitter each tick. The latter is a synthetic stress condition. We also ran fresh sensing with the same nominal noise. No method observes a fault flag or outage length. Retained and opposite-sign records come from a 350-command healthy support. Waiting is charged inside the 1,000-command task deadline. The opposite sign is a deliberately severe mismatch on the same layout.

![A fixed wait succeeds even with jitter](../figures/x24_jitter.png)

| Response at negative offsets | Fresh | Noise before buffering | Noise after buffering | Mean commands with output jitter |
|---|---:|---:|---:|---:|
| Cold | 16 | 2 | 1 | 953.25 |
| Retained record | 16 | 16 | 16 | 253.00 |
| Opposite sign | 16 | 4 | 3 | 857.25 |
| Hold wrist on repeated data | 16 | 16 | 1 | 953.25 |
| Wait for any change | 16 | 16 | 3 | 857.44 |
| Wait 25 commands | 16 | 16 | 16 | 278.00 |
| Wait for a larger change | 16 | 16 | 16 | 273.06 |

Counts give valid full task successes out of 16. In the final row we specified a change tolerance before sampling and capped the wait at 25 commands. Success is measured on a fresh start. The last column excludes support. All methods reached 16/16 on fresh readings. On positive offsets, only the opposite-sign record missed jobs under interruption, with 10/16 in each condition. With output jitter this donor harmed six jobs and improved none over cold, −.375 [−.625, −.125]. Consequently the correct versus opposite difference can entirely reflect a harmful donor even when a cold start needs no help.

**Mechanism and uncertainty.** On negative offsets with output jitter, the wrist hold never triggered. Its command streams matched cold execution in every case. Four jobs achieved one pinch, three reached the third pinch, and only one satisfied the full task. Retention and the two more conservative waits each rescued 15 jobs over cold, +.938 [.813, 1.000], with zero reverse losses. The tolerance wait cost 20.06 [18.19, 21.81] more commands per job than retention and saved 4.94 [3.13, 6.81] against the fixed delay. Intervals are pointwise paired 95% resampling intervals over the 16 layouts with 50,000 draws. A perfect sample cannot establish equivalence. The fixed delay assumes a known bound and incurs 25 ticks even on fresh input.

**Audit and limits.** The 672 readouts and 32 supports used 256,144 commands, all valid. An independent measurement check reconstructed the first 36 ticks of each readout from physical observations and the noise stream. The position intervention matched the cold action sequence on all 64 intact or output-jitter readouts across both signs. The simulation and check used 828.1 CPU seconds and 955 reserved core seconds. Zero GPU time or paid API use. Earlier model inference is unpriced. These synthetic faults say little about a physical hand's failure rate. Should future benchmarks also vary onset after motion begins, and would a real controller observe sensor timestamps? We will examine the already locked multi-discovery test before extending these interventions. [All cells](../tables/x24_jitter_cells.csv) · [Paired effects](../tables/x24_jitter_effects.csv) · [By sampled duration](../tables/x24_jitter_lengths.csv)

## Do other programs benefit when measurements arrive late?

The independent comparison now has an eligibility receipt, **c2ea42ca10d4aab6**. All eight adaptive programs, five fixed controls and the historical reference are locked. The two pilot adaptive discoveries remain excluded. The test uses 128 new devices and two fresh readouts per device. No jitter, waiting strategy or outcome from the subsequent single-program analyses entered this design. The commitment covers the registered roster and its immutable files before drawing the test configurations. The assigned 13 discovery paths used 8,651,575 metered commands and recorded five failed requests. The historical reference has a separate acquisition cost. No independent devices had been drawn at the time of this commitment.

## What happens if a calibration becomes obsolete?

On twelve deliberately changed tongs devices, initial modular support succeeded 60/60 times. With the previous record, support at the new setting succeeded 7/60 times. Starting fresh recovered 60/60. The stored value never changed in any of the five modules. On 120 new starts, retaining it cost 87.5 points versus clearing it [68.3, 100]. All five standalone programs rewrote their state. They also succeeded on every fresh start when reset. The stationary discovery objective rewarded reliable calibration without requiring later revision. [Protocol, uncertainty, physical failures and costs](continual_adaptation.md) · [Figure](../figures/x24_remount.png)

## Transport after a physical change

The [paired history experiment](continual_adaptation.md) changed calibration only in the first job while holding the current physical setting and starts equal. After five new jobs the five modules completed 365/1,280 fresh trials with an obsolete record and 1,280/1,280 with an unchanged history. All five retained the earlier estimate. Reset achieved 1,279/1,280. Standalone programs were already near ceiling without any new support. These ten hour-budget programs had been developed under a stationary contract. The result identifies a failure of record reuse on particular programs. Motor provision, estimation method and action strategy vary together across groups.

## A development-selected policy survived two sensor outages without a record

![Interrupted and healthy tongs jobs by frozen controller](../figures/x24_pause.png)

**Question.** Does keeping a healthy calibration provide an advantage over waiting for new data or choosing a less vulnerable cold program? The previous interruption study found a large mean benefit concentrated in two searches. We committed the competing protections and the choice of cold controller before sampling a new panel. This tests the same eight frozen discoveries on new devices. It estimates neither the probability of discovering another such program nor the frequency of real sensor faults.

**Setup.** Independent joint-command offsets common to the fingers were drawn uniformly within ±.15 radian across 256 devices. Each had one intact 350-action calibration opportunity and two new production starts. Repeat the first 16-finger reading for another 12 or 18 commands at 50 Hz. The wrist stays current. Retain uses calibration. Reset has no support. A fixed pause consumes 19 commands and assumes a known upper limit on fault duration. A monitor stalls the cold motor when it recognizes an exact duplicate in the startup window. Both spend their waiting time within the original 1,000 commands. Selection uses the best cold program across all three schedules on eight prior development devices, with timing as first tiebreak. That elected DM83, a module with an inherited motor. It receives no prior job at deployment.

| Comparator | Healthy | Hold 12 | Hold 18 | Retained minus comparator, points [98.75%] |
|---|---:|---:|---:|---:|
| Retain | 99.76% | 99.78% | 99.78% | Reference |
| Reset | 99.66% | 77.54% | 68.12% | +26.95 [25.77, 28.06] |
| Wait 19 | 95.95% | 95.95% | 95.95% | +3.83 [2.98, 4.71] |
| Monitor duplicates | 99.66% | 91.58% | 91.60% | +8.19 [7.30, 9.06] |
| Selected cold | 100% | 100% | 100% | −0.22 [−0.44, −0.05] |

The four contrasts average the two holds, weighting each start and program equally within device. The first four rows have 4,096 jobs per schedule. The selected program has **512** per schedule. Its score enters each paired comparison without increasing sample size. Its own retained version also succeeded on all 1,024 interrupted jobs. Against ordinary reset, retention gained 2,224 starts and lost 16. The 50,000 bootstrap replicates resample complete devices. The adjusted intervals apply to the four primary differences only.

**Which alternative passed?** Retention beat reset and monitoring by more than the five-point criterion. Waiting passed the stated test of an upper confidence limit below five points but imposed an almost identical penalty on healthy jobs. A second bound guards against extrapolating from a saturated rate. With n independent devices and observed mean positive contribution p, the upper q solves n KL(p ‖ q) = log(160). It bounds only the advantage of retaining, counting no offsetting harm. The simultaneous limits were 36.52, 9.15, 14.96 and 1.96 points for the four rows. Only the selected alternative qualified by both checks. Even zero observed failures cannot establish zero population risk.

**Failure analysis.** DS83 and DM84 lost 994 and 826 net successes under reset. A third controller, DM85, contributed 386 more, all at the longer interruption. Together those three accounted for 2,206 of 2,208 net gains. On the longer hold DM85 lifted in 510 of 512 cold jobs but completed three pinches in only 126. The duplicate monitor did recognize the simulated repeats. Yet DM84 completed only 176 and 174 jobs out of 512 under the two holds. Moving the hand while blocking new controller measurements changed the physical state. The earlier pause analysis gives a related example.

**Cost and interpretation.** Across the two interruptions, capped actions per job averaged 254.3 for retention, 454.8 for reset, 301.9 for a fixed wait and 331.2 for the monitor. The selected program averaged 226.5 using no record. Retention additionally requires 350 actions per device and controller. Of 2,048 supports, 80 fell short of the task goal. All produced valid actions. The selected comparison inherits eight one-hour discovery opportunities plus development selection and initial motor acquisition. Choosing the right executable can shift cost to the offline stage.

We verified 49,152 assigned readouts over all schedules with 8,160 shared executions and a separate raw-engine replay of 576 readouts. Main simulation used 13,619,700 commands. Independent replay added 188,804. Evaluation and checks used 41,482 CPU seconds and 42,801 allocated core seconds. No new model calls during execution, additional paid API or GPU use. Model cost of discovery is unavailable.

**Scientific review.** How much do these results depend on the longest delay shown during validation? The extra loss at 18 commands motivates testing longer interruptions and isolating individual measurements. This prospective stress test is motivated by examining the programs and these results. It keeps the elected motor unchanged and cannot revise the original outcome.

[Complete program results](../tables/x24_pause_cells.csv) · [Paired intervals, rescues and harms](../tables/x24_pause_contrasts.csv) · [Support accounting](../tables/x24_pause_support.csv)

**Next diagnostic.** X133L **2fea271496d546ac** retains all eight files and the same selected program. The development pilot extends interruptions to 30 commands. It tests whether changing one measurement can reproduce or reverse a failure, and whether allowing an informed wait for the full interruption is competitive. The timing hypothesis came from the new failure pattern and a review of these particular programs. Expand only on a ten-point selected loss or a ten-point gap over waiting, with new devices and a public commitment before the draw. Longer holds are stress tests.

### A single late reading can reverse a cold policy’s ranking

The development-selected DM83 previously completed all 1,024 interrupted cold jobs across the two tested outage lengths. We asked whether this extends to a longer hold of the initial joint reading. Wrist readings remained current. The eight original programs received no intervention flag, success or physical truth. On eight new development devices, each program received one 350-action clean support and one fresh paired start per schedule. A fixed comparison spent 31 actions waiting within the original deadline and knew the maximum interruption. The study used the official tongs criterion.

| Initial joint reading repeated for extra commands | 0 | 18 | 24 | 25 | 30 |
|---|---:|---:|---:|---:|---:|
| DM83 cold | 8/8 | 8/8 | 8/8 | 0/8 | 0/8 |
| DM85 cold | 8/8 | 0/8 | 0/8 | 0/8 | 0/8 |

Giving DM83 just reading 25 back during the 30-command interruption restored 8/8. Holding only that reading at its initial value in an otherwise healthy episode produced 0/8. DM85 exhibited both reversals at reading 15 under an 18-command interruption. The initial observation has index zero. At 30, retained DM83 scored 8/8. Four prespecified pilot contrasts were +1 with degenerate device bootstrap intervals. Eight identical outcomes still leave substantial population uncertainty. The all-program comparison ran the other way. Retained scored 53/64 and the paid wait 59/64, a difference of −9.38 points [−18.75, −1.56] at 99% over eight devices. DS83 failed all eight retained starts at 30. The conservative upper limit for gross rescue was .623. An advantage over a poorly timed alternative can reflect the timing of one measurement. This pilot used 2,215.87 CPU seconds including checks.

**Prospective confirmation.** The declared loss threshold of ten points was met. Lock `c77c019081bb46a8` retains the eight programs and DM83 designation, 128 new devices, two fresh starts each, and a shared uniform finger command offset within ±.15 rad. Compare DM83 cold 18 versus 30, retained versus cold at 30, and single-reading repair versus cold at 30. Also compare DM85 repair versus cold at 18 and the eight-program mean retained versus wait at 30. Use 50,000 paired whole-device bootstrap draws and 99% intervals for five contrasts. Require a positive lower bound and ≥.05 improvement. Check whether the last upper bound lies below .05 and separately bound positive contributions. No interim expansion. Recompute three devices without reuse and stop on a discrepancy. Other comparisons are descriptive. The timings follow inspection of the programs. They test mechanisms under synthetic measurement interruptions. Their field frequency is unknown.

[Pilot cells](../tables/x24_late_pilot_cells.csv) · [Paired results](../tables/x24_late_pilot_effects.csv) · [Preparation](../tables/x24_late_pilot_supports.csv)

**Review question.** When outage duration is unknown, what is the relevant comparison against a controller that can choose when to read?

### How much can eight identical reversals tell us?

When all eight devices reverse in the same direction, resampling those devices produces a point interval at +1. That interval cannot account for an unseen failure mode. We added a sensitivity analysis before opening the larger panel (commitment `4f383ffd7a0b0b8c`). For each device let D be the paired success difference averaged over its starts and assigned programs. Transform it to X = (1 + D)/2, bounded by zero and one. The exponential moment of X is bounded by that of a Bernoulli variable with the same mean. The retained set of candidate means satisfies n KL(observed mean ∥ candidate mean) ≤ log(200). Mapping back to D gives at least 95% simultaneous coverage across the five comparisons with independent devices, conditional on the files.

For an observed +1 on eight devices this construction gives [.031, 1]. For the pooled difference between retention and waiting it gives [−.892, .817]. The current pilot provides much stronger evidence of a possible mechanism than of any ordering between service procedures. The original endpoints, resampling, enrollment and stopping rule stay fixed.

### What does one reading tell the motor?

The development reversal leaves an alternative explanation. The controller may need a current finger measurement, a clue about its device, or simply any change at one instant. A new development experiment (X141, commitment **e444c69644517925**) includes both frozen programs implicated in that diagnostic. It pairs two devices with two distinct starts and switches the origin of the one delivered finger vector. The source can have the same or a different actuator offset, the same or a different start, or an earlier measurement on the same trajectory. The current wrist measurement stays intact. A separate control changes only the preceding update. Each of the four pilot pairs receives all interventions. These are interventions by the evaluator. A deployed controller would have no access to alternate timelines.

Each program has three primary comparisons on official success. Compare live repair against the full interruption, same versus different device on the other start, and a reading obtained at action ten against the interruption. A larger independent study requires agreement of a separate simulator driver, a ten-point local rescue on at least one program in development and a new public decision on power and resources. The 128-device duration experiment retains its own enrollment and interpretation. No controller is selected or revised here.

## What information can one finger reading supply?

Two existing modules failed in a development outage experiment when a single reading was missing. A precise timing effect has several explanations. Does the motor need a current measurement, a measurement made on its own hardware, or any signal that moves away from the initial reading?

In a separate four-pair development test each pair crossed two independent finger target offsets with two randomized starts. Each program faced all four combinations, giving 16 jobs per condition and **four independent clusters**. No software changed. DM83 received its initial finger vector for 30 extra commands and DM85 for 18. At one fixed time (25 or 15, initial reading zero), the evaluator substituted the measured vector from another instant, start or device. On other steps the outage stayed intact. The wrist observation was current. The outcome was official completion within 1,000 commands. Foreign readings are experimental interventions and require another simulated trajectory.

| Source at the critical update | DM83 | DM85 |
|---|---:|---:|
| Interrupted throughout | 2/16 | 6/16 |
| Current measurement | 16/16 | 16/16 |
| Other start on this device | 16/16 | 16/16 |
| Other device on this start | 0/16 | 4/16 |
| Other device on the other start | 0/16 | 4/16 |
| Same trajectory, recorded at step 3 | 7/16 | 12/16 |
| Same trajectory, recorded at step 10 | 16/16 | 16/16 |
| Current reading one step earlier only | 2/16 | 6/16 |
| Prior healthy record without repair | 16/16 | 16/16 |

**A stale packet could suffice.** Delivering the step-ten reading at the original decision time helped in both cases. Offering a current reading one step before the decision left every action unchanged. Transplanting from a different start on the same device reproduced the local packet byte for byte in 32/32 comparisons. This latter intervention therefore supplies no evidence that the program can tolerate a changed measurement across layouts. Switching devices did change the packets. The resulting harm is consistent with a device-specific physical signal. These intentionally chosen programs cannot estimate how commonly agents discover that mechanism.

For DM83, current repair improved success by 87.5 points [62.5, 100]. For DM85 the gain was 62.5 [12.5, 100]. Earlier readings from step ten yielded the same two estimates. On the other start, using this device instead of the other gave +100 [100, 100] and +75 [50, 100]. The six intervals resample entire pairs at 99.1667% each. Four clusters make the intervals fragile. The simultaneous distribution-free bounds all include zero, even for +100 [−49.2, 100]. Treat the pilot as a reason to replicate.

Main pilot and independent physics replay used 215,793 and 175,130 actions, respectively. The separate driver reproduced all 336 designated readouts and 12 supports. A check incorrectly expected 32 rather than 34 contrasts. A second failed to resolve an interval endpoint near one when mapped back to log units. Both issues were identified before reading the results. Exact contrast identities and high-precision bracketing confirmed the original estimates without editing the outcomes. Including the failed checks, this stage used 1,297.17 CPU seconds and 1,588 reserved core seconds.

[All pilot conditions](../tables/x24_reading_pilot_cells.csv) · [Paired effects and conservative bounds](../tables/x24_reading_pilot_effects.csv)

### Did successful jobs involve actual grasping?

We replayed all 112 saved intervention examples in the installed official simulator, using the first start of each of the first two pairs, both devices and all 14 conditions for each program. The replay independently regenerated 47,687 actions with matching observation histories, action hashes, completion times and official success fields. These repetitions are part of the pilot. The fresh physics check used 321.57 CPU seconds and 364 allocated core seconds.

All 83 official successes involved at least two distinct digits in contact with a tool raised by at least 20 mm for 25 consecutive control updates. All maintained two-digit contact for the final 30 updates. Both links were in contact throughout that final window in 77/83. The grasp proxy also occurred in 15/29 unsuccessful jobs. None of those 29 reached a third closure. For example, a failed first start maintained multi-digit contact under elevation for 810 updates but completed only one pinch. The repaired run on that start finished all three.

**A physical concern remains.** The deepest negative signed contact distance between finger and tool was 8.03 mm in these successful trials and 11.04 mm across all trials. This measures the simulated collision shapes at control boundaries. It is neither a tissue deformation measurement nor proof of an exploit. We will examine how long these contacts last and whether the behavior depends on contact compliance. No benchmark score is discarded or relabeled.

[Native replay and contact summaries](../tables/x24_reading_pilot_audit.csv)

### Independent test of reading origin

Commitment **4c0c8f2c817f5afe** keeps both motors, every intervention and the same six primary contrasts. The development rescue exceeded ten percentage points and all physical and numerical checks passed. Draw 64 fresh independent pairs only after public deposit. Two offsets per pair are independent uniform draws from ±.15 radians. Cross them with two randomized starts, for 256 jobs per condition and motor. The 7,168 readouts run within 1,000 commands. Each motor receives one separate 350-command healthy support per device for the retained condition.

Require a five-point improvement and a positive simultaneous lower endpoint by the preassigned whole-pair bootstrap (50,000 common replicates at 99.1667% per comparison). Display bounded sensitivity by inverting n KL on the rescaled paired difference at log(240). Application to six two-sided comparisons gives at least 95% simultaneous coverage under independent pairs. Treat any disagreement as evidence of uncertainty. A pair-level standard deviation of .25 gives a planning half-width near .082. No increase after observing results and no claim of equivalence. Each motor was selected for its sensitivity to a specific interruption. These two do not establish a discovery rate.

**Review question.** Does a helpful earlier measurement suggest a cheaper observation-only calibration method? Establishing that would require testing the cost of acquiring it. Injecting an otherwise unavailable packet at the right time is a mechanism test.

## Can tongs succeed with less contact overlap?

The preliminary replay audit raised a physical validity question. Some successful grasps showed over 8 mm of finger and tool collision overlap. If that overlap were essential, reducing it should make even healthy cold starts fail. We tested all eight one-hour adaptive discoveries from reset and the historical D4, with healthy sensing, no support and no additional tuning. Each saw the same eight new development starts. Only the 20 ms row uses the native model. Custom rows change the positive contact reference time of the 20 colliding finger links. The [solver convention](literature_review.md) and measured contacts give the mixed response times below. All other task rules stay fixed.

| Finger setting | Mixed response | Complete jobs, eight discoveries | Mean peak overlap | Native minus modified success, points | Native minus modified peak, mm |
|---|---|---|---|---|---|
| 20 ms | 10.5 ms | 64/64 | 7.56 mm | reference | reference |
| 12 ms | 6.5 ms | 64/64 | 4.65 mm | 0 [0, 0] | +2.91 [2.52, 3.24] |
| 8 ms | 4.5 ms | 62/64 | 2.84 mm | +3.13 [0, 7.81] | +4.71 [4.41, 4.92] |
| 30 ms | 15.5 ms | 56/64 | 11.65 mm | +12.50 [4.69, 20.31] | −4.10 [−4.74, −3.29] |

These exploratory intervals use 50,000 matched resamples of eight starts with all programs linked and 99.1667% coverage per contrast. They cannot establish equivalence, particularly at a ceiling. Historical D4 achieved 8/8 on native starts and 7/8 at each custom setting. All eight losses at 30 ms came from two standalone discoveries. One of those succeeded twice and averaged an uninterrupted 270 actions above 5 mm overlap on its longest such run. At 8 ms only one module lost successes. Every job at 12 ms still completed in the eight-discovery group even with markedly less overlap. Other finger contacts change too, so the effect of overlap in isolation remains unknown.

### Timing check and independent confirmation

We initially assumed that the first contact visible at a 20 ms boundary preceded any divergence. The analysis stopped when this check failed. Replaying all 288 jobs at 2 ms resolution located a constraint at integration step 605 in the affected case, before the first changed observation after 61 steps. A separate replay identified the first changed command after 71 steps. The next visible boundary contacts came later. All recorded control samples and commands reproduced. An independent compiled-model replay also matched 36/36 jobs. We kept the failed check and its dependent cancellation. We still define the primary peak by the maximum sampled negative contact distance at control boundaries. That peak can underestimate the integration-step maximum.

The five-point success or one-millimetre overlap screen passed. Commitment **9080d9b27d40f6ca** fixes all nine programs and 128 fresh matched starts before sampling, 4,608 jobs. Repeat the six comparisons above, each over whole starts and the same eight files. Require a sign-consistent adjusted interval and an absolute change of five points or one millimetre respectively for practical importance. Check every trajectory against the physical sequence, independently rerun three fixed starts for each version and setting, and inspect integration steps on those starts and every apparent timing discrepancy. No interim selection. The study tests sensitivity within a simulator. It cannot demonstrate real grasp safety or continued learning.

[All 48 cells](../tables/x24_compliance_pilot_cells.csv) · [All 72 contrasts](../tables/x24_compliance_pilot_effects.csv) · [Measured costs](../COSTS.md)

**For review.** Would a real-world interpretation require calibrated contact materials or force measurements even if official success survives lower overlap?

## Correcting the timing of the first changed command

**Correction to the contact pilot.** The earlier report treated a combined sensor and command check as a command check. Separate replay showed that for the cited tongs module a finger constraint appeared on the 605th integration step, the input first differed after 61 controls, and the output first differed after 71. With 20 ms control periods that is a 200 ms delay between the two differences. The sample counts, physical comparison, effective contact parameters and success rates are unchanged.

We asked which requested coordinates responded. We separated the 23 sensor values and 23 motor targets on every control step of the original 288 trials. A matched comparison stops at the earlier termination. We used differences above 0.00001 in metres, joint radians or normalized quaternion components after sign alignment. Those are numerical tolerances, with different physical meanings. Each comparison pairs a native episode and a custom one on an identical layout.

| Group | Comparisons | Wrist translation changed | Orientation changed | Finger request changed | Median input to response lag |
|---|---|---|---|---|---|
| Four standalone files | 96 | 96 | 47 | 35 | 8 actions |
| Four inherited motors with modules | 96 | 96 | 0 | 0 | 6 actions |
| Historical D4 | 24 | 24 | 0 | 0 | 14.5 actions |

All 81,230 input and output pairs reproduced their original joint fingerprints. Every changed command followed or coincided with a changed measurement. Exactly 15 of 216 matched comparisons showed an immediate bytewise command change. Across samples, a changed observation typically preceded the first above-tolerance action change by eight controls. The common component across the programs is a change in requested wrist position. A sensitivity test of the motor under physical perturbation cannot tell us whether those changes improve success.

These are descriptive comparisons across eight independent starts with nine fixed controllers, three custom settings and a shared native trace. Even 8/8 starts with unanimous translation changes give a one-sided exact 95% lower limit of only 68.8% for another such layout. There is no inference about discovery frequencies. The fixed first, middle and last layouts of the independent physical panel will serve as a limited second check after that panel closes.

[Per-program channel counts](../tables/x24_feedback_contact_pilot.csv) · [Resources](../COSTS.md)

**For review.** Can a sensor-dependent change be credited with effective feedback if replacing that portion of the action with an unperturbed command does just as well? We propose an independent development intervention on the first 150 commands.

## A 20 ms change breaks a previously perfect cold start

**Question.** Did the earlier development choice make stored calibration unnecessary across interruption lengths, or was its decisive measurement simply late enough to survive the faults we had tested? We kept the selected program DM83, the other seven one-hour discoveries and all prior results fixed. We predicted that a particular reading would account for an abrupt loss, and that a long enough pause would provide a competing solution without support.

**Design.** We drew 128 fresh devices with a common finger target offset uniform within ±0.15 radians. Each had two independent production starts shared by every program, one separate healthy 350-action support, and no updates during readout. The first joint vector had index zero. We repeated it for another 0, 18, 24, 25 or 30 commands while preserving wrist measurements. Interventions restored one current reading during an interruption or made that reading stale in an otherwise healthy trial. The cold 31-action wait knew the maximum duration, used the measured initial posture and paid for every command within the same 1,000-action budget. No controller received a timing flag, offset or outcome. These are deliberate stress cases.

![Two tongs programs with distinct measurement windows](../figures/x24_late_timing.png)

**Five registered comparisons.** Differences are percentage points of official completions. We resampled 128 whole devices 50,000 times, keeping starts, programs and interventions together. Column four uses the prespecified 99% component intervals. The final column inverts a finite-sample bound on the same device averages. Both address five comparisons conditional on the frozen files. We required at least five points with a positive bootstrap lower limit for an advantage. The competing wait passed its criterion when the upper limit on retention was below five.

| Comparison | Completions | Difference | Paired interval | Conservative interval |
|---|---|---|---|---|
| DM83 cold, 18 versus 30 held readings | 256 vs 18 of 256 | +92.97 | [87.50, 97.27] | [77.07, 99.08] |
| DM83 retained versus cold at 30 | 256 vs 18 of 256 | +92.97 | [87.50, 97.27] | [77.07, 99.08] |
| DM83 restore reading 25 versus uninterrupted fault at 30 | 256 vs 18 of 256 | +92.97 | [87.50, 97.27] | [77.07, 99.08] |
| DM85 restore reading 15 versus uninterrupted fault at 18 | 256 vs 49 of 256 | +80.86 | [72.66, 88.67] | [59.66, 93.41] |
| All eight retained versus waiting at 30 | 1,575 vs 1,965 of 2,048 | −19.04 | [−20.61, −17.43] | [−45.70, 9.66] |

The first three effects share their reference and have identical win sets. They are correlated interventions. For each device difference D between −1 and 1, set X = (1 + D)/2. Our conservative interval contains candidate means whose binary relative entropy from the observed average of X is at most log(200)/128, then maps them back to the signed scale. The exponential bound for a mean of independent bounded variables prevents zero-width intervals from turning a ceiling into a guarantee. The large packet effects survive this check. The pooled wait result meets the registered bootstrap criterion, but the more conservative interval cannot rule out a five-point retention benefit.

### What actually failed?

DM83 completed 256/256 after 24 extra repeats and 18/256 after 25. With 30 repeats, restoring reading 25 alone reproduced the healthy command trace on all 256 starts. Making just that reading stale reproduced the 30-repeat trace on all 256. DM85 showed the corresponding exact pairing on 256/256 starts at reading 15 for an 18-repeat fault. In each case every command difference first appeared at the intervention. The first archived DM83 case still lifted at action 196 but achieved only one pinch. With the reading restored it reached the third pinch at 183, lifted at 195 and completed at 224. DM85 lifted in 255 of 256 cold interrupted trials, yet achieved three closures on only 49. These are functional failures even when transport looks successful.

The 31-command wait helped some programs and hurt others. The 473 jobs where waiting rescued a retention failure came from just two standalone files. One fell from 256/256 with retention at 18 repeats to 0/256 at 24, without a single lift or third pinch. The other completed only 39/256 at 30. Both reached 256/256 after waiting. Retention won 83 other jobs, 80 in one module. In 126 of 128 devices the average favored waiting. The simultaneous upper bound on the gross frequency of retention wins is 12.32%, compared with 4.05% observed. No trial failed an action validity check.

This result limits the earlier selection claim to the tested faults. It establishes a causal timing dependency in two fixed files, conditional on the affected sensors. It does not establish continuing improvement across support episodes. An informed pause changes physical posture, consumes time and assumes a known fault bound. The independent reading-origin study asks how much device information a timely reading must contain. Should a deployment comparison include a readiness detector that has to work without a known duration? How much should we value success during the support job?

[184 program conditions](../tables/x24_late_cells.csv) · [239 comparisons](../tables/x24_late_effects.csv) · [Conservative bounds](../tables/x24_late_bounds.csv) · [Support costs](../tables/x24_late_supports.csv) · [Economic scenarios](economic_analysis.md)

## Does calibration generalize when different fingers need different corrections?

The eight one-hour tongs programs were discovered under a single unknown angular offset shared by all 16 finger targets. Is success robust to a different pattern with the same error magnitude? We tested the frozen files on a fresh development panel, together with the historical D4 controller. No new synthesis and no object observations. Every shifted case used the same magnitude and native physical start across the three sign patterns. The actuator adds the offset to the requested angle and respects the joint limits. A target clipped by the actuator is distinct from a prohibited request.

* **Common.** All sixteen coordinates have the same signed offset sampled uniformly within ±.15 radians.
* **By finger.** Two randomly selected fingers have the opposite sign from the other two.
* **Within finger.** Each finger has two randomly selected coordinates of each sign.

These constructions preserve every coordinate's marginal distribution and both the maximum and Euclidean norms before saturation. They alter correlations. They are custom stress tests. Their prevalence on hardware is unknown. Each of eight physical settings has one 350-action support and a fresh production start, paired across alternatives. The outcome is task completion by action 1,000 on a fresh start, with invalid output scored as failure. The deployed program receives only its usual measurements, with no correction labels or feedback on success. An independent driver reproduced the first exchange pair.

### Development results

| Pattern | Retain | Reset | Other device | D4 uncorrected | D4 scalar | D4 per axis | D4 informed |
|---|---|---|---|---|---|---|---|
| Common | 64/64 | 64/64 | 53/64 | 0/8 | 6/8 | 6/8 | 7/8 |
| By finger | 20/64 | 18/64 | 23/64 | 1/8 | 1/8 | 6/8 | 5/8 |
| Within finger | 15/64 | 13/64 | 15/64 | 2/8 | 2/8 | 7/8 | 7/8 |

On unshifted layouts the eight programs completed all 64 jobs and D4 completed 8/8. Across all eight files, retained completion fell by 68.75 and 76.56 points after changing signs. With mixed signs inside each finger only 37 of 64 retained jobs reached one pinch and 18 reached three. Replacing the common D4 estimate by sixteen values added 62.5 points in each altered setting. The two classical estimators see the same measured support. The informed alternative uses the true deviations without support, as an evaluator diagnostic. It can still lose control authority at a bound. It lost to per-axis estimation on the by-finger panel.

There are **four independent exchange pairs**. Treat the apparent effects as provisional. Resampling whole pairs gives adjusted intervals of [62.5, 81.25] and [56.25, 93.75] points for the two pooled losses, but distribution-free sensitivity bounds include zero for all eight contrasts. A zero empirical standard deviation for one swap comparison also provides no assurance. The full tables show every program, with within-finger retained scores spanning 0/8 to 6/8. Successful calibration with a common shift could exploit the specific development law. These files were never asked to discover a method for heterogeneous errors.

[Outcomes and task stages](../tables/x24_offset_pilot_cells.csv) · [All paired effects and uncertainty](../tables/x24_offset_pilot_effects.csv) · [Support costs](../tables/x24_offset_pilot_support.csv) · [Compute](../COSTS.md)

### Prospective confirmation

Both interventions passed the development rule. A ten-point retained loss or ten-point advantage of per-axis over common estimation had to coincide with at least 60% informed D4 success on the same intervention. The next study is locked at **32df2d3e19006ceb** before sampling. Draw 128 new devices in 64 whole exchange pairs. Keep the three patterns, the native control and all nine files. Give each applicable method one 350-action support and two new non-updating production starts, paired across every alternative. Test four contrasts per altered law, averaged over all assigned starts with equal weight per discovered program where applicable.

1. Common minus altered retained success.
2. Retention minus reset under the altered law.
3. Retention minus exchange under that same law.
4. D4 per-axis minus common estimation under that law.

Use 50,000 paired resamples, keeping the entire exchange pair together, with two-sided 99.375% intervals for eight comparisons. Require a point gain of at least five points in the predicted direction and a positive lower limit. Require both memory comparisons to support device-specific value. Show bounded sensitivity limits using Bernoulli divergence on the rescaled paired differences, with tail probability .05/16. The pilot projected simultaneous half-widths of roughly 3.0 and 5.9 points for the two pooled losses and 16.4 points for the two classical comparisons. Audit the first, middle and last pairs through the official task driver. No interim selection, tuning, rank changes or transfer decision. This tests distributional sensitivity on a fixed roster. A subsequent discovery study could ask whether providing the richer development law closes the gap. Which physical offset correlations should be considered plausible outside simulation?

## One measurement can rescue a controller, depending on its source and timing

The earlier pilot suggested that a cold controller could recover from an interrupted encoder stream using a stale reading. We asked whether the device that generated the reading matters more than its age. We kept the pilot's two chosen motors and every intervention fixed. In each of 64 new pairs, two independent actuator offsets uniform within ±.15 radian were crossed with two randomized layouts. Each motor contributes 256 assigned readouts per intervention. Official completion within 1,000 commands was the primary outcome. Each invalid job counts as a failure.

DM83 received its first finger vector for 30 extra commands and DM85 for 18. The wrist reading remained current. We changed one vector at index 25 or 15, respectively. Neither motor received a fault indicator. The current substitute and the older substitute were both measured while the motor was operating under the outage. A measurement from a different job is an evaluator intervention unavailable to the deployed motor.

![Tongs completion for measurements taken at different times and from different devices](../figures/x24_reading_age.png)

| Comparison in percentage points | DM83 | DM85 |
|---|---:|---:|
| Current reading versus continued outage | +94.92 [90.23, 98.44] | +72.66 [63.28, 81.64] |
| Same versus other device, both on the other layout | +82.42 [71.48, 91.80] | +80.08 [69.14, 89.84] |
| Reading from index 10 versus continued outage | +94.92 [89.84, 98.83] | +72.66 [63.28, 81.64] |

All six passed the five-point threshold and the simultaneous direction test. Intervals use 50,000 paired resamples of 64 intact pairs at 99.1667% per comparison. The weakest of the six conservative bounded-outcome lower limits was +36.99 points. The figure gives descriptive 95% intervals. A different layout on the same device produced the identical reading in 512/512 cases. The spatial intervention therefore provides no evidence about robustness to an actual change in the reading.

**Sampling time and delivery time mattered differently.** An older same-device measurement at index 10 yielded 255/256 and 256/256 completions, the same totals as a current measurement. For DM83 that older measurement rescued 244 failures and caused one failure relative to outage. The current measurement rescued 243 and caused none. Offering fresh information one action before the decision left every command unchanged. The unrepaired motors completed 12/256 and 70/256. Data from the other device on the other start gave 44/256 and 51/256. A healthy 350-command support before the interruption gave 256/256 in each case. A single well-timed measurement can therefore account for much of the apparent advantage of preparation in this particular fault.

### What actually failed?

On both devices of each of the first two pairs we replayed all 14 conditions on the first layout in the official simulator. All 112 observation and command histories, outcomes and end times agreed. All 68 successes and 34 of the 44 failures maintained at least two digits in contact with the tool elevated 2 cm for 25 consecutive measurements. Only two failures reached three closures. On the first DM83 example a foreign reading produced a 17.1 cm lift and a single closure. The older local measurement gave three closures and completion. A high or stable grasp can coexist with failure to operate the tool. Peak simulated overlap reached 13.71 mm on failures and 8.23 mm on successes, motivating a separate physical sensitivity audit. This fixed subset estimates neither population failure frequencies nor hardware safety.

The main test used 7,168 readouts and 256 paid support episodes. The independent driver also re-executed 336 readouts and 12 supports. The next question is whether a short measurement before motion works for less correlated perturbations. How should a robot detect that the information it needs has arrived if the decision time itself is uncertain?

[All conditions](../tables/x24_reading_cells.csv) · [All effects and adverse counts](../tables/x24_reading_effects.csv) · [Physical audit](../tables/x24_reading_main_audit.csv) · [Resource accounting](../COSTS.md)

## Does the simulator require deep contact overlap for high success?

A tongs motor can satisfy the official event sequence while the simulator reports substantial overlap between finger and tool collision geometries. To test sensitivity, we held the tool geometry, timing, action interface and task logic fixed. We changed the positive contact reference time on 20 colliding digit shapes. This also affects some other contacts and transient forces. A smaller reference time corresponds to a faster solver response. We measured the mixed constants directly. These custom settings are sensitivity tests, with no claim that the resulting contacts correspond to real materials.

Each of the eight fixed one-hour programs and historical D4 faced 128 new starts shared across all conditions. All were cold with healthy sensors, receiving robot measurements only. There were 4,608 physical jobs including D4. The primary estimates average the eight discoveries within start, then pair across starts. They condition on four standalone and four modular files. D4 is a separate reference. The six simultaneous contrasts use 50,000 whole-start resamples at 99.1667% each. Differences below are **native minus modified**. Positive success differences favor native. Positive depth differences indicate less overlap under the modification.

![Completion and peak digit to tool overlap across contact settings](../figures/x24_compliance.png)

| Digit and mixed time, ms | Completions | Success difference, points | Mean peak, mm | Peak difference, mm |
|---|---:|---:|---:|---:|
| Native 20 and 10.5 | 1,022/1,024 | Reference | 7.55 | Reference |
| 12 and 6.5 | 1,016/1,024 | +0.59 [−0.20, 1.46] | 4.53 | +3.03 [2.94, 3.12] |
| 8 and 4.5 | 1,008/1,024 | +1.37 [0.49, 2.34] | 2.85 | +4.70 [4.61, 4.79] |
| 30 and 15.5 | 929/1,024 | +9.08 [7.13, 11.04] | 11.68 | −4.12 [−4.31, −3.93] |

All depth effects cleared the 1 mm rule. Only the slower response cleared the five-point loss rule. The fastest response sharply reduced measured overlap and still gave 98.44% completion. Deep overlap at the native level therefore appears unnecessary for most jobs in this roster. The contrast cannot isolate overlap as a causal mechanism. D4 fell from 124/128 to 113/128 at the fastest setting.

In the slow condition two standalone programs accounted for 85 of the 95 failures. DS82 finished 73/128 and DS83 finished 98/128. The modules using an inherited motor finished 511/512 together. Of the 95 failures, 86 made only one or two closures. Nine reached three without the required sustained lift. All 16 failures under the fastest response met the independent grip criterion. That condition included two jobs without any closure. A grasp alone is an inadequate proxy for task completion.

### Contact resolution and feedback

In the secondary tail analysis the native 95th percentile of peak overlap was 11.97 mm, with maximum 17.56 mm. The 30 ms variant reached 24.08 mm. A control sample every 20 ms can miss sharper peaks. On the 27 planned native checks, sampling all 2 ms steps raised the mean peak from 7.38 to 7.57 mm and added up to 2.37 mm on an individual job. We also checked eight motor and start combinations flagged by a timing discrepancy, keeping their results separate. None of these distances alone measures force or safety.

On the first, middle and last start, all 81 contrasts with native changed at least one requested action. Changes above the specified per-coordinate tolerance of 0.00001 occurred in 78. All 36 modular comparisons changed wrist translation above tolerance, with zero detectable changes in requested finger angles. Standalone programs changed finger targets in 12 of 36. The same physical response can have different consequences depending on what the motor does next. Did those command changes actually improve the chance of completion?

[All policies](../tables/x24_compliance_cells.csv) · [Matched contrasts](../tables/x24_compliance_effects.csv) · [Failure stages and tails](../tables/x24_contact_tail.csv) · [Resolution](../tables/x24_contact_resolution.csv) · [Command responses](../tables/x24_feedback_contact_audit.csv) · [Cost](../COSTS.md)

## Did reacting to different contacts help?

The sensor audit established that the command changed. We now test the effect of those changes. On eight new development starts we used the same nine controllers and substituted the first 150 commands from each program's own native run on that start. We replaced the wrist, the fingers, or both. The original motor still received its current measurements, and the lower-level servo remained active. After the intervention the program controlled every action normally. This is an evaluator counterfactual requiring an unavailable reference trajectory. It isolates early commands and their downstream consequences. It cannot measure the effect of removing all feedback.

The 720 jobs included an exact native replay. A second driver reproduced all 90 assigned trajectories on the first start. Each row averages four frozen programs and pairs the full and substituted versions on the eight starts. Failure costs 1,000 commands. The bounds here are pointwise 95% bootstrap intervals. The conservative success limits all include zero.

| Group and digit time | Full versus substituted | Success difference, points | Extra commands under full |
|---|---:|---:|---:|
| Standalone, 8 ms | 31 vs 30 of 32 | +3.13 [−6.25, 12.50] | −21.75 [−91.09, 48.69] |
| Standalone, 30 ms | 24 vs 27 of 32 | −9.38 [−25.00, 6.25] | +66.75 [−34.79, 179.25] |
| Module, 8 ms | 31 vs 31 of 32 | 0 [0, 0] | −0.41 [−0.81, 0] |
| Module, 30 ms | 32 vs 32 of 32 | 0 [0, 0] | +0.63 [−0.06, 1.50] |

In the slow standalone case, substitution rescued five failures and spoiled two successes. On the first DS83 example the original commands lifted the tool but missed the third closure. Substituting wrist targets reached the third closure on command 249 and completed at 285. Substituting fingers alone left the failure unchanged. In the first DS82 case replacing the wrist alone succeeded and replacing both failed. These examples motivate the channel contrast. The identical modular totals are weak evidence about the size of the true effect with only eight starts.

### Prospective follow-up

The slow standalone case exceeded the 50-command pilot threshold. Under commitment `61cad084cc1dff17`, draw 128 fresh layouts for 11,520 total assignments across nine files and ten conditions. For both roles and both altered settings, test full minus both-channel replacement on completion and failure-capped commands. Use 50,000 whole-start paired draws, 99.375% intervals for the eight primary comparisons and separate bounded-outcome limits. Require a sign-consistent adjusted interval and an absolute effect of five points or 35 commands respectively. Either sign counts. Pilot variability gives planning half-widths up to 5.54 points and 39.3 commands, so an inconclusive result remains possible. Include separate wrist, finger, interaction and D4 estimates as descriptive. The reference physics and all configurations remain paired. No further search or stopping on the result.

If this intervention helps, can an executable motor reproduce that benefit without access to a second version of the world? The more immediate review question is whether changing a prefix tests a meaningful aspect of feedback when the downstream controller remembers proposing different commands.

[Pilot success](../tables/x24_contact_action_pilot_cells.csv) · [Effects](../tables/x24_contact_action_pilot_effects.csv) · [Response times](../tables/x24_contact_action_pilot_timing.csv) · [Costs](../COSTS.md)

## How much calibration has to persist?

A fresh pilot asked whether D4 needs an entire earlier episode to handle finger offsets of different signs. We compared a 350-command prior measurement with short measurements charged inside the ordinary 1,000-command job. This is a researcher-designed classical control baseline. It knows the affected actuator channels. D4 itself is frozen, starts from its actual pose and receives only ordinary robot observations. No state, time or motion is restored after the probe.

Twelve new development devices formed six exchange pairs. On each device we tested a common offset, opposing signs across digits and opposing signs within each digit. The absolute per-axis magnitude was held constant across laws for each device. The primary pilot summary pools the two heterogeneous laws equally. Each condition had 24 jobs sharing six clusters. The prior estimate used the last 70 measurements **before** the final support commands. The earlier sign-pattern screen used post-command measurements. This small timing difference matters for exact reproduction. The short estimate used the latest five readings after a preamble. We tested one value per channel and one shared value. All versions at a given duration received identical preambles. We verified zero finger contact with the tool during the mixed-law preambles.

| Startup cost and correction | Completed | Mean capped commands | Mean error, rad |
|---|---:|---:|---:|
| No measurement | 9/24 | 710.67 | .05506 |
| Prior record, released immediately | 23/24 | 261.25 | .00678 |
| Exchanged prior record | 14/24 | 550.00 | .06458 |
| True offsets available | 21/24 | 324.96 | 0 |
| 8 current commands, separate estimates | 5/24 | 839.88 | .03656 |
| 16 current commands, separate estimates | 22/24 | 308.08 | .00644 |
| 32 current commands, separate estimates | 23/24 | 292.08 | .00677 |
| 32 commands, no correction | 8/24 | 753.83 | .05506 |
| 32 commands, shared estimate | 9/24 | 722.79 | .05547 |
| 32 commands, prior record | 21/24 | 353.50 | .00678 |

The table gives the average within-job RMS offset error. The separate estimates after 32 commands improved on the identical uncorrected wait by 62.5 points [41.7, 79.2] and on a single estimate by 58.3 [37.5, 79.2]. At eight commands all 24 trials reached a first pinch and elevation, yet only five completed three closures. Shortening calibration can damage the intended task even when a recognizable grasp survives. True offsets also failed to guarantee success. The diagnostic has no optimality guarantee.

The 32-command option won the development rule on the two heterogeneous laws. Relative to it, using an existing own record immediately changed no completion outcome and saved 30.83 commands [27.54, 32.88] per job. That timing estimate omits the prior support. At these point estimates 12 repeat jobs would repay 350 setup commands if timing and success held and prior work had no value. These are selected, pointwise 95% intervals over only six pairs. A zero empirical difference is particularly uninformative in so few clusters. Longer calibration with the same physical wait even produced two additional failures. This deserves independent testing.

### Confirmation before drawing new devices

Commitment `f6d8cdae3505e6d4` fixes 128 fresh devices in 64 pairs, two fresh task starts per device, all three sign laws, 384 charged supports and 12,288 readouts. Test prior versus current calibration with and without matching the 32-command wait, then separate current estimates versus no correction and versus a common estimate with that same wait. Compare completion and failure-capped actions, for eight tests. Require a sign-consistent 99.375% whole-pair interval and at least five points or 20 commands, respectively. Use 50,000 shared draws and show conservative bounded limits. Include all other probe lengths and the common law as secondary. Reconstruct all assignments on three fixed pairs with an independent driver. No program changes or secondary selection. The projected simultaneous half-width can reach ten points on success and 77 commands on time. A null result would leave smaller effects open.

A logging failure stopped the first pilot launch. We checked equality of the replacement development bank and preserved the original controller. An independent audit subsequently found a difference of less than one millionth of a command from serializing a standard deviation. Repeating that audit at the exact export precision verified all 64 rows and 96 contrasts. The independent physics driver reproduced all 96 designated readouts and six supports. A review question is whether a previous job should receive productive credit when comparing preparation with measurement at startup.

[All pilot cells](../tables/x24_cold_pilot_cells.csv) · [All differences](../tables/x24_cold_pilot_effects.csv) · [Costs](../COSTS.md)

## Does the hand need to settle before it reveals its calibration?

An eight-command probe had hurt completion when the estimator treated tracking error as a permanent offset. One possibility is that the measurement is uninformative until the robot settles. Another is that the movement itself reveals the offset, provided we account for the expected transient. We tested these explanations on 24 fresh development devices. This is a classical system identification diagnostic devised by the researchers. The coding agents never received the response model.

### Independent physical measurement

A nominal simulator supplies the expected finger response to a prescribed legal command and the local sensitivity of that response to small changes in command. We obtained the sensitivities from matched command changes on a single nominal layout. Two additional layouts tested reproducibility. No offset labels or altered devices entered the fit. The acquisition used 99 nominal 32-command probes including both replications. A deployed estimator at one fixed time needs 2,176 bytes of response constants, apart from code and ordinary public command limits.

At time $t$, the displacement of the measured angles relative to the nominal response is approximately the local response matrix times the unknown vector of offsets. We solved that linear system from one observation. This relies on offsets entering at the same point as the public joint commands, sufficient actuator response and a repeatable launch. A diagonal restriction tests if cross-finger terms matter. We also tested subtracting the nominal response without adjusting for sensitivity, a single raw error, the original recent median and a zero estimate. We used no motion of the task object or task outcome to form the estimate.

![Error by measurement time, estimator and measurement noise](../figures/x24_transient.png)

| Commands | Recent error | Nominal subtraction | Diagonal | Full response | Full with 5 mrad noise |
|---:|---:|---:|---:|---:|---:|
| 1 | 151.632 | 38.806 | 2.000 | 0.076 | 16.755 |
| 2 | 150.461 | 25.513 | 0.495 | 0.057 | 9.146 |
| 4 | 145.010 | 11.077 | 0.257 | 0.032 | 6.168 |
| 8 | 36.469 | 2.383 | 0.203 | 0.040 | 5.101 |
| 16 | 6.475 | 0.643 | 0.267 | 0.046 | 4.961 |
| 32 | 6.797 | 0.603 | 0.275 | 0.047 | 4.947 |

Entries are mean per-job RMS error over 16 coordinates, in milliradians, equally weighting the two heterogeneous laws. Each device had a third common-offset condition reported separately. Noise is a diagnostic applied to the last measured packet only, with 128 matched innovations per device and law. The 24 devices remain the independent units. At eight commands the full estimate reduced error by 36.43 mrad [36.00, 36.82] versus recent tracking error and by 0.164 [0.119, 0.208] versus the diagonal version. All 24 paired device means improved on both comparisons. Intervals are pointwise 95% over 20,000 paired device resamples.

### Why one measurement worked, and where it breaks

All 16 response directions were measurable at the first 20 ms update. The ratio of strongest to weakest response was 1.31, but **even the strongest direction had responded by only 0.307 radian per radian of command**. Inverting a weak response amplifies measurement noise. The estimated RMS amplification fell from 3.45 at one action to 1.05 at eight. The nominal responses were exactly identical across all three layouts. No tool contact or physical target saturation occurred during the probes. The exceptional repeatability and known disturbance channel substantially limit extrapolation. This setting could be much easier than a real actuator with uncertain delay, dynamics and sensing.

The primary error screen passed. The earliest passing shorter interval was one action. We are testing whether substituting these estimates actually improves completion and whether it beats simply waiting for the same number of actions. A task benefit is still unestablished. For scientific review, how much of the apparent need for history in this class of devices can be ruled out by a strong model of the first physical response?

[Every estimate and interval](../tables/x24_transient_errors.csv) · [Pair differences](../tables/x24_transient_effects.csv) · [Conditioning and contacts](../tables/x24_transient_response.csv) · [Costs](../COSTS.md)

## Did early command changes help the robot finish?

A tongs program may change hundreds of commands in response to altered contact physics and still get no more work done. In an eight-layout pilot, the standalone group actually finished sooner when the evaluator substituted the first 150 nominal commands. We tested that finding on 128 new starts. **The direction reversed.** With slower contact response, live control earned 35 more completions and saved 47.62 commands per job on average.

### Design and scope

We kept the four standalone and four modular one-hour discoveries fixed and reported historical D4 separately. Each program ran cold on every layout. We recorded its first 150 commands on the same start under nominal physics. Under each of two custom contact settings, the evaluator either passed the program's actual commands through or replaced wrist, fingers or both parts of that prefix. The program still received live measurements at each step and controlled the remainder of its job. Reference commands from a different physical model are an experimental intervention unavailable to the deployed controller. All 1,152 same-physics replays agreed with the original.

Changing the contact time constant for finger geometries from 20 ms to 8 or 30 ms affects multiple collision partners. Control stays at 50 Hz. The slower model permits substantial simulated overlap. The mean sampled peak depth in standalone live control was 14.26 mm there, compared with 8.67 mm under native physics. These are stress tests in simulation. The task criterion and 1,000-action limit are unchanged.

| Role and contact setting | Live wins | Prefix replacement wins | Completion difference, points | Difference in capped actions |
|---|---:|---:|---:|---:|
| Standalone, 8 ms | 501/512 | 503/512 | −0.39 [−2.73, 1.95] | +3.52 [−12.79, 20.06] |
| Standalone, 30 ms | 410/512 | 375/512 | +6.84 [0.39, 13.28] | −47.62 [−91.63, −3.17] |
| With motor, 8 ms | 504/512 | 503/512 | +0.20 [−1.17, 1.76] | −1.76 [−13.63, 8.79] |
| With motor, 30 ms | 512/512 | 510/512 | +0.39 [0.00, 1.37] | −2.45 [−9.90, 0.75] |

Differences are live minus both-channel replacement. A negative time difference means live control was faster. Failures cost 1,000 actions. The eight primary intervals use 50,000 paired whole-layout resamples at 99.375%, with the same four files per role in each draw. The slow standalone comparison crossed both registered materiality thresholds (five points or 35 actions) and both intervals exclude zero. The other six comparisons did not pass. The secondary conservative limits for the slow standalone contrast include zero, from −22.85 to +35.73 points and −338.08 to +248.42 commands. The bootstrap result is sensitive to the uncertainty method. No inference across future coding agents is justified. The earlier pilot's higher trigger for proceeding to a larger sample is separate from these decision rules.

![Comparing only-live to only-replacement completions within each file](../figures/x24_action_rescue.png)

### Why averages conceal different failures

Under slower response, 318 standalone pairs succeeded in both conditions, 92 only live, 57 only after replacement and 45 in neither. DS82, DS83 and DS84 gained 17, 17 and 10 completions respectively. DS85 lost nine. Live wrist control alone compared with replacing the wrist was worth 4.69 points [0.39, 8.98]. The corresponding finger-only difference was 2.54 [−0.39, 5.47]. These are descriptive pointwise 95% intervals. In modules, replacing the finger portion left every action unchanged in both stresses. All complete replacements changed some applied command on all 2,048 custom-model comparisons in the two groups. A changed command by itself is weak evidence of useful feedback.

We inspected the first opposite outcomes among the three layouts fixed for independent replay. On DS82, live control achieved a third closure at command 300, lift at 317 and completion at 346. Replacing the wrist or both parts prevented even one closure. Both versions first contacted the tool at the sampled command 126. The longest sampled contact run fell from 116 to 41 commands. The opposite failure arose on DS85. The live program retained sampled contact for 894 consecutive commands and raised the tool by 283 mm but reached only two closures. Replacing the wrist allowed a third at 187 and completion at 241. The task requires repeated functional manipulation. Contact duration and lift alone can be misleading.

A question for review is which part of the early signal the motor uses. Applied commands under substitution diverged after 52 steps on both examples, well before the first sampled finger-to-tool contact. Other contacts and the robot's own motion may have driven this response. We are checking the sequence at 2 ms resolution. This result concerns online feedback under altered simulated physics. No persisted record was used.

[All 110 conditions](../tables/x24_contact_action_cells.csv) · [All 88 comparisons](../tables/x24_contact_action_effects.csv) · [First changes, zero-based indices](../tables/x24_contact_action_timing.csv) · [Costs](../COSTS.md)

## Can a motor act on just one measured response?

A strong classical baseline should test the need for a stored calibration. The identification study found that the very first change in measured finger position was informative if we accounted for normal motion. An accurate estimate could still introduce delay, move the hand to a poor launch state or have no consequence for task success.

We ran the unchanged historical D4 with the response map fitted using only legal command variations on a nominal simulated hand. The map was fixed before the new 12-device development sample. Each device contributed the common-offset control, a balanced sign pattern across fingers and a balanced pattern within fingers. One paid 350-command support and one new production layout per device and pattern. The task ends on official success with a maximum of 1,000 commands including all startup measurements. None of 792 production runs produced an invalid command. No official task output, hidden offset, object state or contact information entered the motor. The true-offset rows are separate evaluator diagnostics.

### What happened under the two mixed sign patterns?

| Startup measurement | Completed out of 24 | Mean actions with failures charged at 1,000 | Mean RMS error in mrad |
|---|---:|---:|---:|
| Wait one command, no correction | 3 | 904.04 | 91.66 |
| One command, raw tracking error | 0 | 1,000.00 | 166.36 |
| One command, nominal response inverse | 21 | 326.04 | 0.16 |
| One command, true offset | 21 | 325.96 | 0 |
| One command, response inverse with 5 mrad noise | 16 | 486.46 | 16.54 |
| Eight commands, recent tracking error | 9 | 713.63 | 36.17 |
| Eight commands, response inverse | 22 | 299.88 | 0.09 |
| Eight commands, response inverse with 5 mrad noise | 22 | 300.21 | 5.24 |
| 32 commands, recent tracking error | 24 | 260.96 | 6.67 |
| Earlier support, first reading used immediately | 21 | 325.08 | 0.16 |
| Earlier support, late readings used immediately | 23 | 260.88 | 6.67 |
| Another device's first reading | 5 | 839.17 | 139.81 |

Figures exclude earlier setup time in the three prior-record rows. All three pay a full 350 commands outside the job. The 24 jobs contain only **six independent exchange pairs**. All intervals below are pointwise 95% from 20,000 whole-pair resamples. The common-offset results and remaining interventions are included in the tables.

* After one command, the response estimate gained 75.00 points [58.33, 91.67] over the identical wait without correction. At eight commands it gained 79.17 points [62.50, 95.83] over waiting and 54.17 [41.67, 66.67] over the raw recent residual.
* A 5 mrad independent error on the estimator's single input packet cost 20.83 points [8.33, 33.33] at one command. At eight it cost zero on average [−12.50, 12.50], with one loss and one gain. The motor still receives healthy measurements. This tests a noisy calibration reading only.
* In all 36 comparisons across all patterns, the measured first finger packet and inferred offset were identical between the earlier and current starts. After the same one-command preamble, every input, raw motor output and issued action sequence matched. With immediate access to the earlier first reading, the mean saving was 0.96 commands [0.75, 1.13] on the mixed conditions, with no observed success gain. Exchanging that prior reading cost 66.67 points [58.33, 75.00]. Large exchange harm can coexist with a readily replaceable record.
* The one-step full estimate had much less error than the slower 32-step tracking estimate, yet it lost three completions and 65.08 commands per job [0.42, 130.00] on this small panel. All three failures were on the across-finger sign pattern and reached elevation and two pinches. Within each finger, the one-command correction completed 12/12. True correction at the same handoff failed on the same starts. One layout reached its first two pinches by command 185 and lift by 207, then failed to execute the third by 1,000. Timing, saturation and contact can matter after identification. The simpler diagonal response also matched the one-step success count despite higher error.

The study passed its prespecified .65 completion and .20 advantage over waiting at both durations. It shows a classical one-shot alternative on repeatable simulation starts. It gives no evidence that an autonomous model discovered the response map. It also leaves open whether the gain survives less predictable actuator dynamics.

[Every control](../tables/x24_transient_control_pilot_cells.csv) · [All paired differences](../tables/x24_transient_control_pilot_effects.csv) · [Prior records](../tables/x24_transient_control_pilot_support.csv) · [Costs](../COSTS.md)

### New distribution locked before sampling

Under commitment `06f2f52d634da5ab` we will use 128 new devices in 64 pairs. Each of the 16 finger offsets will be an independent uniform draw from ±.15 radians. This breaks the shared magnitude and balanced sign structure without expanding the individual ranges. Each device receives a distinct 350-action calibration, two production layouts and all 22 unchanged treatments. There are 5,632 production assignments. No retuning or reranking. The first, middle and final pairs require direct independent replay of every treatment and official outcome.

Eight primary success differences compare each response duration with its uncorrected preamble, eight with its recent residual, one with eight, immediate prior with current one, immediate prior with exchanged prior, and both clean estimators with their noisy counterparts. Require at least five points absolute and a sign-consistent 99.375% interval from 50,000 synchronized whole-pair draws. Also report conservative bounded limits. Separate the gain from an earlier launch from the gain from a different record by inserting the prior estimate after the same one-command preamble. We will check action identity when supplied estimates agree. No scores before the independent checks.

For review, should we evaluate the memory of a controller against the best available short measurement when this requires extra knowledge of a nominal model? We retain its nominal acquisition and storage costs separately.

## Independent test of equal-magnitude errors with different signs

**The eight programs lost more than 60 percentage points when only the relationship between errors changed.** Much of the loss was recoverable on the historical motor. Retention failed to improve reliably over clearing the record in either stress condition.

We ran the frozen design on 128 new devices, each with one 350-action support per shifted law and two separate production starts. Each coordinate had the same marginal uniform offset within ±.15 radians. Within a device the absolute offset was matched across all 16 channels and all three laws. The by-finger condition assigned opposite signs to two of four fingers. The within-finger condition assigned two signs of each kind inside every finger. Equal norms refer to the requested perturbation before actuator limits. Each program had originally been discovered under a common offset. Production used ordinary robot measurements and the native 1,000-command deadline with no score feedback. The evaluator alone used the true offsets for the informed reference.

![Completion falls as the sign pattern changes](../figures/x24_offset_laws.png)

| Production completions | Common | By finger | Within finger |
|---|---:|---:|---:|
| Own record, 8 files | 2,043/2,048 | 751/2,048 | 731/2,048 |
| Reset, same files | 2,043/2,048 | 765/2,048 | 720/2,048 |
| Exchanged record | 1,227/2,048 | 668/2,048 | 580/2,048 |
| D4 with no correction | 32/256 | 64/256 | 66/256 |
| D4 with one estimate | 202/256 | 61/256 | 60/256 |
| D4 with 16 estimates | 213/256 | 210/256 | 235/256 |
| D4 with exact offsets | 203/256 | 202/256 | 230/256 |

Unshifted success was 2,044/2,048 across discoveries and 236/256 for D4. The two classical estimates use the same measured support trajectory. D4's informed comparison has no measurement cost. The estimate can outperform the informed correction on a finite sample. Legal target limits and contact outcomes complicate the relation between parameter accuracy and task success.

### All eight primary contrasts

| Difference in completion points | By finger | Within finger |
|---|---:|---:|
| Loss from common to mixed, own record | +63.09 [56.35, 69.53] | +64.06 [57.91, 69.82] |
| Own minus reset | −0.68 [−1.86, 0.49] | +0.54 [−0.54, 1.66] |
| Own minus exchanged | +4.05 [0.83, 7.47] | +7.37 [3.71, 11.04] |
| D4 per axis minus scalar | +58.20 [47.66, 68.36] | +68.36 [58.20, 78.13] |

The registered rule required a gain of at least five points with a positive lower endpoint. Five contrasts passed. The by-finger exchange comparison fell short on size. We used 50,000 paired resamples of the 64 complete exchange pairs, retaining layouts, laws and files, with Bonferroni intervals of 99.375% each. Conservative bounds using bounded outcomes also exclude zero for both losses and both D4 improvements, with lower limits of 24.00, 25.18, 18.23 and 30.45 points respectively. They include zero for all four memory comparisons. The sample measures physical variation for these files. It cannot establish a probability of rediscovering a particular strategy.

### Failure analysis

Under within-finger changes, 1,296 retained jobs reached a first pinch, 813 reached three and 731 finished. Elevation alone occurred in 1,278. Across the eight programs the retained success range was 7.03% to 79.69%. Relative to reset, the record rescued 45 jobs but broke 34. The corresponding counts under by-finger changes were 42 and 56. No invalid job or support explains these losses. Whether a stored number is informative depends on the error pattern the motor needs to correct. A destructive exchange under one law is weak evidence that the correct record adds operational value there.

For review, should joint-level perturbations enter future discovery contracts? These are custom stress cases. We have no estimate of their hardware prevalence. The data establish extrapolation failure under a changed correlation pattern. A fresh agent could learn an appropriate representation if exposed to that variation. The classical solution uses prior knowledge of the affected channel and an inherited motor. [Conditions and physical stages](../tables/x24_offset_cells.csv) · [All paired effects and conservative intervals](../tables/x24_offset_effects.csv) · [Support work and timing](../tables/x24_offset_support.csv) · [Costs](../COSTS.md)

## Did the hand react before touching the tool?

We replayed the 90 archived paths from the first audited layout at the 2 ms physics resolution, checking every controller input, command sequence, task event and official outcome. The key timing comparison uses live control in the eight hour-budget files. We included D4 as a separate physical check. A contact counts only when it activates a solver constraint. Command onset here requires a change exceeding 0.00001 in at least one physical coordinate, allowing equivalent quaternion signs.

Under both altered contact settings, all four standalone controllers first touched part of the surrounding scene with their fingers. All four then changed a command before any finger contacted the tool. The four modules and D4 first touched the tool, and no module changed its command before that contact. Under the slow condition the median first finger-to-tool time was 2.299 s for the four standalone programs and 1.476 s for the four modules. This single layout cannot support an uncertainty estimate across layouts. The intervention changed contact with multiple surfaces. The evidence rules out a solely digit-to-tool explanation of those four early responses. It leaves the influence of support surfaces on later success unresolved.

The two opposite outcomes in the previous audit illustrate why grasp length is inconclusive. On the file helped by live control, simultaneous contact by at least two digits lasted up to 844 ms live and 164 ms with the nominal prefix. On the file hurt by live control, that contact lasted 16.486 s uninterrupted despite failure. We will vary early contact physics and early action replacement separately on 16 fresh development layouts. Can the approach determine failure before the first pinch? [Aggregate timing and contact statistics](../tables/x24_contact_onset.csv) · [Cost](../COSTS.md)

## How much did prior calibration save on new devices?

A controller can lose many jobs with the wrong record and still need no earlier experience to complete them. To separate dependence on the right calibration from the value of saving it, we compared a stored estimate with one made during the start of the current job. Both drove the **same historical tongs motor D4**. The device offsets remained fixed. No learning program was generated in this experiment.

### Design

We charged one 350-action setup to the stored alternative. The other spent 32 of the 1,000 production commands on measurement each time. That duration was selected on a separate six-pair pilot. We used 128 new devices in 64 independent pairs, two fresh starts on each, and both mixed sign patterns for 512 matched outcomes per condition. We retained the common-offset condition and the other durations as secondary checks. The single and per-axis estimators received the same joint readings. The motor always started from the actual pose after measurement, without restoring consumed time or state. True offsets were available only in the diagnostic reference. All sixteen setups were evaluated and no output was invalid.

![D4 success and production actions by procedure](../figures/x24_cold_hand.png)

The stored and fresh estimates each completed **447 of 512** production jobs. They agreed on 442 successes and 60 failures. Each helped on five of the remaining ten. A record from the paired device completed just 98 jobs. The 349 additional completions over the wrong record measure the importance of matching the calibration. They do not establish a completion advantage over measuring again.

| First treatment minus second | Completion difference, points | Production commands |
|---|---:|---:|
| Prior immediately vs current 32 | 0.00 [−1.76, 1.56] | −27.85 [−40.00, −13.67] |
| Prior after the same 32 vs current 32 | +0.59 [−0.98, 2.15] | −4.45 [−16.06, 7.11] |
| Current 32 vs waiting 32 without correction | +62.30 [52.54, 71.48] | −459.55 [−527.49, −387.35] |
| Current 32 vs scalar estimate at 32 | +61.72 [51.95, 71.09] | −455.19 [−524.28, −383.11] |

We used 50,000 joint resamples of complete device pairs with 99.375% intervals for each of eight primary outcomes. Positive completion favors the first condition. Negative cost means fewer commands, counting failures at the limit. A material difference required a sign-consistent interval and at least five completion points or 20 actions. Five outcomes passed. Four also passed the conservative bounded-outcome check. The 27.85-command saving from using the previous estimate immediately was the exception. Its conservative interval for prior minus fresh was −430.66 to +381.31. A null completion difference cannot establish exact equivalence.

### What broke when the probe was shorter?

With 8 actions the same per-axis procedure reached first closure on 486 starts, lift on 471, three closures on 189 and success on 175. Giving that same preamble the saved estimates instead restored 454 successes. The mean RMS correction error with fresh measurements fell from 36.17 mrad after 8 commands to 6.47 after 16 and 6.78 after 32. The 16-command procedure completed 446 starts and averaged 342.78 actions per job. The descriptive 16-action result suggests a strong shorter alternative. It did not replace the registered 32-action comparator. Timing and estimator quality both matter. An estimate that models the initial motion more accurately may require even fewer observations.

The matched production comparison excludes the prior setup. With 350 actions charged once and no other setup or failure penalty, the point estimate crosses the setup cost at the thirteenth production job. That arithmetic assumes repeated tasks on the same device with no intervening drift. It does not establish a universal break-even volume. For scientific review, how should we charge for a change of mount or a single failed manipulation? A secondary cost analysis will vary both.

[All 64 cells](../tables/x24_cold_cells.csv) · [96 contrasts](../tables/x24_cold_effects.csv) · [Eight primary decisions](../tables/x24_cold_limits.csv) · [Compute](../COSTS.md)

## How much information is in the first 20 milliseconds?

The earlier completion tie left open a stronger alternative to memory. If the same physical response recurs at every start, a controller may calibrate during its first action. We tested a **classical identification procedure** on the historical D4 motor. We also tested its limits in two separate development studies. None of these procedures was found by the original discovery agents.

### Independent offsets on 128 unseen hands

The previous perturbations shared a magnitude across all fingers. Here each of the sixteen target offsets was drawn independently between −0.15 and +0.15 radians. The marginal range stayed the same. Each hand had one 350-action setup and two new production starts. We kept every one of the 22 prescribed conditions. Every measurement made during production counted toward the 1,000-action limit. Only the evaluator knew the offsets. No warnings about invalid policy outputs were recorded in the 5,632 assignments.

The response model estimates which offset would explain a measured movement, accounting for how far a nominal finger would already have moved. A naive residual instead compares the measured angle with the requested angle. These two calculations differ most while the hand is still moving.

![Completion under different available measurements](../figures/x24_new_hand.png)

| Primary contrast | Gains / losses in 256 starts | Difference in completion, points | Adjusted interval |
|---|---:|---:|---:|
| Response at 1 vs no correction at 1 | 183 / 0 | +71.48 | [62.11, 80.47] |
| Response at 8 vs no correction at 8 | 179 / 0 | +69.92 | [59.77, 79.69] |
| Response at 8 vs tracking residual at 8 | 141 / 6 | +52.73 | [42.58, 62.89] |
| Response at 1 vs response at 8 | 4 / 1 | +1.17 | [−1.17, 3.52] |
| Stored first reading used immediately vs response at 1 | 3 / 2 | +0.39 | [−1.95, 2.73] |
| Stored first reading vs another hand's reading | 192 / 2 | +74.22 | [64.84, 82.81] |
| Clean vs noisy at 1 | 56 / 5 | +19.92 | [12.50, 27.34] |
| Clean vs noisy at 8 | 7 / 6 | +0.39 | [−3.52, 4.69] |

We used 50,000 shared bootstrap draws of 64 complete device pairs. Each primary interval has nominal coverage 99.375% across a family of eight. Five contrasts passed the five-point rule with a directionally consistent interval. In the more conservative bounded sensitivity analysis, the one-command noise contrast spanned zero. The other four large contrasts retained positive lower limits. None of these intervals measures variability across synthesized algorithms.

**A direct mechanism check.** On all 256 starts, prior and fresh first readings produced identical input packets and identical estimates. Applying the prior after the same single action also gave identical action sequences. Thus the observed one-job difference between immediate reuse and measuring again arose entirely from the timing intervention. A large loss from swapping records is compatible with negligible value from carrying the right measurement forward. The experiment uses a repeatable simulated home posture and clean dynamics. It does not establish equivalence on a physical hand.

The response estimate at one command had 0.11 mrad mean per-hand RMS error. With independent 5 mrad error on the estimator’s last reading, completion fell from 228 to 177. Waiting eight commands recovered 224 successes even with that noise. This is a single noisy measurement, with normal motor observations afterward. The noisy eight-command and one-command comparison gained 18.36 points [13.67, 23.44] in a secondary paired analysis. Exact compensation at one command gave 225 successes and the 32-command tracking residual gave 231. Greater accuracy did not guarantee more completions.

[All conditions](../tables/x24_independent_cells.csv) · [All paired differences and conservative bounds](../tables/x24_independent_effects.csv) · [Identity audit](../tables/x24_independent_identity.csv) · [Setup and repeated jobs](economic_analysis.md)

### How much did the first command matter?

On eight new development hands, can the eight one-hour programs use their ordinary first movement to calibrate? An external estimator read the first commanded target and joint response. The controller kept its own actions and feedback from command two onward, with an added offset correction. A guarded version kept the first finger targets 0.15 radians inside the allowed range. This prevented hidden offsets from clipping at the first command. The hand still moved. We measured the two mixed sign patterns together, with 128 assignments per condition across the eight programs. D4 ran separately and had no effect on the stopping rule.

| Intervention | Completed | Reached one pinch | Reached three pinches |
|---|---:|---:|---:|
| Original motor | 45 | 80 | 54 |
| Ordinary motion and estimated correction | 52 | 81 | 56 |
| Guard alone | 45 | 80 | 54 |
| Guard and estimated correction | 77 | 100 | 79 |
| Guard and known correction | 114 | 125 | 117 |

The guarded estimate gained 25.00 points [16.41, 32.81] over the guard alone. It remained 28.91 points [22.66, 35.16] below guarded correction with known offsets. First-step clipping fell from 3.91% of joint commands to zero. The estimate still had 42.60 mrad error. Guarding helped but left the motor far from the conditions in which the response model was fitted. Recentring reduced estimation error a further 8.57 mrad while completion fell 2.34 points [−5.47, 1.56]. Under a common offset the guarded estimate actually reduced success from 64/64 to 38/64. The extra correction can interfere with a competent controller.

We stopped this variant because 60.16% fell short of the 70% screen, despite clearing the 20-point gain threshold. Intervals are descriptive from 20,000 whole-device resamples. Eight devices do not support a broad claim about motors. Both drivers agreed on all 378 assignments selected for replay.

[Stages and clipping](../tables/x24_motion_cells.csv) · [Paired motion effects](../tables/x24_motion_effects.csv)

### Why a shared estimate can fail

On the earlier 128 hands with equal magnitudes, every one of the 3,072 stored records across eight programs and three sign patterns contained one number. All 1,024 common-offset records were within 5 mrad of the true signed bias. We asked what would happen **if** that number were applied equally to every joint. This reading of memory is a diagnostic assumption. A scalar could encode other information.

For physical offsets $v_i$ with average $\bar v$ and shared estimate $m$, the average squared residual is $\mathrm{Var}(v)+(m-\bar v)^2$. With balanced signs the mean is zero. A common subtraction can then only leave the RMS unchanged or increase it. The implied increase over zero correction was 20.52 mrad [18.37, 22.63] with signs grouped by finger and 23.91 [21.33, 26.44] with signs changing within fingers. The increase held in every one of the 64 pairs. Actual retained versus reset performance differed by −0.68 points [−1.56, 0.20] and +0.54 [−0.24, 1.32]. The identity does not establish how those programs used memory.

At magnitudes above 0.10 radians, completion fell to 18.90% and 18.29% on the mixed laws, versus 99.70% under common errors. These are descriptive slices of an existing experiment. The mechanism check was specified after the development screen and before the independent results were opened. It adds no independent devices.

[Stored records and magnitude strata](../tables/x24_scalar_records.csv) · [Paired record and task effects](../tables/x24_scalar_changes.csv)

### What if actuator response is also unknown?

The first reaction depends on both the target offset and the strength of the servo. With 16 readings, 16 offsets and one unknown common gain, a single packet need not identify the 17 unknowns. We tested 24 new simulated devices with nominal gain, one shared gain, or independent gains between 0.8 and 1.2 times nominal. This is a custom stress test. It does not estimate hardware tolerances.

First-command error rose from 0.11 mrad at nominal gain to 33.26 mrad with a shared gain and 42.33 mrad with independent gains. In 21 of 24 shared cases at least two of 41 candidate gains explained the first packet with in-range offsets in the approximate response model. The mean RMS separation of the extreme solutions was 26.86 mrad [18.38, 36.09]. For independent gains the shared model had no feasible solution on 15 hands. The test concerns approximate solutions, without asserting exact physical indistinguishability.

![Effects of fitting one gain under two response laws](../figures/x24_response_shift.png)

With 5 mrad independent noise throughout measurement, fitting one common gain to the history reduced error by 15.37 mrad [8.81, 22.40] at command two and 5.08 [4.11, 6.23] at command eight under shared variation. When the gains varied independently the same fit **increased** error by 6.52 [4.02, 9.34] and 7.33 [6.58, 8.07]. Sixteen paired noise histories per hand remain repeated measurements. Intervals resample 24 hands, 20,000 times. No task completion was scored here.

The screen cleared both the 10 mrad degradation and 5 mrad recovery criteria. Test whether the response history can identify individual gains and whether waiting or changing the measurement motion is cheaper. A fresh physical control test is needed before attributing practical value to an estimator. Reviewers should ask whether motion near joint limits, unknown response, or conflicts with a motor's own calibration explain most failures when using the first movement.

[Estimator errors](../tables/x24_servo_estimates.csv) · [Matched effects](../tables/x24_servo_effects.csv) · [Ambiguity](../tables/x24_servo_ambiguity.csv) · [Measurement costs](../COSTS.md)

## When does a change in finger contact matter?

We altered the contact response of the twenty finger collision geometries on 16 new tongs layouts for all four one-hour standalone programs. The change from 20 to 30 ms refers to the finger setting. Effective contacts depend on the other colliding surface. At the end of command 70 we either switched settings or continued with the original one. A second intervention on persistently slower physics substituted the same controller's nominal commands during the first 70 actions, the next 80, or both. The controller still received its actual measurements. These are causal diagnostics under a custom simulator intervention. No frozen file or task criterion changed.

| Intervention | Completions out of 64 | Three pinches | Lift |
|---|---:|---:|---:|
| Native | 64 | 64 | 64 |
| Slower through 70 only | 63 | 63 | 64 |
| Slower after 70 only | 48 | 50 | 57 |
| Slower throughout | 55 | 55 | 62 |
| Slower throughout, replace commands 1 to 70 | 49 | 52 | 55 |
| Slower throughout, replace commands 71 to 150 | 53 | 55 | 60 |
| Slower throughout, replace commands 1 to 150 | 51 | 52 | 56 |

Compared with slowing only after 70, slowing throughout gained 10.94 points [−3.12, 25.00]. Compared with slowing only through 70, it lost 12.50 points [3.12, 21.88]. The interaction was +12.50 [−1.56, 26.56]. These directions suggest that an earlier physical change could sometimes mitigate a later one. The estimates vary substantially across programs. For the first of the four files, continuously slower response beat the late change by seven completions. In the other three combined the difference was zero.

Under slower physics, keeping live commands in the first 70 actions gained six completions over replacing just those actions. Nine jobs improved and three worsened. The mean difference was 9.38 points [1.56, 18.75]. Replacing only commands 71 to 150 lost two completions, with a difference of 3.12 points [−9.38, 15.62]. All intervals use 20,000 whole-layout resamples and are descriptive.

Every program touched the table first. In all 64 comparisons the first materially changed command occurred after table contact and before tool contact. But in **two cases** the finger had already reached the tool by action 70. Those cases stay in the denominator. We cannot describe the entire first interval as tool-free. The separate replay recovered all 84 selected trajectories, including the collision partners and timing. No command was invalid.

[Individual motor outcomes](../tables/x24_approach_cells.csv) · [Signed timing effects](../tables/x24_approach_effects.csv) · [Resources](../COSTS.md)

### Independent contact replication

Commitment c46678bd0f44b3af fixes 256 new layouts and all 7,168 physical assignments before sampling. Use the same four frozen files and all seven interventions. Six primary completion contrasts compare continuously slower with each singly changed interval and their interaction, then all live with each single nominal command substitution and the corresponding interaction. Each interaction is the sum at the two opposite extremes minus the two single changes. Preserve every crossing of tool contact and the time cutoff. Inspect phases and leave-one-program-out sensitivity. Failures incur the 1,000-command limit.

For each effect resample whole layouts with all files together 50,000 times. Require at least five percentage points in magnitude and two-sided 99.1667% limits excluding zero. All claims condition on these four files. Reconstruct the first, 128th and last layouts independently and recompute the aggregate tables by a second method. Defer if the main workload projects above 50 minutes on 12 cores or fewer than four hours remain. A question for review is whether a sudden material change during an established contact introduces a separate transient that limits physical interpretation.
