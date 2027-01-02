# The camera body and the point the benchmark scores

## Checking the geometry

Every one of the 500 official photography failures missed the axial tolerance at first shutter contact. In 343 the direction also failed. The full optical frame still contained the logo on all 1,600 starts. The randomized test still has eight independent pairs and a two-sided probability of 0.0625. This retrospective geometry check adds no discoveries. [Reconstruction](dex11_projection.md)

## Specifying the camera goal

In a randomized comparison of 16 independent photography discoveries, 8/8 programs reached at least 95 official passes in 100 starts with an explicit geometric goal. With standard wording, 3/8 did. Five pairs improved and three tied. The observed gain was 62.5 percentage points. The two-sided exact randomization probability was 0.0625, above the registered 0.05 threshold. The primary test did not pass. [Discovery and optical evidence](dex11_marker.md)

## A saved-image check

One reset RGB image and wrist-based tracking yielded 8/8 official photographs, with both hands performing their roles. The subject met the crop boundary in every saved image. None passed the separate framing audit. One exact post-lift pose correction restored 8/8 audited captures. A second RGB view reduced median optical-axis error from 8.70° to 1.17° on these same eight paths. A fixed calibration could explain much of this improvement. [Optical evidence](dex11_lens.md)

A second independent solver used the same short photography goal and a new development bank. Its own check for aiming and pressing passed 30 fresh development starts, yet the frozen program scored zero. We tested whether failure to press or aim explained this discrepancy. Another possibility was a difference between the position the agent controlled and the one the evaluator checks.

## Reconstructing the failure

In 200 failed photographs the camera body was in the scoring volume but its forward viewing point missed the axial boundary by at least 19.3 mm during otherwise qualifying contact. All held-out results remain as originally scored.

| Independent discovery | Native | Randomized dynamics | Median axial position of body at first contact | Median axial position of viewing point |
|---|---:|---:|---:|---:|
| First | 100/100 | 100/100 | −49.9 mm | +70.1 mm |
| Second | 0/100 | 0/100 | −0.7 mm | +121.1 mm |

The positions are signed displacements relative to the goal center on native starts. The allowed axial interval is [−100, +100] mm. Wilson 95% intervals for 0/100 and 100/100 are 0–3.7% and 96.3–100%. Each pair of columns reuses scenes within a program. There are two discoveries, with independent test banks. This is an explanatory analysis conducted after failure.

We reconstructed all 400 episodes from recorded poses and contact identities. The simulator checks the position of a specific viewing point offset from the camera body by 30 mm laterally and 120 mm forward in camera coordinates. When the lens faces the logo this moves the point along the narrow axis of the target volume. We found simultaneous shutter contact, aim within 10° of the specified axis and radial position within 160 mm on **every trial**. The second controller never met the remaining axial test at those instants. Computing the position check at the body origin instead would pass both programs in all trials. That counterfactual is solely diagnostic.

On 100 native trials the second controller placed the full logo inside the geometric frame at first shutter contact every time. A grip audit also found no qualifying left-hand grasp at that moment. The short discovery objective omitted that hand assignment. Good framing does not resolve that separate failure of the intended action. We did not evaluate rendered image quality.

### Independent verification and limitations

Replaying the first three cases from each of the four cells reproduced all shutter flags, viewing point displacements and native success flags. The recorded poses and contacts reproduced the outcome at every sampled step of all 400 trials. A replay checks reproducibility on the same inputs. It adds no discovery attempts.

The post hoc audit of 400 traces included 8,880 replay commands and used 110.4 worker CPU seconds. An initial check halted before replay because the object mask omitted child bodies. We retained the failure, included the whole camera and checked it against the simulator. Development cost for the first program was 9 distinct files in 22 submissions, 143 development episodes, 74,419 commands and 1,080.2 worker CPU seconds. For the second it was 12 distinct files in 18 submissions, 82 development episodes, 79,760 commands and 1,082.1 worker CPU seconds. No additional paid API was used and model usage is unknown.

The strongest follow-up is a prospective engineering repair on fresh starts. A position change may also change the finger contacts and alignment. Would a more explicit task description on its own produce reliable camera handling? The independent instruction study receives no scoring feedback. Keep a supervised repair separate from discovery reliability.

[Position and contact statistics](../tables/dex11_camera_geometry.csv) · [All independent discoveries](../tables/dex11_rediscovery.csv)

## A third independent attempt

The third independent short-goal photography controller scored 0/100 in both nominal and randomized physics. Across three nominal discoveries the individual results are 100, 0 and 0 out of 100. The latest failure involved a sustained shutter contact. A supervised repair of the second controller is in development. All 100 nominal traces showed shutter contact before the episode ended. No trace satisfied the two-hand role check. Early contact alone cannot prove the reason for failure. We will reconstruct the other geometric conditions separately. The pointwise 95% Wilson interval for each 0/100 result is 0–3.7%. Trials are clustered within three discovery trajectories.

The third discovery used 19 distinct files in 23 submissions, 88 development episodes, 80,000 commands and 1,182.5 worker CPU seconds. The planned position repair changes only the viewing reference on the second controller before a separate attempt at two-hand manipulation. Its development uses the earlier diagnostic. Those results belong to the engineering track.

## Two more failures share one geometric discrepancy

The third short-goal camera program and the role-specific program each scored 0/100 in both nominal and randomized physics. Both consistently missed the same axial requirement. The role-specific program still grasped with the left hand, carried the camera and actuated the shutter with the right in every nominal trial.

We examined every contact with the shutter on all 400 archived trials, recovering each official flag from recorded poses and contacts. The original region, orientation and action limits were unchanged. We tested whether a displaced reference could explain zero official scores even with the logo in view. We counted a hit on the camera body as a diagnostic only. The declared evaluation uses the forward viewing point.

| Independent program | Setting | Right shutter | Cropped logo fits at first press | Left grasp and carry with right press | Smallest axial miss, mean across scenes |
|---|---|---:|---:|---:|---:|
| Short, third | Nominal | 100/100 | 35/100 | 0/100 | 20.99 mm |
| Short, third | Dynamics | 100/100 | 41/100 | 0/100 | 21.12 mm |
| Specified roles | Nominal | 100/100 | 100/100 | 100/100 | 19.86 mm |
| Specified roles | Dynamics | 100/100 | 100/100 | 100/100 | 19.84 mm |

All 400 trials satisfied direction and transverse placement at some shutter contact. None simultaneously met the axial requirement. All would have met the same geometric conditions applied to the body. At first contact in the role-specific program the mean signed body error was -0.11 mm, while the viewing point lay 119.90 mm past the center against a 100 mm tolerance. The average visual pointing error was 0.06°. The sampled rays found no hand blockage. Projection alone cannot certify the resulting photograph. Both programs kept pressing before the episode ended, so the full nominal sequence witness also failed.

The 95% Wilson limits for an individual 0/100 and 100/100 are 0–3.7% and 96.3–100%. The sample size for discovery is still three short independent sessions and one separate role-specific session. The pattern suggests an ambiguity between the visual goal and the precise location being scored. It does not remove the failures or isolate the effect of instructions.

A prospective engineering test applies the same fixed geometric adjustment to both newly audited programs without further tuning. The intervention is informed by the evaluated frame. We will compare both originals against their frozen descendants on 100 new matched starts and check the physical roles again.

The four bimanual replications used 800 nominal and randomized trials, 669,925 commands and 8,647.6 measured worker CPU seconds. The added camera reconstruction used 17.5 CPU seconds. The earlier short-goal camera scores are included in these totals once. [Geometry and field margins](../tables/dex11_camera_geometry.csv) · [Nominal two-hand audit](../tables/dex11_two_hand_rechecks.csv)

## Separate engineering effort

The supervised camera revision used 94,059 commands over 118 development rollouts and 18 force replays. Across nine distinct files including the inherited motor, the workers used 1,420.3 CPU seconds. The original discovery effort is additional. All 12 nominal development checks passed the final physical screen. A persistent 3 mm and 3° error still broke the left hold at shutter contact once in six new starts. The right hand made the initial pickup, and the left joined for a later shared movement. These are development observations without official success feedback. The new paired results follow.

## Can a program take the right picture without holding the camera as requested?

Three independent camera controllers went from 0/100 to 100/100 official completions after an evaluator-informed change to their aiming reference. Only one of those three corrected programs passed the full physical audit. For a second program a separate grip revision raised strict completion from 0/100 to 100/100 without changing the official count. We preserved every original result.

![Camera reference point, shutter behavior and measured support](../figures/dex11_optics.png)

### Hypotheses and comparisons

The nominal target is specified relative to the logo, but the simulator checks a point about 120 mm forward of the camera body. The permitted axial distance from the target center is 100 mm in each direction. A body centered at the goal can miss the boundary with the camera aimed correctly. We predicted that moving the intended pose 60 mm backward would restore at least 50 percentage points of official success. We used knowledge of this check to design an offline intervention. None of the controllers could see an evaluator signal, contact reading or true error at runtime.

* **A** is the second short-instruction discovery, E24, evaluated again on fresh scenes as E60. We froze a one-parameter aiming change before engineering a new grip. We then aimed for at least 30 more points on the strict outcome relative to the aiming change alone. We selected E59 by physical development checks. We paired all three versions on 100 new nominal layouts. Each was also tested on the same starts under native dynamics randomization, persistent 1 mm and 1° pose error, and independent framewise error of that size.
* **B and C** are independent controllers, E41 from the third short instruction and E42 from the separate hand-role study. For each, we adjusted the internal target by the same amount, with no new search. We tested the four programs together on another 100 scenes. The scoring reference and the physical target remained unchanged in both experiments.

**Strict completion** requires official success plus left-hand transport and a sustained grasp at the first shutter contact, right-hand triggering, full and cropped logo framing, no earlier activation before the final contact, and clear sampled lines of sight. We checked frame geometry from measured poses and verified the simulator score separately on each step. A rendered screen audit below checks what those geometry tests can miss. A left-hand hold during transport does not imply left-hand pickup.

| Family and intervention | Official | Full logo in display crop at first touch | Hand roles | Strict |
|---|---:|---:|---:|---:|
| A original | 0 | 100 | 0 | 0 |
| A aiming | 100 | 100 | 0 | 0 |
| A aiming and grip | 100 | 100 | 100 | 100 |
| B original | 0 | 37 | 0 | 0 |
| B aiming | 100 | 62 | 0 | 0 |
| C original | 0 | 100 | 100 | 0 |
| C aiming | 100 | 100 | 100 | 100 |

Each cell counts 100 nominal starts. The three A rows had identical counts under each of the other three conditions. The four registered primary contrasts each had 100 improvements and zero regressions. They comprise the official aiming gain in each family and the strict grip gain within A. Two-sided paired exact tests gave Holm-adjusted probabilities below 10⁻²⁸ within each two-test family. The 10,000-draw paired bootstrap collapses at +100 points because every observed difference is identical. The Wilson 95% intervals are 0 to 3.7% for zero successes and 96.3 to 100% for all successes. Repeated starts do not quantify uncertainty over new algorithms. We chose three previously failed families, so this is a test of one explanation for failure.

### Contact and weight support differ

For five program versions we replayed the first 20 matched nominal scenes and checked every recorded pose. We projected contact forces onto world vertical at 500 Hz, summed by hand, and divided by camera assembly weight. Downward bracing produces a negative value. Acceleration can make the instantaneous sum differ from one. During the 400 ms ending at first shutter contact, A with only corrected aim exerted left normal pressure throughout but pushed downward by 3.1% of camera weight on average. Its revised grip supported 39.6% (95% interval 38.7 to 40.5%). The paired change was +42.7 points (41.8 to 43.6). Both hands supported at least 10% each, with pressure at least 95% of the time and negligible external support, on 20/20 revised trials and 0/20 with only the aiming change.

The right hand still made the initial pickup in A. Under the stricter reading that the left hand must lift the camera first, this engineering version fails. In C the left hand bore about 99% during lift and 100% at the shutter, even before the correction. Both revisions had the same official rate. The recorded force identifies a mechanical contribution. A paired intervention is needed to determine whether the grip actually prevents failure.

[Complete outcomes and pose ranges](../tables/dex11_photo_adjustment.csv) · [Paired contrasts](../tables/dex11_photo_effects.csv) · [Load checks](../tables/dex11_photo_support.csv) · [Paired loads](../tables/dex11_photo_support_delta.csv) · [Aggregate force curves](../tables/dex11_photo_support_curve.csv) · [Replay verification](../tables/dex11_photo_support_replays.csv)

### Does the display retain an earlier photograph?

One corrected program held the shutter for an average of 789 ms before receiving credit. The logo touched the edge in 38/100 saved images but in only 15/100 live views at scoring. Inspecting the last frame alone misses 23 cases.

**Why this happens.** The official benchmark checks pose and shutter contact on each action. In the display renderer, the first contact stores a picture. Family B still placed the viewing point 118.4 to 133.0 mm ahead of center at first contact after the correction. Every first contact fell outside the 100 mm forward boundary. In all 100 trials the camera moved into the scored region without releasing the button. Completion followed 660 to 1,240 ms after capture. For C the corrected viewing point was about 60 mm ahead of center and capture coincided with success.

**Exploratory verification.** The scored trials ran headlessly. We replayed recorded actions with CPU rendering at first contact and termination and confirmed exact matches to all recorded poses and success flags. We called the installed capture method, compared the stored and current pixels and separately found the logo using object segmentation. The physical logo was visible in all 100 captures. None touched the boundary of the square camera frame. The 384 × 256 display crops that image. Its border touched the logo mask in 38/100 stored images (Wilson 95% interval 29.1 to 47.8%). This agreed with all 100 geometric crop predictions. In the 23 cases that improved, the stored image did not update. The other 15 border contacts persisted, with no reversals. The stored image differed from the live image at completion in all 100. For the first 20 matched C controls the images agreed exactly, with zero border contacts (upper Wilson limit 16.1%). These are repeated measurements of the same motions. We did not feed pixels back to the programs.

A display edge is a warning about framing. It does not measure the area cut off, image quality or what a human photographer would accept. Official scores remain unchanged. The display check exposed an ambiguity that the physical hand audit alone would miss. Two software display workers exited with errors. One had already saved every result. We recovered six missing replays from the other using separate displays and verified all 120 study records. [Screen audit and denominators](../tables/dex11_photo_screen.csv)

### Resources and scientific review

The three parent discoveries used 239,760 development commands and 3,426.1 CPU seconds combined. The engineering search for a supporting grip added 94,059 commands and 1,420.3 CPU seconds including 18 development replays. The two additional reference corrections used no simulator search. Evaluation of 1,600 episodes used 1,266,289 commands and 17,739.2 CPU seconds. One hundred support replays used 77,667 commands and 1,175.7 CPU seconds. Scoring and load checks added 70.8 CPU seconds. Discovery reasoning cost and token totals are unavailable. The optical replay used 76,774 commands and 1,118.7 worker CPU seconds across 121 verified receipts including one extra feasibility trial. Verification added 1.7 CPU seconds. This excludes startup and partial work on two failed display workers, which remain in the separate allocation log.

Would a fresh shutter edge and full display framing better capture the intended goal? Should a brace count as a two-handed skill without sharing upward load? We are comparing grip under lateral force with the left arm active or parked. Replaying the undisturbed commands under the same force will test whether passive grip alone can explain any change. A separate registered instruction experiment will test whether a clearer goal helps new solvers discover the correct reference without access to prior controllers.

## Stability intervention

Bracing reduced peak camera displacement by 2.98 mm with live control and 3.00 mm during playback of undisturbed commands. On the same 24 layouts, late recovery could still depend on current measurements. [Paired study and feedback controls](dex11_bracing.md)

## Independent visual test

A fixed correction estimated from 16 development images gave 64/64 audited passes using just the reset image at deployment. A second image after grasp also gave 64/64. The second view beat uncorrected prediction but showed no advantage over the fixed correction. [Testing a second view](dex11_second_view.md)
