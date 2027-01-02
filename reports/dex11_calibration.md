# Does one grasp supply enough information for insertion?

January 2, 2027. Independent paired evaluation of an engineering extension. The motor is a previously frozen two-hand assembly program. A correction estimated from a single tray grasp restored 128/128 supported insertions at nominal mass and 127/128 with randomized mass. Simple displacement correction yielded 81/128 and 76/128. No memory passed between trials.

![Native and physically supported insertions, with late error interventions](../figures/dex11_tray_calibration.png)

## Hypothesis and test

A tray grasp constrains the true relation between the hand and the tray. We expected a development-fitted correction to outperform simply subtracting the usual displacement during a grasp. The test used 128 fresh layouts. Each carried a constant horizontal tray measurement error with uniform direction and radius uniform from 3 to 6 mm. The peg and robot readings remained exact. The four methods shared each layout and error, first at nominal mass and then with native mass randomization. The latter can correlate load with geometry. These 1,024 executions contain 128 matched units.

We locked the controller, fitting procedure, controls and threshold before the new cases. The primary contrast was official completion at nominal mass. The fitted method gained **28.1 percentage points** over simple correction, paired 95% interval **20.3 to 35.9**, with 36 wins and no losses. Exact two-sided McNemar p = 2.91 × 10⁻¹¹. This met both the 20-point observed effect threshold and the 5% significance test. Intervals for changes use 10,000 resamples of whole starts. Marginal Wilson intervals and other contrasts are descriptive.

| Tray measurement | Official at nominal mass | Supported | Official at randomized mass | Supported | Mean residual, nominal / randomized |
|---|---:|---:|---:|---:|---:|
| Raw | 37 | 15 | 40 | 19 | 4.407 / 4.407 mm |
| Simple correction | 92 | 81 | 89 | 76 | 2.329 / 2.357 mm |
| Fitted correction | 128 | 128 | 127 | 127 | 0.189 / 0.252 mm |
| Exact reference | 128 | 128 | 128 | 128 | 0 / 0 mm |

Every cell has 128 starts. The independent audit requires a carried peg, geometric passage, sustained seating, both holds and a tray clear of the table at entry. Reconstructing all trajectories found no sampled overlap beyond 5 mm in a supported insertion. The worst failed raw trial reached 151 mm of simulated overlap. That trajectory is physically implausible and remains a failure. Samples at 50 Hz can miss faster contacts.

## A failure despite a 0.402 mm residual

In the sole failure of the fitted method, the peg struck the rim at step 308 with a 3.01 mm lateral offset. Both grip checks failed by step 310. Excessive overlap appeared much later at step 744. A late collision cannot explain the first miss.

We replayed that single layout under both loads and crossed an early measurement bias with the measured late residual. Under the randomized load the biased grasp succeeded when we removed the residual. Starting with a clean grasp and introducing the late residual alone reproduced a wall strike at step 308 and a failed insertion. All four nominal-load replays succeeded. The figure reports radial distance at geometric entry, which can occur after contact in a failed attempt. These eight privileged interventions isolate one local failure. They give no estimate of the frequency of this mechanism.

**Scope.** This is supervised development of a fixed correction applied during an episode. The apparatus makes only one channel inaccurate, and the motor already knows how to manipulate the tray. A useful next falsification is to change the peg measurement independently or alter the load independently of geometry. Would a fitted correction still help when grip compliance and measurement bias become difficult to distinguish?

Assembly used 700,914 actions and 10,136.9 simulation CPU seconds. The single-layout diagnostic added 5,406 actions and 90.1 CPU seconds.

[Rates and timings](../tables/dex11_tray_calibration.csv) · [All contrasts](../tables/dex11_tray_calibration_pairs.csv) · [Physical failures](../tables/dex11_tray_failure_stages.csv) · [Replay summary](../tables/dex11_tray_replay.csv)
