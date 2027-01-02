# Does averaging help because it delays the decision?

Heuristic Learning · January 2, 2027 UTC · RQ2 · Prospective mechanism test

At the same finger noise level, averaging three readings beat a one-step delay by 58 percentage points with independent errors and 12 points with persistent errors. The paired difference between these advantages was 46 points, with a 97.5% interval of 30 to 62. The live detector improved from 4 to 16 strict passes out of 50 when the errors became correlated. The average fell from 34 to 20. The fixed schedule remained at 11.

![Strict tablet passes for each detector and paired contrasts by noise correlation](../figures/dex11_lag.png)

## Motivation and design

A [previous comparison](dex11_signal.md) found a large gain from a short average under independent sensor noise, but it missed the clean-preservation requirement. A three-sample trailing mean delays a linear ramp by one sample. We added a control that reads the preceding value without averaging. Both rules have the same lag on a ramp, although their nonlinear decisions can differ.

After a four-layout integration test we froze all four variants of the same inherited controller. We evaluated 50 fresh paired layouts with a persistent tablet pose bias of 1 mm and one degree. Each layout received three types of finger measurements, including an exact channel. The random errors had a marginal standard deviation of 0.25 mrad. We coupled the independent and stationary autoregressive processes through their innovations. The latter used a lag coefficient of 0.9. The pose bias, motor and native timing stayed fixed.

| Method | Clean finger | Independent errors | Correlated errors |
|---|---:|---:|---:|
| Fixed schedule | 30 / 11 | 30 / 11 | 30 / 11 |
| Live reading | 50 / 38 | 5 / 4 | 22 / 16 |
| One-step delay | 50 / 34 | 7 / 5 | 21 / 14 |
| Three-reading mean | 50 / 34 | 49 / 34 | 27 / 20 |

Cells give official and strict passes, each out of 50. The strict screen adds clean key order, continuous left-hand support and sampled overlap at most 5 mm. An independent replay reconstructed the sensor input and the action trace. All trials executed. The mean and delay tied on clean counts. Under independent errors the mean matched its clean total but lost two previously successful layouts and gained two others.

## Paired evidence

The first primary contrast compared the mean with delay under independent noise. There were 29 wins, no losses and 21 ties. The 97.5% interval was +42 to +74 points. The second measured how much of this advantage disappeared with correlation. Of the 50 layouts, 24 showed erosion and one showed the reverse. Both primary contrasts passed the 15-point requirement and had positive lower limits. We used 20,000 paired resamples of complete layouts with Bonferroni adjustment for the two questions. The remaining 12-point advantage under correlation is descriptive.

A second calculation enumerated the discrete empirical bootstrap distribution by convolving each layout difference distribution 50 times. It reproduced the first interval. For the second it gave +28 to +62 points. Monte Carlo uncertainty at a discrete endpoint explains the two-point difference. The decision is unchanged under either calculation. The registered simulation intervals remain primary.

## What changes with correlation?

The measured adjacent correlations were −0.0014 and 0.8999 over 60,000 synthetic samples per process. Both measured standard deviations were 0.251 mrad. For stationary errors with variance σ² and adjacent correlation ρ under this model, the variance of the three-reading average is σ²(3 + 4ρ + 2ρ²)/9. The standard deviation of the averaged noise is therefore 58% of the original at ρ = 0 and 96% at ρ = 0.9. This calculation concerns input errors. It cannot by itself predict task completion.

The live detector advanced before the first recorded key-1 contact on 32 layouts with independent noise and 20 with correlated noise. For the mean the corresponding counts were zero and 13. Persistent noise might give a raw detector fewer distinct chances to cross a threshold early. We registered a replay that applies multiple noise sequences to the same clean movement before first contact. The replay can isolate false detections given fixed motion. It cannot establish closed-loop recovery.

## Limits and cost

The study varies the time structure of synthetic sensor noise on one tablet motor. An offline design change improves some conditions but does not show learning after deployment. The synthetic amplitudes have no hardware calibration. This experiment estimates differences across layouts for these four implementations. It cannot establish a probability of discovering a good detector. Should a reusable filter be tested against multiple noise spectra before it can be called robust?

The 600 new evaluation trials used 228,500 commands, 3,880.35 CPU seconds and 3,977 allocated core seconds including verification. The 48 pilot runs used 17,798 commands, 307.49 CPU seconds and 319 core seconds. No GPU or additional paid API cost. Prior discovery costs are separate. Model usage and inference costs remain unknown.

[All counts, missing transitions and timing](../tables/dex11_lag_counts.csv) · [Paired effects and enumeration](../tables/dex11_lag_pairs.csv) · [Noise checks](../tables/dex11_lag_noise.csv) · [Resource ledger](../tables/dex11_lag_cost.csv)

## Matched movement follow-up

On 50 fixed pre-contact paths, the risk of any early trigger with a live finger reading fell from 68.55% to 34.05% when noise became persistent. The mean number of above-threshold ticks stayed near 1.18. [Explanatory analysis](dex11_prefix.md)
