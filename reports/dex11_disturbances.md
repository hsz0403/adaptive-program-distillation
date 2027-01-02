# What does the controller correct after a push?

## Prospective microwave timing test

In a fresh 64-layout microwave comparison, active timing passed 59 physical checks and the same schedule with its trigger disabled passed 60. The paired difference was −1.56 percentage points (95% interval −4.69 to 0). Each passed 63 official trials. The program changed its delivery schedule in 60 layouts. The single additional physical failure was a sampled overlap above 5 mm. No layout improved against the fixed parent. [Paired analysis](dex11_calendar.md)

## A conditional measurement

In four assembly layouts tested with and without a push, a conditional third measurement preserved all eight physical insertions with 20 readings. Always measuring used 24 readings. Two per episode gave five insertions with 16 readings. No trial passed the separate two-hand check. The sensing rule was engineered after an earlier negative result. It used a frozen Heuristic Learning motor and predictor. [Sensitivity and cost](dex11_decision.md)

## Hammer measurement groups

In a four-layout hammer pilot, updating height alone at the planning step gave four loaded strikes. Updating orientation alone gave none. Horizontal position alone preserved the single stale-pose success. A prediction based on an average of two previous lifts matched the measured wrist predictor on every outcome, even during wrist interruptions. The experiment has not established an advantage for live wrist feedback over this fixed control. [Decision analysis](dex11_masks.md)

## Which state measurements matter?

With external state at 0.5 Hz, the frozen hammer program achieved 29/64 loaded strikes. Correcting height alone at one decision gave 64/64. Updating every hammer field except height gave 4/64. A wrist-based height estimate also gave 64/64 and needed no extra external reading. Across 50 paired layouts, removing information about a push from the camera pose increased residual error by 0.331 mm (95% interval 0.316 to 0.347). Every two-handed trial still passed the physical screen. [Matched interventions](dex11_selective_feedback.md)

## A prospective test of delayed lift

On 50 fresh hammer layouts, triggering pose prediction from measured motion and starting it on a fixed clock both gave 150/150 loaded strikes across three wrist delays. No layout favored either rule. A trigger changed many actions without improving completion. With stale poses alone, the primary motor improved from 23/50 without delay to 50/50 at each delay. Slowing the lift reduced the median error in the estimated striking face from 53.2 to 11.8 mm at the two longest delays. This is an exploratory explanation. [Delayed lift, RGB and food sensing](dex11_lift.md)

## A failed measurement run

The prospective camera response test is incomplete. A retained evaluator hook concatenated robot poses across successive scenes and stopped 800 of 1,000 episodes before their first command. All 800 failure traces pointed to the same adapter. We kept the 200 executed trials and all failures, with no primary estimate. An independent repeat on 50 fresh layouts isolates each layout in a new process. The controller, interventions, endpoints and analysis remain frozen. No original trial enters that repeat. [Charged resources](../tables/dex11_camera_interruption.csv)

A stable grasp can reject an external disturbance without a change in commands. We tested whether specific feedback channels helped after a real force, allowing the rest of each program to continue running. We also measured their contribution in unperturbed scenes.

## Two matched interventions

We froze two versions of each program. On Hanoi we compared the first controller with its lateral correction for the carried disk disabled. On hammering we disabled the engineering revision's last lateral adjustment before a strike, retaining its other corrections. The interventions address those channels only. Neither actor knew the applied force. During three consecutive 20 ms commands the simulator applied a horizontal force at the center of mass of the grasped object. Directions were opposite along world X, with magnitudes of one or two times its weight. No object pose was edited.

Each task used four separate development starts to check the apparatus. The selected levels were chosen before seeing the disabled controller. Unmodified and zero-force traces agreed after repairing an environment constructor for the Hanoi preflight. Two failed workers made no native control steps. The hammer preflight exceeded 2 mm on only three of eight stronger signed exposures. We retained the planned levels, including the weak condition.

We then used 20 new starts per task, each shared across ten combinations of controller and signed force. At every setting both programs completed 20/20, giving a pointwise Wilson 95% interval of 83.9–100%. The resampled score difference is identically zero. This does not establish equal population performance. All Hanoi runs formed a stable threaded tower in the correct move order. Every hammer run showed a descending, loaded face strike by a tool held by at least two digits in a 500 Hz replay, without finger self-overlap above 5 mm. The benchmark still scripts nail displacement.

### How much did feedback change precision?

Each entry is the decrease in mean error in millimeters with the correction enabled. The last column subtracts the ordinary advantage from the advantage at twice the object's weight. Positive values favor the tested correction.

| Error measure | No push | One weight | Two weights | Added benefit at two weights, 95% interval |
|---|---:|---:|---:|---:|
| Hanoi, distance from post at descent | +2.672 | +2.677 | +3.461 | +0.790 [0.748, 0.839] |
| Hammer, face to nail at first pass | +0.034 | −0.125 | −0.284 | −0.317 [−0.397, −0.254] |

We averaged both signs within each start, then resampled whole starts 10,000 times. The unrounded values determine the contrasts. Hanoi's primary one-weight completion comparison was zero. Most of its precision advantage existed with no load. At one weight the additional radial benefit was 0.005 mm [−0.0004, 0.0100]. At twice the weight, all 20 starts favored correction after subtracting baseline. The secondary radial analysis uses both horizontal dimensions at descent past the post, with lateral differences also reported. The asymmetry was substantial. At the stronger positive pulse, average error fell from 7.34 to 1.71 mm, compared with 2.19 to 0.90 mm at the negative pulse.

The hammer's primary precision interaction went against the prediction in all 20 starts. Every first pass was directly measurable. The effect was below the 2 mm practical threshold. The hammer displaced little, the sensor intervention did not remove all feedback, and either strategy could hit the nail. We have no evidence that disabling feedback in general is beneficial.

### Returning to a path and finishing the task

We required a deviation above 2 mm and then five consecutive samples back within that radius of the unperturbed path. Only six of the 40 stronger hammer exposures per version crossed the threshold, and all six returned in both versions. For Hanoi all 40 crossed it and only five returned with lateral feedback, versus zero without. Suppressing the disk correction eliminated any measured command response above the specified tolerance, yet every disk seated. Should a recovery benchmark prioritize placement precision, return to a nominal path, or task completion? These definitions give different answers here.

Paired disturbances used 400 trials, 135,179 commands and 1,602.9 worker CPU seconds. The hammer replays added 384.4 CPU seconds. Preflights and analysis are separate. No GPU or additional paid API was used. Model usage is unknown. These are within-episode interventions on two programs, with no across-episode learning. A new microwave test moves the load before grasp to see whether feedback changes completion when the original path can miss the object entirely.

[Individual signs and outcomes](../tables/dex11_pulses.csv) · [Paired comparisons](../tables/dex11_pulse_effects.csv)
