# How much can ego RGB reveal?

## Does a late image arrive in time?

A second RGB image reduced median mouse click-point error from 18.54 to 1.65 mm in the nine layouts that reached it. All 12 layouts produced physical clicks in both conditions. Adding a late-click and contact screen left 0/12 passes with one image and 1/12 with two. At 500 Hz, 11 of the 12 image-guided pushes had already exceeded 5 mm of hand overlap before the second reading. Even an exact mouse pose at that time produced only 1/12 late clicks within the limit. [Mouse experiment](dex11_mouse_vision.md)

## Additional camera measurements

On six new development layouts a second ego image reduced median hammer face error at planning from 20.8 to 5.3 mm. One frame produced 1/6 loaded strikes within the hand contact limit. Two frames produced 6/6, as did privileged control. The reset detector localized both landmarks within 15 mm on 10/12 fixed scenes and 0/12 under official visual randomization. Changing just the viewpoint or just the lighting and table appearance also gave 0/12. This second panel measures localization only. [Verification and costs](dex11_hammer_vision.md)

## Which shape belongs in the camera model?

On 12 fixed-camera development images, modeling occlusion reduced median hammer translation error from 44.26 to 4.23 mm with matched optimization. Both fits missed the tool on all 12 randomized views. [Matched development tests](dex11_sparse_pose.md)

January 2, 2027. Rendering preflight complete. No visual task success is claimed.

In eight short paired scenes across mouse, hammer, assembly and photography, an ego-only rendering path matched all 40 native ego frames exactly. Maximum tested state difference was zero. Median CPU-rendered step time was 1.413 s for native rendering, 0.467 s for ego alone and 0.00636 s without images.

We tested one fixed and one randomized visual layout per task. Each matched triple used one reset and four identical actions, with native cameras, ego output only, or rendering disabled. We compared robot readings, simulated joint positions and velocities, controls, motion targets, rewards and episode flags. The test retained the photographic display effect and omitted unused views only. Camera checks use 640 by 640 RGB arrays from the native front view on single-arm tasks and back view on paired tasks. Median reset times were 2.286, 1.079 and 0.00084 seconds respectively. Step medians pool 32 steps per mode. These are descriptive throughput measurements on a small set of workers with no randomized timing order.

Rendering preflight used 115.1 worker CPU seconds across 24 short sequences. The 96 subsequent development images used 63.8 CPU seconds. The sensor broker pilot used 1,600 commands and 18.33 CPU seconds. Startup costs and per-step costs are distinct.

A follow-up produced 96 initial development images on 12 new layouts per task crossed with fixed and randomized visuals. We verified that changing the visual conditions preserved the measured physical start. One fixed mouse view showed substantial monitor occlusion. We have yet to quantify its frequency. The localization diagnostic below now covers all four tasks. The photographic display needs a longer timing check.

The visual program may access requested ego pixels, robot proprioception, the public task and declared geometry. We exclude live camera calibration, simulator object state, reset metadata, depth, segmentation, hidden fixtures, contacts and progress. Report fixed, randomized and novel cameras separately. Exact render matching over four steps cannot establish equivalence over full manipulation episodes.

[Preflight timing and equivalence checks](../tables/dex11_ego_preflight.csv) · [Study design](dex11_world.md)

## What can the first image localize?

A fixed ego camera located the peg and tray within 5 mm on 10/12 images each. With the same calibration under official visual randomization the counts fell to 0/12 for both. Each of four tasks contributes 12 initial layouts, each observed twice, for a total of 96 RGB images. We kept the original 640 × 640 ego pixels and the same nominal calibration in both conditions. The program had no dynamic extrinsics, segmentation, depth or access to reset metadata. It used known physical dimensions, resting orientation classes, a table of known width, geometric projections and silhouettes. Predictions were saved before comparison to physical state. A failed result serialization was repeated with the same image estimates and conversion of integer counts.

| Landmark | Fixed detections | Median error when detected | Randomized detections | Median error when detected |
|---|---:|---:|---:|---:|
| Mouse pad | 12/12 | 0.99 mm | 8/12 | 516 mm |
| Hammer handle color center relative to body origin | 12/12 | 68.3 mm | 3/12 | 294 mm |
| Nail | 12/12 | 1,244 mm | 5/12 | 156 mm |
| Peg | 12/12 | 2.18 mm | 12/12 | 278 mm |
| Tray | 12/12 | 2.13 mm | 8/12 | 403 mm |
| Logo | 12/12 | 7.25 mm | 1/12 | 1,935 mm |
| Camera dark region relative to body origin | 12/12 | 17.8 mm | 12/12 | 209 mm |

Detection means the routine returned a finite location, including false positives. Missing predictions remain failures for all threshold rates. The nail fit can return an implausible position. A good result on the pad leaves the mouse unlocalized. The two crude color centers are deliberately weak landmarks. For the fixed assembly camera the median rotation errors were 0.04° on the peg and 0.12° on the tray. The fixed image estimates took a median 31.9 ms on assembly. The camera perturbation, appearance and segmentation errors remain confounded under native randomization.

**Open audit.** One part of the subsequent assembly trial failed an independent recomputation tolerance of 10⁻⁹ for the same image. We have retained the original estimates and failure. We are testing numerical reproducibility before interpreting the deployment trials.

**Next test.** Can a motor insert accurately after seeing only one fixed-camera image? Compare against the same forecaster with the exact initial reading, one additional exact measurement during transport and full privileged input. All four use the same development starts. Initial pose accuracy alone provides no closed-loop score.

[Landmarks, missing outputs, latencies and tolerance counts](../tables/dex11_image_landmarks.csv)

## January 2. A first image resolves the starting pose better than the grasp

**One ego image yielded two official assembly passes in 12 development starts. Neither passed the physical insertion audit. Exact initialization plus a single later peg measurement gave 12 entries and no complete insertions.** All four conditions, including uninterrupted state, used the same inherited assembly motor on the same 12 fixed-camera layouts. It does not require a second hand to move the tray. The image condition used cached predictions from one 640 × 640 ego image with fixed nominal calibration and known shapes. Subsequent estimates used only the measured robot and prior predictions. The other arms supplied exact poses as diagnostic comparisons. None used a learned perception model. Layouts were already used to test geometry. These are development results with no held-out reliability claim.

| External information | Queries across 12 trials | Official | Entry recognized | Physical insertion | Both holds at entry |
| --- | ---: | ---: | ---: | ---: | ---: |
| Initial RGB | 12 | 2 | 0 | 0 | 0 |
| Exact initial state | 12 | 0 | 0 | 0 | 0 |
| Exact initial state plus peg at command 220 | 24 | 0 | 12 | 0 | 0 |
| Continuous exact feedback | 4,709 | 12 | 12 | 12 | 0 |

The right hand carried the peg at some point on all 48 paths. Both official image successes included 30 consecutive bottom seating samples but lacked a verified entry with a clear path and prior carry. They remain official passes. The continuous reference achieves physical seating without satisfying the two-hand role. In the image arm the median initial peg position error was 2.18 mm. It reached 31.1 mm by command 219. Exact initialization alone produced almost the same 31.1 mm at that point. After a fresh measurement at 220, median error returned to 1.95 mm at 250 and 3.12 mm at 280. Even the small residual may matter near the socket. These data do not isolate angular error, movement after entry or changes in the controller's internal state. A separate privileged experiment is comparing later translation, orientation and complete poses.

### Reproducibility exception

A verification worker twice failed the original absolute tolerance of one part in a billion. Two full image sweeps with the simulation stack loaded before the fitting library reproduced the discrepancy on one tray quaternion, with a maximum difference of 1.779 × 10⁻⁹ in a coordinate. Both standalone fitting and fitting-library-first import reproduced all 12 saved poses exactly. This implicates software initialization, without identifying the underlying numerical library. We retained both failures, kept the same tolerance, independently refit the pixels outside the simulator and repeated all four trajectory audits in a separate location. The earlier 36 verified records matched exactly. All 48 original trajectories passed the separate audit with the original delivery hashes. No policies were changed or episodes repeated. The result applies to cached perception on this stack. Median perception time was 31.9 ms, above the 20 ms control interval, excluding rendering. The trial does not establish real-time feasibility.

### A pose can be pointed in the right direction but far away

In a new geometric fit on the 12 hammer development images, the median tool orientation error was 0.53 degrees but the median origin error was 100.7 mm. No tool origins and ten nail locations were within 5 mm. Both detections were absent on all 12 paired randomized-camera images. A review of the nominal part geometry found a misplaced metal feature in the perception model. A separate development test changes that dimension alone. This first detector remains a negative result.

[All four assembly conditions](../tables/dex11_ego_insertion.csv) · [Pose errors](../tables/dex11_ego_pose_error.csv) · [Hammer fitting](../tables/dex11_ego_tool.csv) · [Costs](dex11_costs.md)

## January 2. A corrected part dimension made perception worse

We corrected just the position of a metal feature in the hammer's nominal shape model. On the same 12 fixed-camera development images median origin error increased from 100.7 to 143.3 mm and median orientation error from 0.53 to 1.46 degrees. Neither version produced a tool location within 5 mm. Both failed to detect the tool and nail on the 12 matched visually randomized images. This falsifies the explanation that the misplaced feature alone accounted for the earlier range error. We next need to test segmentation and monocular range separately. [Aggregate results](../tables/dex11_claw_followup.csv)
