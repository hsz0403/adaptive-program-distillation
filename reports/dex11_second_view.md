# One calibrated estimate matched two photographs on the tested layouts

January 2, 2027 UTC · Heuristic Learning · RQ2 and RQ3 · Prospective test of an engineered visual interface

All four methods scored 64/64 on the official photography task. When the robot carried forward its initial pose estimate using wrist motion, the target touched the edge of the saved frame on all 64 starts. None passed the image and physical checks.

A fixed correction estimated from 16 development images gave 64/64 audited passes using just the reset image at deployment. A second image after grasp also gave 64/64. The second view beat uncorrected prediction but showed no advantage over the fixed correction.

![Official and audited photographic success with error in the inferred camera position](../figures/dex11_photo_rgb.png)

## Why test a shared estimate?

A handheld camera may rotate or settle between closing the fingers and taking the photograph. In [development](dex11_exposure.md) much of that motion looked predictable. We asked whether each episode needs a new measurement after grasp. The registered test required the second view to improve the audited rate against each comparator by at least ten percentage points, with a two-sided exact paired probability below 0.025 per contrast after Bonferroni correction.

We froze a single HL motor program and evaluated every method on the same 64 previously unseen native layouts. The state reference received continuous privileged pose information. All three visual programs received the same 640-square ego RGB image at reset, nominal geometry, fixed camera calibration and live robot measurements. Only the two-view method received additional pixels. It got a second ego image at command 255. The shared correction instead used a single camera-to-wrist transform estimated from two views on each of eight earlier development layouts, applied at the same command. Both methods continued to track the wrist. The uncorrected method kept the original grasp transform. No run used a learned visual model, runtime language model or demonstrations.

The primary audit requires official success, evidence of carriage and both hand roles, a correctly timed shutter, geometric framing, no occluding hand rays at completion and a visible target clear of the boundary in the first saved crop. The extra sampled 5 mm hand overlap check changed no primary count. The verifier reproduced the action stream, scene motion and the displayed crop. There were no failed initial detections, registration fallbacks or execution errors. An edge contact is evidence of a framing problem under this rule. It does not quantify photographic quality.

| Information given to the program | Ego images per episode | Official | Audited | Wilson 95% interval |
|---|---:|---:|---:|---:|
| Continuous privileged state | 0 | 64/64 | 64/64 | 94.34 to 100% |
| Initial image and rigid carry | 1 | 64/64 | 0/64 | 0 to 5.66% |
| Initial image and shared correction | 1 | 64/64 | 64/64 | 94.34 to 100% |
| Initial and post-grasp images | 2 | 64/64 | 64/64 | 94.34 to 100% |

The fresh view won 64 pairs and lost none against rigid carry. The gain was 100 points with exact two-sided p = 1.08 × 10⁻¹⁹. It tied all 64 pairs against shared correction, giving zero points and p = 1. Only the first comparison passed. All 20,000 paired bootstrap draws reproduce the same differences because neither paired outcome varied across layouts. The corresponding one-sided exact 95% upper limit on the probability of a discordant pair between corrected methods is 4.57%. The tie cannot establish equivalence.

## What was actually learned?

At step 255 the median camera position error was 13.95 mm under rigid carry, 6.59 mm with the shared correction and 6.36 mm with the second view. By step 410 those errors were 12.65, 7.27 and 7.08 mm. The corresponding median orientation errors rose from 1.15 to 1.33 degrees at step 255 and from 2.10 to 2.34 degrees at step 410 when switching from the shared correction to a new image. A small change in median position error need not change the final image. All visual methods still use initial scene information and continuing robot measurements. The correction was developed offline. No program edited its source or learned across these test episodes. The paired layouts measure performance of a fixed program. They cannot estimate independent discovery reliability.

## Cost and next test

The 256 evaluations used 117,721 commands and 256 visual queries. Including independent checks, 65 allocations used 4,426.10 CPU seconds and 4,606 allocated core seconds. Eligible queue time summed to 3,875 seconds across allocations. Earlier motor discovery, perception development and fitting costs are separate. No GPU or additional paid API use. Inference costs remain unknown.

For the two-view method the median initial visual computation took 79.98 ms and the post-grasp update took 34.41 ms. The latter exceeds the 20 ms control period even before image acquisition. Median second rendering time was 0.915 s on the simulation workers. The experiment pauses simulated time for perception. It makes no real-time control claim. One image saved per trial would offset 16 extra calibration images after 16 executions **on image counts alone**, assuming no other reuse of those development images. We cannot infer a monetary break-even from this comparison.

One inherited motor, standard calibrated view, nominal dynamics and 64 new paired layouts. The camera can settle predictably in the hand. This result gives no guarantee under changed grip geometry or visual conditions. The next test should vary the physics of settling, verify that relative motion actually changes, and repeat the frozen comparison. A question for review is whether the additional exposure helps when a fixed correction becomes inaccurate but the motor can still obtain a photograph.

[Counts and latency](../tables/dex11_photo_rgb_counts.csv) · [Intervals](../tables/dex11_photo_rgb_rates.csv) · [Paired tests](../tables/dex11_photo_rgb_pairs.csv) · [Tracking](../tables/dex11_photo_rgb_tracking.csv) · [Resources](../tables/dex11_photo_rgb_cost.csv) · [Physical audit](dex11_photography.md) · [Research questions](dex11_hl.md)
