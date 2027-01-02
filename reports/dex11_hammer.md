# Hammering with less finger overlap

## Why revisit a perfect score?

The first controlled solution drove the nail on every evaluation but pressed two fingertips deeply through one another. We asked whether a new controller could preserve tool use while avoiding this artifact. A separate engineering agent received the original controller, fresh development scenes and the physical objective. No held-out trajectories were supplied.

Before opening the new evaluation we required an improvement of at least 20 percentage points in the joint event of official success, a held tool strike and no hand self-contact deeper than 5 mm, with at most a five-point loss in official success. The cutoff is a diagnostic threshold. No safety claim follows from it.

## Paired test on 100 new starts

Both programs used the native task and privileged state. The inherited program was reevaluated on the new scenes. We also replayed every action sequence through the native physics solver, passively recording contacts every 2 ms. Each replay reproduced the robot, hammer and nail observations and the official outcome.

| Outcome | Inherited | Engineered |
|---|---:|---:|
| Official success | 100/100 | 100/100 |
| Two downward held strikes | 100/100 | 100/100 |
| Joint event at 500 Hz | 0/100 | 100/100 |
| Mean maximum hand self-overlap | 14.83 mm | 0 mm |
| Maximum hand contact depth across starts | 16.69 mm | 2.25 mm |
| Control steps per success | 146 | 199 |
| Simulated seconds per success | 2.92 | 3.98 |
| Program bytes | 2,690 | 4,855 |

Each 100/100 has a 95% Wilson interval of 96.3% to 100%. The interval for zero is 0% to 3.7%. The mean reduction in peak self-overlap was **14.83 mm**, with a paired 95% interval of 14.60 to 15.05 mm from 10,000 resamples of starts. All 100 pairs improved on the joint criterion and took 53 additional commands. Resampling cannot express uncertainty beyond the observed sample when every paired difference is identical. Zero measured losses do not establish equal population success probabilities. We tested one engineering revision and one inherited program.

## What remains physically uncertain

Both policies encountered up to 17.6 mm initial overlap in the scene, including the hammer against the table. Even after the first 20 ms, the revised program still encountered up to 8.50 mm across all pairs of bodies, compared with 2.25 mm for contacts involving the hand. The reset problem survives the improved grip. Scripted nail movement cannot establish realistic impact mechanics. We deferred a custom density change on this tool pending a separate reset assessment.

The engineering revision took 36% more simulated time. Its extra discovery used 27,873 commands and 291.1 worker CPU seconds, on top of 18,741 commands and 169.4 CPU seconds inherited. The paired action evaluations used 34,500 commands and 347.2 CPU seconds before physics replay. Wall times and CPU comparisons across workers include hardware variability. No accelerator or separately paid model. Inference cost remains unknown.

Should native benchmark numbers be accompanied by contact-depth audits for every hand? Would a comparison with physically settled starts preserve the difference without changing the task? The next check is to separate passive settling from controller-induced overlap across tasks.

[Paired measurement table](../tables/dex11_hammer.csv) · [Initial physical audit](dex11_failure_analysis.md)

## Did lower overlap require more abrupt movement?

On the same 100 paired starts, the revised controller reduced the mean of the peak measured flange speeds from 1.223 to 0.849 m/s. The paired change was −0.374 m/s with a 95% interval of −0.377 to −0.371. We used position differences sampled at 50 Hz. Peak finger speed fell from 22.79 to 3.77 rad/s on average. The revised trajectory was longer by about 17 cm and took 53 more commands.

One apparent counterexample illustrates why command timing matters. The largest successive position target change increased from 102 to 172 mm. However, the original first command was already 500 mm from the initial measured position, while the revised first position matched the initial position. These are setpoints sent to the native arm controllers. They can move much farther than the physical hand in a single step. A 50 Hz record cannot detect every within-step peak or establish hardware safety. No new rollouts were needed. Intervals use 10,000 resamples of paired starts.

[All measured motions](../tables/dex11_motion.csv) · [Paired hammer comparison](../tables/dex11_hammer_motion.csv)

## The same command can give two different contact records

The three hammer controllers registered 601 nail advances in 300 trials. All 601 had face contact before the nail moved. None retained that contact when the same command returned.

Our first audit identified the task's contact recomputation. We extended the comparison across all three independent controllers. A new check initially assumed equality of the last physics sample and the returned contact list. It failed on the first replay. We retained that failure and compared the two measurement points explicitly. Every difference in detected face-to-head contact coincided with the environment advancing the nail. We checked final displacement and matched the observed states and official success on replay.

| Discovery | Depth advances | Contact frames before task update | After update | Trials with any returned contact |
|---|---:|---:|---:|---:|
| First | 200 | 200 | 0 | 0/100 |
| Second | 201 | 227 | 26 | 2/100 |
| Third | 200 | 200 | 0 | 0/100 |

The native task measures contact and motion, updates a kinematic nail and recomputes the scene. Reading every tenth physics step **before** the update detected face-to-head contact in 300/300 trials. The same command rate after the update detected contact in 2/300. Separately, we tracked the onset of a loaded face contact while moving down faster than 20 mm/s and touching the handle with at least two finger groups. Physics-rate logs showed at least one such onset in every trial. A single fixed sample just before the update captured those onsets in 100, 21 and 27 trials. Averaging the ten possible sampling phases gave 20%, 26.9% and 20% detection. Detection of a brief onset and detection of sustained contact are different questions.

These measurements establish tool interaction inside this simulator. Insertion is scripted, so they cannot calibrate real penetration or demonstrate a physically sufficient blow. Should a future comparison measure an impulse criterion separately from depth? The contact analysis used 0.96 CPU seconds on existing physics replays. Those replays took 556.1 CPU seconds in total. These charges overlap the earlier contact studies.

[Contact order](../tables/dex11_strike_order.csv) · [Detection and whole-trial intervals](../tables/dex11_strike_metrics.csv) · [Ten sampling phases](../tables/dex11_strike_phases.csv)
