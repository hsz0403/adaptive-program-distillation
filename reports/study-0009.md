# How much depends on exact sensor readings?

[Advisor briefing](../STATUS.md) · Exploratory evidence

## Question and motivation

Can precision from a noiseless simulation survive measurement error?

**Hypothesis.** Independent errors in joint sensors will degrade the clean inverse solutions. The deterioration may vary with estimator design.

## Design and comparison groups

This is an added diagnostic after the independent study. Keep all programs fixed. Perturb only the first two positions and velocities in recorded spin histories with independent Gaussian errors. Standard deviations for angles are shown below. Velocity deviations are the corresponding values divided by 0.02 seconds. Commands, contact, dynamics and the realized trajectory stay fixed. All programs see identical draws.

Use the four selected model programs, the separate model-authored analytical estimator and legacy SI, each paired with its clean measurement.

**Sample and metrics.** Eight previously collected source fidelity devices, five histories each. One clean run and four repeated noise realizations at each nonzero level per device. Average absolute gain error over coordinates and realizations, then resample eight devices 5,000 times for descriptive 95% intervals.

## Results and uncertainty

| Frozen program | Clean | 0.0001 rad | 0.001 rad | 0.01 rad |
|---|---:|---:|---:|---:|
| unlabeled | 1.39e-16 [8.33e-17, 2.01e-16] | 0.00206 [0.00187, 0.00227] | 0.00889 [0.00694, 0.0111] | 0.0239 [0.0163, 0.0311] |
| aligned | 3.47e-16 [2.84e-16, 4.23e-16] | 0.00012 [9.59e-05, 0.000145] | 0.00158 [0.00128, 0.00195] | 0.0127 [0.00967, 0.0157] |
| shuffled | 5.97e-08 [4.66e-08, 7.41e-08] | 0.000104 [8.21e-05, 0.000131] | 0.00129 [0.000973, 0.00169] | 0.0143 [0.0112, 0.0176] |
| corrupted | 3.47e-06 [2.71e-06, 4.24e-06] | 6.37e-05 [5.16e-05, 7.78e-05] | 0.000597 [0.000475, 0.000702] | 0.00561 [0.00464, 0.00642] |
| authored | 2.29e-16 [1.25e-16, 3.47e-16] | 0.00024 [0.000158, 0.000331] | 0.00229 [0.00157, 0.00311] | 0.0199 [0.0123, 0.0301] |
| si | 0.00131 [0.000897, 0.00174] | 0.00121 [0.00081, 0.00162] | 0.00139 [0.000983, 0.00188] | 0.0095 [0.00678, 0.0126] |

## Compute and API costs

Measured 18.20 CPU seconds. No simulation, new model calls, GPU, paid API or cloud charges.

## Interpretation and limitations

The no-label winner’s gain MAE rose to 0.0239 at the highest noise level. The corrupted-label winner had the lowest error there. The aligned winner had error 0.0127 at the same level. This order is inconsistent with a simple ranking by label quality.

**Negative results and caveats.** Each writer selected a different estimator. Noise was added to a recording and is independent between sensors. There is no closed-loop reward estimate, replication across writers or claim that corrupted labels cause robustness.

## Next experiment

Cross the same estimator families with the same label interventions. Use a calibrated sensor model and collect fresh histories.

**For scientific review.** What noise spectrum and delay would be physically credible? Should robustness be evaluated as a selection objective on development data?
