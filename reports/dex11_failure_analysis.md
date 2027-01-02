# What counts as dexterous manipulation?

## Downward force from the second hand

In 94 of 100 force replays from explicitly instructed programs, the left hand exerted a net downward force during the task event. None met the stricter test for carrying the load without surface support. In a development pilot the second arm reduced tray motion after a push. Both arm settings still completed every insertion. The pre-push positions differed by up to 223 mm. [Results, force replay and pilot](dex11_instruction.md)

## Question

Does an official success demonstrate the intended physical behavior, especially cooperation between hands? We expected a score based on the final state to admit multiple strategies. We studied the first 11 frozen state-based programs. Each result below uses the same 100 nominal starts as the primary score. No candidate was selected using the audit. Native success remains unchanged.

| Task | Physical evidence in 100 nominal successes | Limitation |
|---|---|---|
| Bucket | 100 loaded before lifting, with the food supported and multiple fingers on the handle | The episode stops on success. No post-lift dwell test. |
| Glasses | 100 folded, inside the case, in bottom contact and released | Final collision meshes, with a 3 mm tolerance. |
| Hammer | 100 with two distinct downward contacts by the held hammer face | Finger self-overlap and scripted nail displacement. |
| Water | 100 with held trigger and forward aim | No simulated fluid delivery. |
| Assembly | 100 seated insertions, zero left-hand tray contacts | The table supports the tray. |
| Tablet | 100 clean sequences of three distinct keys, zero left-hand case contacts | The stand supports the tablet. |
| Microwave | 100 with left-hand opening, right-hand transfer, closure and a new start-button contact | Geometry and support checks cannot establish realistic force. |
| Hanoi | 100 ordered, supported stacks with two-hand disk transport | The largest disk already occupies the destination. |
| Photography | 100 with held camera, visible target geometry and fresh shutter contact | Projected geometry and hand occlusion tests do not reproduce every possible optical effect. |
| Tongs | 100 with three closures above 10 cm and hand contact with both jaws at each closure | Closure contact alone does not establish continuous force. |
| Mouse | 100 with displacement, hand contact and a fresh supported press on the pad | Eight also depressed the button outside the pad. |

For 100 of 100 the two-sided 95% Wilson interval is 96.3% to 100%. For zero of 100 it is 0% to 3.7%. Intervals describe start variation for each fixed controller. These are retrospective checks with different task definitions, so we do not combine them into an adjusted benchmark score.

## When a diagnostic fails

**Hammer.** None of the 100 saved control-end contact lists showed hammer to nail contact. The environment updates nail position and recomputes the scene before returning a credited observation. We replayed the same commands while recording the native 2 ms physics steps before that update. All 100 matched the recorded robot, hammer and nail trajectories exactly and showed two distinct bouts of contact. At both onsets the face moved down, the hand held the handle, and the nail head registered positive normal force. One of the two scored increments per run occurred when the hammer was no longer moving down at that precise sample. The evaluator retains recent velocity history. A 48 mm depth change is a scripted consequence of credit. It cannot validate realistic penetration physics.

The deepest sampled overlap in each hammer episode involved two fingertips, reaching 16.7 mm. The deepest face or other striking surface to nail overlap at the physics rate was 1.65 mm. A [paired engineering study](dex11_hammer.md) removed the deep self-contact at a cost of 53 more commands. The original policy and outcomes remain frozen.

**Hanoi.** An initial test required each assigned hand alone to maintain opposing contacts on its disk. All 100 episodes were indeterminate by this criterion. The actual policy uses both hands on each disk. A second analysis checked every frame in which each carried disk cleared the posts. The two hands touched simultaneously, with their mean contact vectors more than 120 degrees apart around the disk center. Each disk traveled more than 0.20 m in the plane during clearance. The medium disk arrived first and the tower stayed seated for the final 20 samples in all 100 episodes. This is evidence of coordinated transport. An intervention suppressing one hand is needed to test necessity.

**Microwave.** An initial screen treated the door opening as an infinite plane and flagged 20 uncertain trajectories. Restricting the test to passage through the actual doorway supported all 100. Both analyses are retained. The revised geometric criterion is exploratory.

**Tongs.** The only original loss under native dynamics involved two successful elevated closures. Hand contact with both jaws ended at step 271. The tongs fell below 10 cm at step 278, before the third closure. The paired nominal start completed all three. One event provides little evidence about which physical variable caused it.

**Mouse.** The largest observed overlap occurred at the first control sample in 99 of 100 episodes. Depths involving the hand still exceeded 5 mm on 42 starts. An initial scene issue cannot explain all later contact depth.

## Contact checks and observation integrity

A [control-rate audit](../tables/dex11_contacts.csv) separates the first frame, the first 200 ms without hand involvement and contacts involving the hands. Bucket, water, mouse and hammer all had hand contact depths exceeding 5 mm on some starts. Only hammer had deep contact between parts of the hand itself. Reported contact distances depend on solver settings, collision geometry and sampling. They are evidence about the simulation, with no implied safe real-world threshold.

We verified [568,344 nominal controller calls](../tables/dex11_interface.csv) against the observation whitelist. Each recorded input matched the corresponding current measurement. Each command was finite, within native limits and had a unit quaternion to numerical precision. The largest change between consecutive end-effector position commands was 102 mm on hammer. The commanded displacement is a setpoint change. It does not measure hand speed. Static dependency checks and a separate policy process reduce accidental access to evaluator information. The shared filesystem prevents any claim of adversarial isolation.

## Interpretation and review

Three of five bimanual task names come with positive evidence for both hands performing physical roles. The other two achieved the native goal using fixture support. The distinction matters when interpreting task coverage. We will test matched arm suppression and seek genuine tray handling in a separate engineering condition. Should one-hand shortcuts be reported as efficient task solutions alongside a separate cooperation score? What simulated penetration levels warrant rejecting a physical interpretation?

The tests use evaluator-only geometry and contact traces. Controllers never receive these diagnostics. Action limits and orientations were checked. Controller timing and simulation cost appear in the [discovery cost report](dex11_costs.md). The additional hammer replay used 141.8 CPU seconds. No GPU or extra paid model service was used. The first witness implementation failed to observe the transient impacts, and the subsequent check required replay. [Contact depth summary](../tables/dex11_failure_modes.csv)


## Manipulation failures and instrumentation failures

A mouse carry that usually worked on nominal starts often failed before achieving a stable lift when dynamics changed. The [mouse diagnostic](dex11_mouse.md) reports both button travel and excessive simulated overlap. An early-terminating trajectory also exposed a missing-sample bug in our stage reader. We retained the original outcomes and handled readings after termination as missing.

A separate custom yaw test for watering encountered an observation type check before its first action on a counterfactual scene. We withdrew seven unstarted partitions, corrected the scalar representation and retained the existing case list. The original exception log survived alongside the recovered record. As many as 25 earlier scene conditions may have been computed twice during the repair. We replayed all 25 and the first affected control separately. All 26 matched exactly, including observed inputs, actions, motion, contacts and official outcomes. Rechecking used 7,949 commands and 77.0 worker CPU seconds. No custom yaw results enter the nominal, randomized or small-error tables. An audit of the full panel is still pending.

## Two ways to misread success

With the same two object readings per second, hammering scored 25/25 with the freshest timing band and 1/25 with the oldest. Assembly failed at every tested clock offset. A single measurement clock can make a fixed controller look robust to slow sensing. Varying its phase exposed that dependence on the [hammer task](dex11_timing.md). Even correct hand contact can be sustained entirely on a fixture, as seen in the [force checks](dex11_wording.md). The next causal comparison withholds the left arm.


## Is the left hand holding the object or putting it within reach?

All eight unsuccessful live right-hand trials after left-arm withdrawal ended without peg–tray contact. Every one reached an internal command limit. This prompted [a new prospective comparison](dex11_wording.md). The earlier tablet program also lost every temporally noisy trial under the full instruction in one discovery. See [the condition breakdown](dex11_generalization.md). The physical yaw panel has now passed all 1,020 checks with the original scenes and duplicate-work qualification preserved.

## Four distinct limits

The revised bucket lift took 43% fewer commands. Both programs scored 100/100 under randomized dynamics, but the faster one crossed 10 mm of hand overlap in four cases.

With 1 mm and 1° errors changing every tick, a tablet controller advanced past the first digit before any sampled first-key touch on 94/100 starts. It completed none.

The third independent short-goal photography controller scored 0/100 in both nominal and randomized physics. Across three nominal discoveries the individual results are 100, 0 and 0 out of 100. The latest failure involved a sustained shutter contact. A supervised repair of the second controller is in development.

The third water and glasses selections are frozen. The [microwave recovery study](dex11_microwave.md) has since finished. A strategy that waited for the load to settle failed all 12 noisy development probes, including all four without a push. The selected alternative completed the physical sequence in 10 of those 12. No independent test outcomes were used to choose it.

[Contact and timing](dex11_bucket.md) · [Failed task transitions](dex11_tablet.md) · [Physical perturbations](dex11_disturbances.md)

## When metrics disagree

The third independent watering controller scored 100/100 but placed the center of its simulated thumb tip below the tabletop on all 100 layouts. We retain its score and flag the motion as physically questionable.

Two watering programs each scored 192/288. One failed every time the sprayer was turned −10°. The other failed every time the sensor added +10°. A single average concealed both failure boundaries.

A software reach limit explained ten failed insertions when we withheld the left arm. Widening it restored all ten. The tray barely moved and the one-arm variant still violated the assigned hand roles.

The third short-goal camera program and the role-specific program each scored 0/100 in both nominal and randomized physics. Both consistently missed the same axial requirement. The role-specific program still grasped with the left hand, carried the camera and actuated the shutter with the right in every nominal trial.

Both new microwave programs scored 100/100 under each of nominal and randomized physics. Both passed the full sequence and two-hand checks on all 100 nominal trials. One crossed the 5 mm overlap monitor on 10 starts, the other on none.

Choosing a mouse controller with true mass gained 2.8 points over the best pooled fixed alternative [−5.6, 11.1]. The heavy setting defeated every attempted carry, even with parameter information.

Should a task count as credible when an aimed pull succeeds with a thumb below the tabletop? Can a description specify the camera goal precisely without giving away a solution? Which repeated shifts still require memory after fixed motors improve?

[First principles check of thumb position](dex11_watering.md) · [Geometric origin of missed photos](dex11_photography.md) · [Reach diagnosis](dex11_assembly.md)

## Does completion establish release?

The third independent discoveries on glasses, mouse, tongs and bucket each scored 100/100 nominally and 100/100 with official dynamics changes. On glasses only 64/100 met the terminal hand-release check. The missing release checks mean that the hand still touched the glasses in one or more of the last five readings. Whether these contacts bore load remains a separate question. At 50 Hz the fractions with any sampled penetration above 5 mm were 89/100 on glasses, 100/100 on mouse, 0/100 on tongs and 100/100 on bucket. The statistic includes contacts before grasp. We report hand-specific contact separately when available. The tongs program completed three closures per trial, with only two cycles clearing the 5 cm elevation and contact screen throughout. The stronger interpretation depends on the motion requirement.

The faster glasses controller used 42.6% fewer commands per qualifying nominal delivery [41.4%, 43.2%]. Under official dynamics changes it lost nine qualifying deliveries per hundred. All trials still passed official scoring. [Placement and contact timing](dex11_glasses.md)

Two microwave workers stopped while constructing a native replay control before either issued an action in the affected trial. The two error records were retained. Recovery uses the same frozen actors, scene bank and intervention schedule. Claims await all eight matched reference replays.

How should we value a faster delivery that crosses a contact threshold between recorded commands? Should a successful one-handed insertion count toward bimanual competence? Does estimating a sensor offset during the grasp leave any advantage for persistent memory?

[Nominal physical checks on four additional programs](../tables/dex11_single_rechecks.csv)

## What the repeated audits caught

A two-handed carry failed one assigned-hand test. Rechecking the same paths showed that the first Hanoi controller carried both disks with both hands, the second built the tower with one hand and the third used the specified hands. [Interpretation and archived alternatives](dex11_replication.md)

The three hammer controllers registered 601 nail advances in 300 trials. All 601 had face contact before the nail moved. None retained that contact when the same command returned. The initial assumption about the logging point failed. [Pre-update and returned contacts](dex11_hammer.md)

On the third glasses program, all 100 trials ended with case-bottom contact. Only 59 had no hand contact throughout the last 100 ms at full physics resolution. The controller still pressed down in 34. [Signed force and penetration](dex11_glasses.md)

## Three interventions with different limits

At ±6° board rotation, combining two existing engineering revisions raised audited Hanoi completion from 0/312 to 299/312. The combined controller passed all 96 seven-move trials. All 12 official failures came from a single four-move layout. [Earliest failed motion](dex11_hanoi.md)

Changing only thumb–table contact compliance took one watering program from 32/32 to 0/32. A second controller stayed at 32/32. The first lost substantial tool height before it changed its commands. The force also increased. The experiment cannot isolate the depth effect. [Contact response](dex11_watering.md)

Smoothing only the decision to advance to the next digit restored 14 of 64 tablet entries under framewise noise. The 21.9-point gain fell short of the 25-point target. Smoothing only finger motion restored none. [Repeated presses and the practical threshold](dex11_tablet.md)

## When three development successes were insufficient

Numerical tuning gained 41 official completions over the starting versions but gained no net completions with the required hand roles. The camera alone accounted for 30 additional official completions, all without the specified left-hand hold. Five of ten numerical searches stopped immediately after three successful starts. Two of those programs then failed on 12/32 mouse starts and 4/32 microwave starts. [All failed and selected versions](dex11_scaling.md)

## Scoring after the picture has been taken

One corrected program held the shutter for an average of 789 ms before receiving credit. The logo touched the edge in 38/100 saved images but in only 15/100 live views at scoring. Inspecting the last frame alone misses 23 cases. The full square frame still contained the logo. The display crop made the difference. [Same-action rendering and physical audit](dex11_photography.md)

## Displacement and passage

A first crossing beside the oven can invalidate the original passage check. An added finite opening check agreed with official success on 1,440 custom trials. The extra check had been specified before these trials. The early tracking gain over the parent survived both definitions. [Paired evidence](dex11_microwave.md)

On new development scenes a common height error left Hanoi and photography at 24/24 official completions each. Only 8 and 12 trials respectively passed the physical screen. Mouse lost 15 official completions and watering lost six. [Measurement audit](dex11_adaptation.md)

## Moving a stationary estimate

Every successful watering trial in the transfer comparison exceeded 5 mm of sampled hand overlap. All strikes by the original hammer controller exceeded the separate self-contact threshold. The revised hammer controller passed both the strike and self-contact checks in 100/100 lift-triggered trials. On 100 fresh hammer layouts, delaying propagation until lift restored every strike with each of two related motors. A fixed clock matched it. The measured lift times varied by just one command per motor. [Transfer tests](dex11_observer.md)

## Where an average hides a miss

The sole failed fitted correction still had a late residual of 0.402 mm. In one retrospective replay this residual was sufficient to reproduce a wall strike under the altered load. [Mechanism analysis](dex11_calibration.md)

On 22 development starts across 11 tasks, a switching estimator produced 20 official successes against 17 for holding the last observation. Both achieved seven passes under the strict hand contact screen. A fixed ego camera located the peg and tray within 5 mm on 10/12 images each. With the same calibration under official visual randomization the counts fell to 0/12 for both. [Sensor evidence](dex11_sensor_pilots.md) · [RGB localization](dex11_ego.md) · [Grasp calibration](dex11_calibration.md)

## Failure despite bottom contact

One ego image yielded two official assembly passes in 12 development starts. Neither passed the physical insertion audit. Exact initialization plus a single later peg measurement gave 12 entries and no complete insertions. The two official passes both produced sustained seating without satisfying the path check. [Full audit and numerical reproducibility](dex11_ego.md)

## Tablet failure audit

All 66 tablet failures after a push began with a correct press of 1. The same fingertip lost contact and pressed 1 again. Reconstructing the emitted keys and the nonpositive-distance contacts independently gave identical event sequences for all 1,500 tablet trials. [Contact sequences](dex11_key_errors.md)

## Replaying the assembly decision

In all 62 misses with late rotation readings, the assembly program chose to lower and release. At the decision it estimated a median 0.86 mm horizontal offset from the hole. The actual median was 3.22 mm. The program also chose to lower outside its actual alignment condition in all 64 successes with late position readings. Those estimates were closer to the truth, and the program could still correct the trajectory. [Decision audit](dex11_lowering.md)
