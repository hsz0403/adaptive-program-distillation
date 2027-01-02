# When does a second image help a hammer strike?

## Hammering from one or two images

A second RGB image increased physically supported hammer completions from 13/64 to 57/64 under fixed camera calibration. The gain was 68.8 percentage points with a paired 95% interval of 57.8 to 79.7. On 64 different layouts the same two-image program passed 53 with the nominal view and zero with official visual randomization. All 64 randomized failures occurred before the first motor command. [Paired tests and costs](dex11_strike_images.md)

January 2, 2027 · RQ2 and RQ3 · Development evidence only

On six new development layouts a second ego image reduced median hammer face error at planning from 20.8 to 5.3 mm. One frame produced 1/6 loaded strikes within the hand contact limit. Two frames produced 6/6, as did privileged control. The reset detector localized both landmarks within 15 mm on 10/12 fixed scenes and 0/12 under official visual randomization. Changing just the viewpoint or just the lighting and table appearance also gave 0/12. This second panel measures localization only.

![Tracking during a swing and localization under changes to the rendered scene](../figures/dex11_hammer_vision.png)

## What is being tested?

The hand can move relative to a tool even when it holds it. Our hypothesis was that a second measurement after lifting would reduce error at strike planning. We also asked whether visual calibration, appearance or both would limit reuse. The visual branches use calibrated RGB, nominal geometry, proprioception and inherited HL motors. The second image arrives at a fixed time. Neither experiment demonstrates learned timing, persistent adaptation or independent visual policy discovery.

The perception process uses a single 640 by 640 front camera at the requested instants, 50 Hz proprioception, known nominal part dimensions and fixed nominal pinhole calibration. It has no dynamic camera transform, scene label, external object pose, evaluator, contact signal, depth image, segmentation or learned perception. The 45 degree vertical field of view and nominal extrinsics come from the task assets. The nuisance factors below are available only to the evaluation process. Official and physical trials use their native commands and time limits.

## Accuracy versus manipulation

The first motor, E04, used the twelve earlier fixed-camera development layouts. We held each movement constant through the image at command 78 and replayed saved ego measurements at their permitted instants. A reset image gives the initial pose. With no new image we could hold that pose or propagate it with measured wrist motion. Starting propagation at reset gave 694.9 mm median face error, holding gave 57.0 mm, and starting at lift gave 20.4 mm. A moving hand does not imply a moving tool.

We then corrected the propagated pose from the visible head silhouette. We verified the first 78 commands and 79 robot observations against the image recording before interpreting the corrected trajectory. All four arms received an initial estimated pose and an update at 78. Only the last three consumed an additional image. The complete orientation fit did worse than translation alone in this small comparison.

| Correction at planning | Median face error | Official | Loaded strike | Loaded and hand overlap ≤5 mm |
|---|---:|---:|---:|---:|
| Wrist prediction alone | 20.41 mm | 11/12 | 11/12 | 0/12 |
| Height | 10.46 mm | 11/12 | 11/12 | 0/12 |
| Three translation components | 6.04 mm | 12/12 | 12/12 | 0/12 |
| Position and orientation | 10.60 mm | 11/12 | 11/12 | 0/12 |

All three misses occurred on the same layout. These repeated trials share a trajectory prefix and a search history. All 48 had hand overlap above the additional cutoff. The median peak was 12.76 mm in every arm. Improving perception alone did not correct that motor issue.

The second motor, E12, used six new layouts and rendered each requested image during execution. The lift and planning times were adjusted to the inherited motor. This is an engineering change. We kept the motor fixed within each comparison. The visual variants received exactly the same reset image and produced identical commands up to the second image at index 102. The two-image program used a translation update and continued propagating from the wrist. Neither visual program received nail motion. Commands, sensor packets, stored image inputs and physics were checked by replay.

| Input | Official | Loaded | Loaded and hand overlap ≤5 mm | Commands |
|---|---:|---:|---:|---:|
| Privileged observation each step | 6/6 | 6/6 | 6/6 | 1,194 |
| Reset image | 1/6 | 1/6 | 1/6 | 5,547 |
| Reset and planning images | 6/6 | 6/6 | 6/6 | 1,032 |

The additional frame won on five layouts and tied on one. The two-sided exact paired sign test gives 0.0625 and the Wilson interval for 6/6 spans 61.0% to 100%. These figures describe the pilot. They cannot establish a reliable deployment rate. The motors and layouts differ across the two panels, so the between-panel difference cannot isolate a motor effect.

**Physical audit.** We require native completion, about 40 mm of nail motion and a descending, force-bearing hammer impact with at least two supporting grasp groups at the onset of an impact sequence. We inspect impacts at 500 Hz. The additional 5 mm check covers contacts involving the hand sampled at 50 Hz. The [measurement study](dex11_contact_sampling.md) illustrates why that screen can miss brief peaks. It is a simulator diagnostic.

## Where does generalization fail?

A separate, fresh twelve-layout test crossed native camera variation with changes in lighting and table appearance. Fixed and fully randomized cells follow the official visual settings. Mixed cells are custom diagnostics. We verified equal physical scenes, actual viewpoint and appearance assignments, identical state following a common robot command, and image-only reproduction of the detector's output. A hit requires both hammer face and nail position within 15 mm at reset. Missing detections count as failures.

| Visual setting | Both estimates returned | Both within 15 mm | Wilson 95% interval |
|---|---:|---:|---:|
| Fixed | 10/12 | 10/12 | 55.2 to 95.3% |
| Only camera changed | 1/12 | 0/12 | 0 to 24.2% |
| Only appearance changed | 0/12 | 0/12 | 0 to 24.2% |
| Official visual randomization | 0/12 | 0/12 | 0 to 24.2% |

The lone changed-view estimate missed the hammer face by 546 mm. Fixed-scene medians among the ten detections were 2.64 mm for the face and 2.96 mm for the nail. The same ten layouts lost the localization criterion in each contrast. Comparing these small panels does not identify which visual change matters most after one component is repaired. The metric is a development diagnostic. It is separate from grasping and striking.

## Reproducibility, timing and costs

The first cross-processor image check failed. A camera naming error was also present in a later part of the diagnostic. After correcting that error and retaining the failure, all twelve reset images reproduced exactly on the original processor. A paired reset on a different processor changed 1,038 color channel values by at most two levels. The two requested ego images matched the standard renderer within each tested replay. We do not assume that pixels are identical across processors.

The standard four-camera pathway took 102.79 and 97.99 seconds in two 79-observation prefix checks of the same layout on different processors. Rendering only the two requested front images took 1.52 and 1.30 seconds. This combines camera-count and frame-count reductions and has just one independent layout. The median live E12 two-image program spent 368 ms on initialization and 24 ms on the extra fit, excluding rendering. These costs exceed a 20 ms control period. Simulation pauses while the process computes. Real-time feasibility remains open.

The renderer investigation and the two hammer development panels used 685.43 settled CPU seconds, including 11.58 seconds for the interrupted first check and its dependent jobs. The separate reset study used 156.11 CPU seconds. Total allocation was 933 core seconds. The figures include verification. They exclude original motor discovery and earlier image fitting. No additional paid service or GPU was used. Codex token counts and monetary cost are unavailable.

[Pixel checks](../tables/dex11_hammer_pixels.csv) · [Development outcomes](../tables/dex11_hammer_eyes.csv) · [Tracking error](../tables/dex11_hammer_landmarks.csv) · [Appearance](../tables/dex11_hammer_appearance.csv) · [Compute including failures](../tables/dex11_visual_worker_usage.csv)

## Next test and questions for review

We sealed E12 and both image budgets before drawing 64 new paired fixed-camera starts. All attempts count, including initial detection failures. The primary contrast is the two-frame change in loaded and contact-screened completion. We require a gain of at least ten percentage points, a positive lower 95% paired bootstrap bound and a two-sided exact McNemar test below 0.05. Privileged state is a diagnostic comparator. Separately, a full visual randomization test should retain failed starts even if no action can be issued.

Would a camera-independent pose estimate recover the task, or do changes to appearance and visibility already prevent establishing correspondence? How much of the gain remains if the second measurement arrives after the controller must begin its strike?
