# What must a robot program know?

## Six-hour scientific review

January 2, 2027 · Research questions for *Beyond 365 Bytes: Generalization and Efficiency of Heuristic Learning for Dexterous Manipulation*

**RQ1. Capability and reproducibility.** Among three independent Heuristic Learning searches per task, every task had a program with at least 90 official passes in 100 trials. Nine tasks met the same threshold for intended hand roles and six also met the sampled depth screen. The role screen accepts 2,264 of 3,300 trials compared with 3,100 official passes. The sampled hand screen is sensitive to the depth threshold. A controller can change hand use without changing its official score. Preserve all independent searches and show failures alongside our strongest engineering variants. [Discovery experiments](dex11_replication.md) · [Randomized instruction test](dex11_instruction.md)

**RQ2. Generalization and adaptation.** In the fresh eleven-task [channel intervention](dex11_channel.md), position and orientation updates mattered for different programs. Holding position alone cost 350 official passes and holding rotation alone cost 200 out of 550. Six hundred changed action sequences preserved an official pass. No result here establishes a requirement for every controller. The two remaining independent discoveries per task are undergoing the same pose intervention. Three estimators tracked the assembly peg on development paths. Transfer to other motors and tasks is still being tested. An accurate replay does not establish better control. Different physical tasks also use different motors. The new same-task comparison holds the geometry contract fixed and rotates through ten alternative assembly motors, grouped by original randomized instruction. All three source modules and the associations were frozen first.

**Sensor realism.** In [fixed-camera hammering](dex11_strike_images.md), one exposure yielded 13/64 loaded, hand-screened impacts and two yielded 57/64. In a separate comparison nominal vision achieved 53/64 and the version with native randomization failed initialization on all 64. A task-specific image estimator with known calibration has a much narrower scope than a general visual policy. Under [simulated finger noise](dex11_smooth.md), a short history improved a tablet pilot at one noise level but largely failed at twice the amplitude. Separate sensor conditioning from autonomous learning. The new independent visual search will use a different task and information contract.

**RQ3. Efficiency and economics.** If a search stopped at the first program to meet the hand-role threshold, the three-try ceiling would cost 1.93 million discovery and validation commands across eleven tasks, averaged over all orders. This is a retrospective scenario. For [shared calibration](dex11_reuse.md), charging only the target saved 4.776 simulated seconds. Charging source and target together added 0.068 seconds on average. Both comparisons used frozen code and the same target quality checks. Reuse may save time when an estimate is already available. It can be expensive to obtain. The numerical comparison is conditional on simulated measurements and task definitions. [Search costs](dex11_effort.md)

**Evidence still needed.** Give priority to verifying the complete cross-task panel, preserving correct comparison units and testing versus rigid transport and a strong engineering alternative. No target score may select a source module. Do not spend the next interval optimizing noiseless tablet performance or interpreting favorable development traces as replications. Resource contention has limited independent target development. Equal elapsed budgets do not guarantee equal exposure. Distinguish discovery time from evaluation throughput and disclose missing token charges. A remaining question is whether the extra physical roles should be required for the headline outcome even where the task statement did not request them. We will keep native success as the benchmark endpoint and state physical requirements separately.

[Closest comparisons and attribution](dex11_world_review.md) · [Manuscript questions](dex11_hl.md) · [Detailed costs](dex11_costs.md)


## Which measurements matter?

With full state the first frozen Heuristic Learning program on each of eleven tasks scored 550/550. Holding object position at reset cost 350 successes. Holding orientation instead cost 200. A material command change occurred in 1,150 sensor interventions. In 600 of those the robot still passed. Of the 550 reference passes, 500 had a physical event witness, 400 met the role check and 232 also fell within the sampled hand-depth screen. [Decision analysis](dex11_channel.md)

## Before contact and during motion

On a single shared movement, carrying the estimated peg with the wrist increased position error before contact from 1.02 to 116.61 mm. During transport the same rule cut error from 201.15 to 18.61 mm. This is a mechanism check on one movement. After a shared early peg correction, late position updates yielded 12/12 physical insertions and late orientation updates yielded 1/12. Five timed full readings also yielded 12/12. None of these trials met the two-hand requirement. [Matched development tests](dex11_sparse_pose.md)

## January 2. First independent source observer frozen

One source-only assembly observer is frozen. Its 45-minute session received 12,039 commands of development feedback before the deadline. Four distinct programs were tried. The sixth batch returned after selection and is charged separately.

The solver received a sparse measurement interface and opaque assembly motor without the previous wrist solution, demonstrations, target information or official success flags. An independent context and a separate work area provided procedural isolation. We reviewed the selected 6,712-byte program and its dependencies. It distinguishes free motion from attachment, uses finger measurements and updates estimates after release. These are mechanisms visible in the program. We have not established that their corrections generalize, or that the extra terms improve task performance.

The first five batches returned 25 development trajectories. They spent 1,797 seconds between submission and worker start in total. The last batch contributed three late trajectories and 1,182 commands. Across all six, the worker used 161.22 CPU seconds. Every attempt remains in the ledger. No extra discovery time was granted. [Development and queue costs](../tables/dex11_source_observer_budget.csv)

We will compare the frozen estimates on identical reference motions before contact, during transport and after grasping. This distinguishes the effect of prediction from the effect of following an easier trajectory. Ten target tasks have frozen motors and declarative sensor bindings. The independent transfer comparison awaits the remaining source discoveries and a common seal. No blind outcomes informed these choices.


## First closed-loop visual test and query timing

One ego image yielded two official assembly passes in 12 development starts. Neither passed the physical insertion audit. Exact initialization plus a single later peg measurement gave 12 entries and no complete insertions. On three new layouts per task, feedback-timed queries, schedules copied from another layout and a fixed calendar gave identical physical success counts at every budget. In hammering, the live times themselves were identical across layouts. The control programs were inherited. Independent discovery is under way on assembly with target tasks withheld.

[Camera stability](dex11_bracing.md) · [Timing](dex11_active.md) · [First-image assembly](dex11_ego.md) · [Watering](dex11_watering.md)

January 2, 2027 at 04:01 UTC. Integrated study window from January 2 at 03:05:35 UTC to January 3 at 03:05:35 UTC. The earlier dexterity study retains its January 2 deadline. Manuscript target January 8.

**New evidence from the existing transfer experiments.** Moving an estimated object pose with the wrist raised watering from 39/100 to 100/100 official passes. The same frozen transformation reduced hammering from 48/100 to 0/100. On a different assembly motor, updating the peg alone restored 50/50 supported insertions. On 100 fresh hammer layouts, delaying propagation until lift restored every strike with each of two related motors. A fixed clock matched it. The measured lift times varied by just one command per motor.

[Transfer and physical audit](dex11_observer.md) · [RGB preflight](dex11_ego.md) · [Competing work](dex11_world_review.md) · [Height and calibration](dex11_adaptation.md) · [Displacement and recovery](dex11_microwave.md) · [All tasks](../tables/dex11_main_results.csv)

## What evidence would distinguish these explanations?

1. **Observation requirement.** Begin with the first independent frozen motor for each of 11 tasks. Cross native 50 Hz proprioception with 50, 10, 5, 2, 1 and 0.5 Hz external readings and a reset-only arm. The start measurement counts. Between readings hold external pose and articulation fixed. For each matched layout randomize phase before testing. All errors count. The same frozen packet interface makes a permanently held initial pose identical to reset-only information.
2. **Preservation.** After development checks, use 100 fresh layouts per task and all seven schedules. The primary measure is preservation among full-feedback passes on the same starts. Also report all marginal rates, losses, gains and realized counts. Identify the lowest tested rate retaining 90% and 95%, both by point estimate and by an exact one-sided lower bound with six-comparison correction per endpoint and task. Report insufficient evidence explicitly. These thresholds concern the tested controllers and schedules only.
3. **Independent discovery.** Three intended source-only contexts receive an opaque assembly motor, permitted sensors and development feedback. Each has up to 45 minutes and 52,000 commands. Solvers use their own development criteria. Keep all selections, including failures, distinct from researcher baselines and inherited refinements. Context separation and subprocess interfaces are procedural controls. They do not provide filesystem isolation.
4. **Cross-task reuse.** Freeze the observer, interface bindings and dependencies before any target test. Keep task-specific motors fixed. Compare holding the last pose, generic prediction, unchanged source code, declarative bindings and, where feasible, matched fresh target search. Exclude per-target timing or thresholds from a declarative binding.
5. **Prediction versus timing.** An isolated program commits its measurement request before it can receive the frame. A pilot verified four 400-command sequences on two matched layouts. Periodic sensing delivered 17 packets on each, a capped test delivered eight on each. The pilot establishes plumbing only. Compare active timing to periodic, random, development-selected and replayed schedules using matched estimators. Compare realized costs as well as hard caps.
6. **Disturbances and memory.** Test reaction to unannounced perturbations without revealing the perturbation. Keep within-episode corrections, fresh calibration and persistent memory separate. Only pursue persistent learning where strong fixed and fresh calibration leave room. Preserve native success, physical role evidence and contact diagnostics as distinct outcomes.

On 22 development starts across 11 tasks, a switching estimator produced 20 official successes against 17 for holding the last observation. Both achieved seven passes under the strict hand contact screen. A fixed ego camera located the peg and tray within 5 mm on 10/12 images each. With the same calibration under official visual randomization the counts fell to 0/12 for both. [Sensor evidence](dex11_sensor_pilots.md) · [RGB localization](dex11_ego.md) · [Grasp calibration](dex11_calibration.md)

The 7,700-execution rate study is in progress. Query timing and disturbance tests continue. One RGB audit worker could not reproduce an initial estimate within the recorded numerical tolerance. We are measuring that discrepancy before releasing closed-loop outcomes. All 20 randomized role assignments have launched. Their outcomes remain blinded until the panel closes.

Open issues include selection across discoveries, conditions in which early prediction errors affect actions and the difference between observing an exact pose and obtaining it from a real image. No economic superiority is assumed. The competing work already includes programmatic control, sparse visual sensing, object estimation and recovery. A candidate contribution is a controlled test of what transfers when each of these components is separated.

## How often must a frozen program see the world?

At 10 Hz, frozen HL programs retained all 1,000 task events seen at 50 Hz and used 79.9% fewer external packets. Both schedules scored 1,100/1,100 officially. Adding the hand-role and 5 mm overlap checks reduced the 50 Hz count to 453. At 10 Hz only 400 passed. All 53 lost cases came from the mouse task. [Observation budgets across eleven tasks](dex11_frequency_study.md)

## Bidirectional module transfer

Three estimators discovered for assembly scored 50/50 each there. Without modification they achieved 13, 13 and 49 verified hammer strikes out of 50. Transferring in the other direction gave zero insertions for each of three hammer estimators. [Independent target searches](dex11_reverse.md)

## A push interrupted sensing

After a brief lateral push, two independently discovered assembly estimators each achieved 50/50 insertions with live sensing. The third fell from 50/50 to 16/50. With the same third estimator and eight fixed readings, 50/50 succeeded. Across the three discoveries, live requests lost four insertions and gained none versus borrowing another trial’s schedule. The mean difference was −2.7 points. The 95% interval widened from −5.3 to −0.7 over layout pairs to −9.3 to 0 when resampling discoveries too. [Complete disturbance comparison](dex11_push.md)
