# Can a robot tell when it can skip a measurement?

## Additional fixed controls

Active microwave timing changed 60 of 64 command streams. Its only extra physical failure involved one sample of food against the oven above the 5 mm overlap limit. In a four-layout assembly replay, estimating noise online gave no extra insertions over a fixed threshold. With shared finger noise it spent 0.262 more readings per episode at the tested lower doses. [Evidence](dex11_control_checks.md)

## Matched path replay

On four development layouts with four push directions each, the median assembly position error was 9.04 mm after an immediate measurement and 0.66 mm after a late one. The comparison holds the motion fixed. [Mechanism audit](dex11_settle.md)

January 2, 2027 UTC · Heuristic Learning · RQ2 and RQ3 · Assembly development experiment

In four assembly layouts tested with and without a push, a conditional third measurement preserved all eight physical insertions with 20 readings. Always measuring used 24 readings. Two per episode gave five insertions with 16 readings. No trial passed the separate two-hand check. The sensing rule was engineered after an earlier negative result. It used a frozen Heuristic Learning motor and predictor.

![Insertion counts and analytical sensitivity of the decision](../figures/dex11_decision.png)

## Why this test?

[Asking immediately after a disturbance](dex11_active.md) previously fell short of a fixed late reading. We left that failed timing comparison closed. The new hypothesis is that proprioception can tell the program **whether** it needs that late reading. Its timing stays fixed. A positive result would show selective sensing within one episode. No program is revised during execution and no memory carries over to the next episode.

## Matched trials

Use the same frozen primary assembly motor and an independently generated assembly observer throughout. At 50 Hz the program sees robot measurements. External object measurements arrive at reset and command 138. The optional third arrives at 265. An engineered alarm watches for a change in the measured fingers from command 145 through 265. It never sees future frames, force, contact or evaluator flags. We applied a horizontal force of five peg weights for two commands at a hidden start from 160 through 200. This deliberate stress test covers four different directions once each. Pair each layout with a sham.

| Schedule | Sham insertions | Push insertions | Mean readings | Both hand roles |
| --- | ---: | ---: | ---: | ---: |
| Two readings | 4/4 | 1/4 | 2.0 | 0/8 |
| Always add one | 4/4 | 4/4 | 3.0 | 0/8 |
| Add on alarm | 4/4 | 4/4 | 2.5 | 0/8 |

The alarm fired one command after each push and never in sham. Official success agreed with physically witnessed insertion throughout. The role screen also requires the other hand to hold the tray. This motor relies on the table. We checked common starts, action histories, actual measurements, intervention and playback. The conditional run reproduced its chosen fixed branch. No trials were excluded.

For 1/4 and 4/4 the marginal Wilson 95% intervals are 4.6 to 69.9% and 51.0 to 100%. Each row uses the same four independent layouts. A lottery that pays for the third reading in half the episodes without knowing the disturbance would also use 2.5 measurements on average. Its expected insertion fraction on these paired branches is 81.25%, a descriptive 18.75 points below the observed conditional result. The lottery does not match realized cost on every episode. Varying the assumed push share from 10% to 90% changes both expected cost and advantage. We make no claim about the prevalence of such disturbances.

## Can independent sensor error invalidate the saving?

The saving depends on precise finger readings. Under an illustrative independent noise model, a standard deviation of 0.05 mrad per joint leaves less than one chance in a billion to skip the third reading. This calculation concerns the measurement decision alone. The issue is repeated testing. Let each of the 16 finger measurements have independent Gaussian error of standard deviation $s$ per step. The second difference has variance $6s^2$. For any fixed clean motion, translating a spherical Gaussian away from a centered ball can only decrease its probability inside. If the norm threshold is $h$, an upper bound on the probability of skipping the reading is

$$
\Pr(\mathrm{skip}) \leq \left[F_{\chi^2_{16}}\left(\frac{h^2}{6s^2}\right)\right]^{41}.
$$

The 121 successive tests overlap. We use only the 41 disjoint three-sample windows for this bound. At 0.040 mrad the upper bound is 11.91%. At 0.050 mrad it falls below $10^{-9}$. The bound quantifies lost savings, not reduced insertion. An alarm that always fires reproduces the more expensive branch. Correlated noise or a fixed bias behaves differently. Hardware noise has not been measured.

## Check on the recorded robot motion

We first verified identical measurements up to the decision and identical preceding actions on both fixed branches. We then added noise only to the alarm calculation, used 512 simulated noise draws per load and layout, and looked up the outcome of the chosen branch. Each draw was shared across noise levels and load states. All other inputs, including finger measurements used by the motor and predictor, stayed clean.

| Noise per joint | False alarms on 2,048 sham draws | Detected pushes on 2,048 draws |
| --- | ---: | ---: |
| None | 0 | 2,048 |
| 0.010 mrad | 68 | 2,048 |
| 0.025 mrad | 598 | 2,048 |
| 0.040 mrad | 2,048 | 2,048 |
| 0.050 mrad | 2,048 | 2,048 |

At 0.050 mrad a more conservative threshold calibrated to the assumed noise level rejected all sham cases while detecting every push. This comparison gives the alternative knowledge of the noise scale. Both rules preserved every insertion across all eight noise levels on the paired branches. These virtual decisions still come from only four layouts. A fresh replication with the same noise calculations is registered. A further test would need to corrupt the actual inputs to the motor and predictor.

## Prospective decision

Before opening these pilot scores we froze a 64-layout comparison. It requires at least a ten-point improvement over a cost-matched lottery, a positive paired 95% lower limit, at least 0.20 readings saved per episode, at most five points lost against always measuring, and a one-sided 95% upper limit of 5% on layouts with any loss. The analysis resamples intact pairs of layouts, preserving both load states and a separate donor control. Should a practical budget also charge the continuous precision of the finger measurements required to save one external observation?

Simulation and verification of 24 pilot episodes with 12,818 commands used 238.22 CPU seconds and 248 allocated core seconds. The five allocations accrued 1,931 eligible queue seconds in total. The noise check used 2.03 more CPU seconds and four allocated core seconds after a 665-second queue. The fixed-schedule lottery and noise check add no physical trials. Earlier motor and observer discovery are excluded. No GPU time or new paid inference. Model usage and dollar cost are unknown.

[Outcomes](../tables/dex11_decision_pilot.csv) · [Push frequencies](../tables/dex11_decision_mixes.csv) · [Calculated bounds](../tables/dex11_decision_bound.csv) · [Decision noise](../tables/dex11_decision_noise.csv) · [Cost](../tables/dex11_decision_compute.csv)

Load 1 is push and 0 is sham. The methods off, on and live denote two readings, always adding the third and selecting by alarm. Alerts report the diagnostic detector on each path. Grant counts late readings delivered. Witness counts physical insertions. Role and qualified add the hand requirement and the 5 mm sampled overlap screen. The computation table includes independent replay and verification. Trial timers only cover the stage being timed.
