# Which pose measurements matter?

January 2, 2027 · RQ2 · Development evidence from inherited Heuristic Learning motors and researcher-designed estimators.

After a shared early peg correction, late position updates yielded 12/12 physical insertions and late orientation updates yielded 1/12. Five timed full readings also yielded 12/12. None of these trials met the two-hand requirement. These are development comparisons on 12 reused assembly layouts under exact, metered object sensing. The controller already knew how to insert the peg. Its observation schedule was designed with that motion in mind.

![Physical assembly counts and monocular hammer localization](../figures/dex11_sparse_pose.png)

## Timing and content in assembly

The earlier [image study](dex11_ego.md) found that even a perfect initial state and one later exact peg measurement could leave a failed insertion. We asked whether the residual error came mainly from orientation or translation. We kept the controller, 50 Hz robot state, wrist predictor, native physics and terminal checks fixed. All 12 archived layouts from the original development panel were paired. These tests use exact external measurements and contain no RGB inference.

After the initial packet, the tray and table stayed at their measured reset values. All late comparisons received a full peg observation at action 220. At each of the next 144 ticks we supplied the measured position, the measured orientation or both. The unmeasured component followed the measured motion of the right wrist. The timed conditions used four or five full peg readings after reset. We verified that withheld fields could be removed on replay without changing the motor input. No outcome feedback reached the program.

| Measurements | Total reads per episode | Official | Physical | With both holds | Any overlap above 5 mm |
|---|---:|---:|---:|---:|---:|
| All external channels, continuous¹ | 392.4 mean | 12 | 12 | 0 | 0 |
| Initial only¹ | 1 | 0 | 0 | 0 | 9 |
| Initial and one peg pose¹ | 2 | 0 | 0 | 0 | 6 |
| Peg continuous after reset | 392.4 mean | 12 | 12 | 0 | 0 |
| Late full pose | 146 | 12 | 12 | 0 | 0 |
| Late position only | 146 | 12 | 12 | 0 | 0 |
| Late orientation only | 146 | 2 | 1 | 0 | 9 |
| Four timed updates | 5 | 12 | 12 | 0 | 0 |
| Five timed updates | 6 | 12 | 12 | 0 | 0 |

¹ Earlier controls on the same scenes. The physical check requires right-hand transport, passage and sustained bottom seating. All counts are out of 12. The strongest role test requires both grasps at entry. The overlap column screens any sampled contact. Success, seating and use of the second hand are separate claims.

At command 309, median peg translation error was 13.93 mm with orientation updates alone. The worst sampled overlap reached 18.68 mm in that arm. With position updates alone the remaining median angular error was 1.90 degrees and every scene passed the physical check. These paths can diverge once the controller receives different measurements. The errors describe the resulting trajectories. They cannot by themselves identify a tolerance threshold. Earlier full-pose information could also be doing much of the work.

We registered a follow-up on 64 new matched layouts after a two-layout preflight. It crosses four choices for the first correction and four choices for subsequent sparse readings, with continuous feedback as a separate reference. We will test a position advantage of at least 20 percentage points with a positive lower bound after the initial shared correction. This tests sparse timing on a frozen motor. We make no claim about the minimum possible number of observations. [Commands and geometry](../tables/dex11_peg_channels.csv)

## The same motion can reverse the ranking of estimators

On a single shared movement, carrying the estimated peg with the wrist increased position error before contact from 1.02 to 116.61 mm. During transport the same rule cut error from 201.15 to 18.61 mm. This is a mechanism check on one movement. We replayed the recorded robot motion from one sample-and-hold trial and gave all four observers the same 2 Hz sampling clock. These are root mean square position errors at unmeasured times. The phase labels use withheld contact and motion evidence only after the estimates are recorded. The 97 pre-contact observations and 273 transport observations still come from a single trajectory.

After the final hold the switching observer reached 90.31 mm error, compared with 76.82 mm for sample-and-hold. Inferring attachment does not guarantee accurate release. This pilot uses the trajectory induced by one of the comparison methods and may favor it. The registered replication uses common continuous-reference trajectories and includes the independently discovered assembly observers. The question for review is whether average accuracy over an entire episode can obscure failure during the short interval in which the motor uses a measurement. [Phase summaries including empty phases](../tables/dex11_common_motion.csv)

## A separate single-image hammer test

On 12 fixed-camera development images, modeling occlusion reduced median hammer translation error from 44.26 to 4.23 mm with matched optimization. Both fits missed the tool on all 12 randomized views. The nominal camera calibration and part geometry are assumed known. We used only ego RGB to estimate the work surface and tool pose. A portion of the tool head can be hidden by the surface. The full-silhouette fit can explain the smaller outline by placing the tool too far away. Both new fits used the same starting points and mechanical bounds. Accounting for the visible portion reduced translation error in all 12 paired images. Eight estimates fell within 5 mm, versus zero for the complete silhouette.

The earlier full-geometry correction alone worsened range. We therefore include both earlier versions and the matched optimization control. The residual error in estimated nail position reached 32.17 mm despite a median of 3.23 mm. Median visible-geometry processing time was 116.5 ms on fixed views, longer than a 20 ms control period. These are cached-image measurements. An independent control run is needed to establish whether better localization produces an actual loaded strike. No randomized-view accuracy is reported conditional on detection because no tool was detected. [Failures, latency and absolute errors](../tables/dex11_hammer_localization.csv)

## Cost and scope

The 72 new assembly trajectories cost 39,532 commands and 422.88 worker CPU seconds plus 38.09 verification CPU seconds. Four forecasts on the archived movement added 2.57 CPU seconds and no simulations. The two matched image fits on 24 stored frames took 3.40 CPU seconds including verification. No new images were rendered. Counting the 12 old scenes again would overstate the number of independent layouts. We report descriptive counts and matched development differences. The small repeatedly inspected scenes do not supply confirmatory uncertainty. A generalization claim requires unseen configurations and a separate test of camera variation. No program changed its executable source during deployment.
