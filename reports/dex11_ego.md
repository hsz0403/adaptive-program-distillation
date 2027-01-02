# How much can ego RGB reveal?

January 2, 2027. Rendering preflight complete. No visual task success is claimed.

In eight short paired scenes across mouse, hammer, assembly and photography, an ego-only rendering path matched all 40 native ego frames exactly. Maximum tested state difference was zero. Median CPU-rendered step time was 1.413 s for native rendering, 0.467 s for ego alone and 0.00636 s without images.

We tested one fixed and one randomized visual layout per task. Each matched triple used one reset and four identical actions, with native cameras, ego output only, or rendering disabled. We compared robot readings, simulated joint positions and velocities, controls, motion targets, rewards and episode flags. The test retained the photographic display effect and omitted unused views only. Camera checks use 640 by 640 RGB arrays from the native front view on single-arm tasks and back view on paired tasks. Median reset times were 2.286, 1.079 and 0.00084 seconds respectively. Step medians pool 32 steps per mode. These are descriptive throughput measurements on a small set of workers with no randomized timing order.

Rendering preflight used 115.1 worker CPU seconds across 24 short sequences. The 96 subsequent development images used 63.8 CPU seconds. The sensor broker pilot used 1,600 commands and 18.33 CPU seconds. Startup costs and per-step costs are distinct.

A follow-up produced 96 initial development images on 12 new layouts per task crossed with fixed and randomized visuals. We verified that changing the visual conditions preserved the measured physical start. One fixed mouse view showed substantial monitor occlusion. We have yet to quantify its frequency. The next diagnostic is localization from pixels under a stated nominal camera calibration, then closed-loop testing on independent layouts. The photographic display needs a longer timing check.

The visual program may access requested ego pixels, robot proprioception, the public task and declared geometry. We exclude live camera calibration, simulator object state, reset metadata, depth, segmentation, hidden fixtures, contacts and progress. Report fixed, randomized and novel cameras separately. Exact render matching over four steps cannot establish equivalence over full manipulation episodes.

[Preflight timing and equivalence checks](../tables/dex11_ego_preflight.csv) · [Study design](dex11_world.md)
