# Which parts of a successful motion are necessary?

## Timing on the current attempt

With tablet pose errors, current finger-based timing passed 109/160 strict checks versus 67/160 with timing borrowed from another run. The paired gain was 26.25 percentage points (95% interval 18.75 to 33.13). The advantage was concentrated under persistent bias. Under framewise noise the strict gain was 5 points with an interval spanning zero. All three schedules passed 80/80 clean layouts. [Matched timing test](dex11_tapping.md)

## Which state measurements matter?

With external state at 0.5 Hz, the frozen hammer program achieved 29/64 loaded strikes. Correcting height alone at one decision gave 64/64. Updating every hammer field except height gave 4/64. A wrist-based height estimate also gave 64/64 and needed no extra external reading. Across 50 paired layouts, removing information about a push from the camera pose increased residual error by 0.331 mm (95% interval 0.316 to 0.347). Every two-handed trial still passed the physical screen. [Matched interventions](dex11_selective_feedback.md)

## Two arms, two different questions

Do both arms contribute to success? Does the controller require updated object readings? We originally expected both command streams to matter in microwave, Hanoi and photography, where both hands made contact in distinct roles. We also expected right-hand-only replay to work in tablet and assembly. These are exploratory predictions made after the first nominal contact audit and before the interventions.

We replayed the same commands on the first 20 matched starts for each frozen two-arm program. We replaced one arm’s command stream by its initial configuration while the other continued its recorded motion. The normal replay reproduced all 100 outcomes and every measured pose to within numerical tolerance. The remaining arm could not replan.

| Task | Unchanged replay | Hold left still | Hold right still |
|---|---:|---:|---:|
| Assembly | 20 | 20 | 0 |
| Tablet | 20 | 20 | 0 |
| Microwave | 20 | 0 | 0 |
| Hanoi | 20 | 0 | 0 |
| Photography | 20 | 0 | 0 |

Each entry is out of 20. A 20/20 result has a 95% Wilson interval of 83.9% to 100%. A zero has an interval of 0% to 16.1%. For three tasks, suppressing either arm caused all 20 starts to fail, above our descriptive threshold of ten losses. This shows that those recorded motions need actions from both arms. A different policy might accomplish the task using one. Immobilizing an arm can also cause physical interference. One microwave ablation produced a 12.4 mm peak contact depth.

## Object updates have a different effect

The initial object state can be essential even when later readings add little. The table reports the first completed set of five previously frozen policies on their first 20 matched starts. The continuing feedback arms use live robot state throughout. The initial-scene ablation holds all other readings, including articulation, at their initial values. The delayed observation is 100 ms old. The wrong scene supplies contemporaneous object readings from another episode. The transferred commands came from that same donor.

| Task | Full | Initial scene only | 100 ms delay | Wrong scene | Transferred commands |
|---|---:|---:|---:|---:|---:|
| Bucket | 20 | 20 | 20 | 10 | 10 |
| Assembly | 20 | 0 | 20 | 0 | 0 |
| Hammer | 20 | 0 | 20 | 1 | 1 |
| Microwave | 20 | 20 | 20 | 1 | 1 |
| Water | 20 | 8 | 20 | 5 | 5 |

* The microwave motion needs both sets of arm commands. Fixing the object readings after initialization produced no command differences above 0.000001 on any start. Substituting an unrelated scene or its commands lost 19 of 20 successes. This is consistent with tailoring the motion to initial geometry.
* Bucket commands changed on all 20 starts without any loss in the native score. Action dependence alone is weak evidence of useful correction.
* Assembly and hammer lost all successes with the initial scene alone. Water lost 12 of 20, a decrease of 60 percentage points with a 95% paired interval of 40 to 80 points. All three remained successful with delayed readings. A few well-timed measurements might suffice.
* A temporary observation error during commands 100 through 149 changed no actions above the diagnostic threshold for these five programs. This intervention provides no evidence of recovery. The time window could miss every important observation.

Both full execution and exact same-scene playback reproduced every original result. We used 10,000 bootstrap samples of matched starts. Wrong-scene and command donors swap within ten nonoverlapping pairs per task, so their paired intervals resample donor pairs. Individual Wilson intervals are descriptive for those dependent conditions. Uniform differences give degenerate bootstrap intervals. The other six task families remain outside this first feedback table. These results use one program per task and no family-wide error guarantee.

The arm intervention used 255,407 control steps and 2,628.6 CPU seconds. The five-task observation study used 689,239 control steps and 7,552.7 CPU seconds, including its replay checks. Separate audits are excluded. No accelerator or extra paid model service. Discovery inference costs remain unknown.

Next we will vary the refresh rate and isolate measurements before and after grasp. Does object feedback matter under actual physical disturbances? Should a successful coordination benchmark require evidence from an intervention on both arms in addition to the native task outcome?

[Arm outcomes](../tables/dex11_arm_roles.csv) · [Paired observation interventions](../tables/dex11_feedback.csv) · [Hand roles and task wording](dex11_wording.md)

## Complete observation experiment across all eleven tasks

How much does success depend on information acquired after the first action? We expected updated scene information to matter most when the controller must relocate a moving object. We finished the original six tasks and the registered extension to the other five. The combined evidence supersedes partial counts for this same intervention. Each frozen first policy receives the first 20 of its existing nominal evaluation starts under nine conditions. Within a condition each task has equal weight.

![Matched observation interventions and discovery checkpoints](../figures/dex11_time_feedback.png)

Holding all nonrobot readings at their initial values reduced native completion from 220/220 to 75/220. Delaying them by five commands preserved 220/220 even though actions changed on 200 starts. The 65.9 point loss under frozen readings had a conditional paired 95% interval of 63.2 to 68.6 points. Holding poses while continuing articulated readings produced the same 75 successes, case by case. Bucket, microwave and Hanoi each retained 20/20 with initial readings alone. Only microwave had no detectable action change under this substitution. Bucket and Hanoi both changed commands on every start. The experiment preserves live robot readings throughout those tests.

| Intervention | Completions | What it controls |
|---|---:|---|
| Full feedback | 220/220 | Repeated controller execution |
| Own actions replayed | 220/220 | Matched deterministic playback |
| Five-command delay | 220/220 | 100 ms of nonrobot latency |
| First sample only | 75/220 | No new nonrobot data |
| Frozen poses | 75/220 | Articulated readings still live |
| Different scene | 45/220 | Synchronized nonrobot readings from donor |
| Donor actions | 46/220 | Open-loop playback from a different start |
| Constant example | 28/220 | Robot-only input plus fixed substitute scene |
| Temporary corruption | 206/220 | 10 mm and 10° on commands 100–149 |

The apparent one-case difference between donor controls conceals five discordant starts. All five were mouse trials, two won by donor readings and three by donor actions. Their agreement on the other tasks does not establish that the policies ignore robot state. A constant scene is a deployment intervention and can be internally inconsistent. Independent discovery under restricted sensing is a separate control.

Only tablet, mouse and Hanoi changed commands under the temporary error. Among these 60 trials, 46 ended successfully. Tablet fell to 6/20. Mouse and Hanoi retained 20/20 each. Final completion after an action change does not establish active recovery. A future intervention should measure departure from the task trajectory, then return. Which tasks truly require frequent feedback, and which require only occasional reliable observations?

We count action differences over 0.000001 in any component. Timing, failures, command changes and pointwise 95% Wilson limits are available by task. Resampling uses 10,000 draws within each task, pairing the two directions of donor exchange. Descriptive bounds condition on eleven programs and have no family-wide error guarantee. Perfect outcomes have degenerate bootstrap bounds. Each 20/20 task has a Wilson interval of 83.9–100%. Checkpoint testing used 40 distinct files on 640 starts, 519,710 control steps and 5,619.2 worker CPU seconds. Feedback testing used 1,980 replays, 1,481,852 steps and 15,730.7 worker CPU seconds. Each count is incremental to the original discovery and release tests.

[Task results](../tables/dex11_feedback.csv) · [Paired disagreements](../tables/dex11_feedback_pairs.csv) · [Equal-task summaries](../tables/dex11_feedback_summary.csv)

## Feedback under applied force

All 400 hammer and Hanoi runs passed with or without the tested correction. The stronger pulse added 0.79 mm of placement benefit in Hanoi but made the hammer correction 0.32 mm worse after subtracting its nominal effect. See the [paired physical tests](dex11_disturbances.md).

## When does a stale measurement stop being useful?

With object readings at 2 Hz, tracking the peg with the moving wrist recovered 50/50 physical insertions from 0/50 with stale poses. Updating position alone produced two official successes and one physically verified insertion.

![Assembly error on fixed reference paths and physical insertions under eight observation conditions](../figures/dex11_peg_motion.png)

### Question and design

The first assembly program, E03, moves the peg with the right hand and leaves the tray on the table. Sparse measurements had disrupted this program. We asked whether its decision times require fresh object measurements or whether an estimate between readings would suffice. A four-layout pilot motivated an independent test. Those four layouts are excluded.

For 50 new layouts we kept the 50 Hz robot stream. At reset the entire object pose was available. Sparse channels received their next measurement on one of 25 clock phases and then every 25 commands. Each phase was assigned twice. The eight conditions used identical layouts and phase assignments. A label such as “hold tray only” means the peg measurements remain at full rate. In the movement conditions, we used the measured wrist motion to estimate changes in peg pose since its last reading. We held the tray between samples. No contact signal or task progress entered the estimator. This was a researcher-designed addition to a frozen controller. We checked the delivered byte streams and independently reconstructed the transformations using rotation matrices.

| Input | Lifted | Entered mouth | Official | Verified insertion |
|---|---:|---:|---:|---:|
| Full feedback | 50 | 50 | 50 | 50 |
| Hold both poses between readings | 50 | 0 | 0 | 0 |
| Hold peg only | 50 | 1 | 0 | 0 |
| Hold tray only | 50 | 50 | 50 | 50 |
| Follow the right wrist | 50 | 50 | 50 | 50 |
| Follow the left wrist | 50 | 0 | 0 | 0 |
| Update peg position only | 50 | 8 | 2 | 1 |
| Update peg rotation only | 50 | 0 | 0 | 0 |

The primary contrast improved by 100 points. All 50 paired differences were +1. Resampling whole layouts 10,000 times gives [100, 100] points because the observed signs never vary. The individual Wilson intervals are 92.9–100% and 0–7.1%. Neither supports population certainty. The prespecified 50-point recovery and 10-point maximum observed shortfall from full feedback were met. No claim of equivalence follows. All conditions used one program, and none demonstrated two-handed insertion.

### Which part of the motion failed?

All runs had opposing finger contacts during transport and lifted the peg over 50 mm. In the world-fixed condition none entered the opening. Nine trajectories later went more than 50 mm below the initial peg height. Maximum sampled contact penetration was 42.1 mm in that condition and below 1.59 mm in each of the three conditions with 50 verified insertions. A successful insertion required a carried peg, geometric passage and a sustained seat with bottom contact. One of the two official position-only successes missed that stricter test.

When the programs actually ran, the wrist estimate reduced average peg position error over the specified alignment interval from 92.60 to 1.41 mm. These numbers combine estimation and control. Once the actions diverge, the estimators are tracking different movements.

We therefore reconstructed every phase of each estimator on **the same 50 full-feedback paths** in a secondary analysis. Before pickup, over commands 1–70, the moving-wrist estimate was wrong by 98.90 mm on average. Holding the last pose gave only 0.39 mm error because the peg was nearly stationary. Over commands 222–259 the ranking reversed. Holding the pose gave 68.25 mm [67.10, 69.41] and moving with the wrist gave 1.42 mm [1.40, 1.44]. Orientation errors fell from 9.32° to 0.70°. We averaged clock phase within each path before resampling. The plot's vertical band marks that interval.

Errors matter when a controller uses the affected measurement. A poor estimate before grasp did not preclude insertion. The same correction may harm a controller that tracks the tool continuously during approach. We registered tests on two other tools and a two-handed control that also moves the tray. Can this estimate work when both objects slide or when the hand moves before grasp?

The eight paired interventions used 400 trials, 432,381 commands and 5,827.7 simulation CPU seconds. Motion reconstruction, witness checks and the shared paired analyses took 65.4 additional CPU seconds. We reused one frozen program.

[Success and error](../tables/dex11_peg_pose.csv) · [Failure stages](../tables/dex11_peg_path.csv) · [Paired contrasts](../tables/dex11_peg_contrasts.csv) · [Error windows](../tables/dex11_peg_windows.csv) · [Figure data](../tables/dex11_peg_motion.csv)

## Feedback after displacement

After a 35 mm displacement of the food, the revised microwave program completed 80/80 trials with both hand roles and clear passage. The inherited controller completed 10/80. The paired gain was 87.5 percentage points (95% interval 81.25 to 93.75) across 40 layouts. One extra observation recovered all 80 official completions when the push came early. When the push followed that observation, the same program fell to 10/80. The controller that tracked the food through approach still scored 80/80, with 13 deep contacts and 13 failures of the original doorway check. [Observation schedule and physical checks](dex11_microwave.md)

## Sparse state prediction

Moving an estimated object pose with the wrist raised watering from 39/100 to 100/100 official passes. The same frozen transformation reduced hammering from 48/100 to 0/100. On a different assembly motor, updating the peg alone restored 50/50 supported insertions. On 100 fresh hammer layouts, delaying propagation until lift restored every strike with each of two related motors. A fixed clock matched it. The measured lift times varied by just one command per motor. [Matched trials](dex11_observer.md)
