# How much can ego RGB reveal?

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
