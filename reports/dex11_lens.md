# Does the saved photograph contain the subject?

January 2, 2027 · Heuristic Learning for dexterous manipulation · RQ1, RQ2 and RQ3

One reset RGB image and wrist-based tracking yielded 8/8 official photographs, with both hands performing their roles. The subject met the crop boundary in every saved image. None passed the separate framing audit. One exact post-lift pose correction restored 8/8 audited captures. A second RGB view reduced median optical-axis error from 8.70° to 1.17° on these same eight paths. A fixed calibration could explain much of this improvement.

![Official task success, hand roles, full sensor and saved crop on eight paired layouts](../figures/dex11_lens_captures.png)

### Is a single image enough to locate both objects?

At reset, a classical image program had to locate the handheld camera and a printed disk from a 640 × 640 ego image. It used known nominal geometry, calibration and resting orientation. Constraining the inferred height by the visible table reduced median camera center error from 20.82 to 3.94 mm. It passed 12/12 fixed-view starts versus 0/12 for unconstrained height. The joint criterion requires camera and disk positions within 10 and 25 mm respectively and direction within 2°. With official visual randomization, both versions passed 0/12. No randomized trial yielded estimates of both landmarks. Missing detections were retained. Subsequent manipulation trials therefore address the fixed calibration setting only.

### Where did the first photograph fail?

Eight further paired layouts shared the same unmodified bimanual motor. A deployment observer saw reset RGB and 50 Hz proprioception. The robot either kept its initial object estimate or moved the estimated camera with the left hand after the intended grasp. A diagnostic arm additionally received one exact camera-object pose at control index 255. Another received full simulator poses throughout. Neither privileged arm is a pure RGB result.

| Condition | Official | Both hand roles | Complete geometric crop | Optical pass | Commands | Trial CPU seconds |
|---|---:|---:|---:|---:|---:|---:|
| Full state | 8/8 | 8/8 | 8/8 | 8/8 | 3,841 | 68.16 |
| Hold reset pose | 0/8 | 0/8 | 0/8 | 0/8 | 8,000 | 159.90 |
| Carry pose | 8/8 | 8/8 | 0/8 | 0/8 | 3,494 | 90.82 |
| Carry and one exact update | 8/8 | 8/8 | 8/8 | 8/8 | 3,756 | 95.53 |

The median rotation error in the carried estimate was 8.85° at step 200, 16.78° at 255 and 17.55° at 410. All eight carried estimates supported a left hold and a fresh right shutter action. Maximum sampled hand overlap was 2.11 mm in that arm. The entire disk fit within the square sensor. The saved photograph had a different aspect ratio, so this agreement with the benchmark left a visible framing error. The hold condition triggered the shutter in four attempts but never succeeded.

We replayed all 32 trajectories. The largest absolute state difference was zero. At the first shutter event, the reconstructed crop matched the simulator's cached image. An evaluator-only mask of the disk touched the saved boundary in all eight carry cases and the full sensor boundary in none. The optical check requires a nonempty disk clear of the crop edge, the existing physical witness, both roles, native success and a fresh final shutter contact. The mask never reached the motor or observer. This replay is a post hoc check on the registered geometric endpoint. It is not an independent replication. Marginal Wilson 95% intervals are 67.6 to 100% for 8/8 and 0 to 32.4% for 0/8.

### Could a second image correct the error?

We preserved the pre-correction trajectories, projected nominal geometry onto the second ego image and sealed all predictions before comparing them with evaluator measurements. The variants below use the same eight examples. The selected visual fit minimized median optical-axis error subject to a center error constraint. The full aggregate table retains unsuccessful variants.

| Development estimate | Median axis error | Median full rotation error | Median center error |
|---|---:|---:|---:|
| Carried estimate | 8.70° | 16.78° | 13.88 mm |
| Refine translation alone | 8.70° | 16.78° | 14.85 mm |
| Refine complete pose | 1.17° | 1.31° | 6.81 mm |
| Fixed transform from seven other layouts, privileged diagnostic | 1.33° | 1.86° | 4.06 mm |

Fitting the complete pose took a median 49.5 ms, excluding rendering. That exceeds two 20 ms control intervals. A robot that must respond immediately would encounter a timing constraint. The near match from an offline fixed transform is also a competing explanation. Repeated settling of the camera in the hand may allow the program to omit a fresh image entirely. The privileged diagnostic used evaluator poses only in this offline comparison.

We registered a test of a second RGB measurement against a single fixed transform estimated exclusively from development images and wrist measurements. The reset-only carry and privileged controls remain in the study. Will the new image improve complete photographs once this calibration is available? Can the improvement survive time delay or a different grip?

This is a development study with one frozen Heuristic Learning motor and engineered perception. The exact correction is privileged. Offline image fitting does not establish success in a new episode.

Localization, the 32 live trials, optical replay and offline fitting used 1,017.21 CPU seconds and 1,070 allocated core seconds. No new paid API or GPU was used. The original motor, shared reset images and historical development have separate costs. Model inference cost is unknown.

[Reset accuracy](../tables/dex11_lens_reset.csv) · [Captures](../tables/dex11_lens_captures.csv) · [Tracking](../tables/dex11_lens_trajectory.csv) · [All fits](../tables/dex11_lens_fit.csv) · [Costs](../tables/dex11_lens_costs.csv)
