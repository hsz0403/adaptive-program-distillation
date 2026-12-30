# DexJoCo · Can lag be calibrated across tasks?

[Advisor briefing](../STATUS.md) · Exploratory evidence

## Question and motivation

Could a shared command delay provide more recoverable loss than the offset used in the first screen?

**Hypothesis.** A source pose hold reveals the delay, and advancing finger commands by that amount improves mouse success relative to an unrelated delay.

## Design and comparison groups

This exploratory replay diagnostic adds an integer lag uniform from two to eight control steps on all 16 finger channels. The arm is unaffected. A 40-step tongs pose hold uses only proprioception to estimate the first response relative to a factory reference. Compensation previews a known command schedule.

Compare nominal, uncompensated, globally fixed preview of eight steps chosen on eight separate tongs devices, true lag, same-device and reciprocal donor predictions.

**Sample and metrics.** 16 new devices with restored demonstration scenes per task, eight swap pairs. Scenes overlap the preceding offset study. Success counts and paired differences in fractions with 95% intervals from 10,000 pair resamples.

## Results and uncertainty

| Restored scene | Nominal | Reset | Fixed | Known | Same | Swap | Same − swap [95%] | Same − fixed [95%] | Known − reset [95%] |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| pinch tongs | 16 | 8 | 9 | 15 | 15 | 9 | +0.3750 [+0.1250, +0.6250] | +0.3750 [+0.1250, +0.6875] | +0.4375 [+0.2500, +0.6250] |
| click mouse | 16 | 13 | 13 | 15 | 15 | 13 | +0.1250 [-0.1250, +0.3750] | +0.1250 [-0.1250, +0.4375] | +0.1250 [+0.0000, +0.3125] |

The classical probe had zero mean absolute lag error on these devices.

## Compute and API costs

Measured 393.52 CPU seconds and zero failed jobs. No GPU, paid API or cloud charges.

## Interpretation and limitations

This perturbation affects tongs. On mouse, only three pairs of condition outcomes at the device level favored matching and one favored swapping.

**Negative results and caveats.** The mouse interval spans zero. A noise-free lag is unusually easy to identify. Preview relies on a planned action sequence. Restored scenes cannot establish autonomous control on new starts.

## Next experiment

Test the locked vision retrieval baseline on new scenes with the same lag distribution before any synthesis.

**For scientific review.** Is planned command preview a credible deployment intervention? Which feedback restrictions should a fair baseline share?
