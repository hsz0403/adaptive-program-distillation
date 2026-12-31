# When is persistent adaptation useful?

## A development screen, X01

A stored estimate could help a controller that misreads its joints. Can the same problem be solved within each fresh episode by feedback alone? We screened the frozen A4 controller, the same motor with parameter-aware compensation and all five frozen robust designs. These controls use no previous episode. The rows use 16 matched, independently generated start and device combinations. Score is the fraction of 1,000 actions meeting the Spin velocity criterion. The last column gives the informed minus A4 difference and a pointwise paired 95% percentile interval over starts, using 10,000 resamples. The feedback column averages the five existing programs before aggregation. This treats them as a fixed set.

| Sensor and motor setting | A4 | Informed | Robust mean | Informed gain [95%] |
|---|---:|---:|---:|---:|
| Nominal | .920 | .920 | .882 | .000 [.000, .000] |
| Fixed offsets | .030 | .920 | .871 | .889 [.844, .925] |
| Offsets and measurement noise | .036 | .899 | .766 | .863 [.816, .905] |
| Offsets and restart error | .026 | .804 | .806 | .778 [.645, .882] |
| Combined with motor uncertainty | .048 | .390 | .456 | .342 [.171, .526] |
| Offset extrapolation | .005 | .390 | .388 | .385 [.198, .584] |

The two constant angular errors were sampled independently and uniformly within ±0.35 radians. White noise had standard deviation 0.012 radians. The restart setting used 0.030 radians of episode-specific uncertainty plus 0.010 radians of measurement noise. The combined setting used 0.025 and 0.012 respectively and a common gain uniform from 0.82 to 1.18. Extrapolation pushed the absolute offset of each axis into 0.35 to 0.4725 radians. Noise is Gaussian. These are stress tests. None of the ranges estimates the frequency of hardware faults. The informed version removed the fixed bias and divided commands by the true gain before clipping. It had no foresight of the noise or restart error.

## Interpretation and limitations

One fixed program scored .938 with clean offsets, above the .920 informed mean. Another key observation is that simple gain cancellation did poorly in the combined condition. The corresponding .390 is identical across the two offset ranges by design because informed cancellation removes that difference. The comparison is a warning against treating a parameter-aware correction as a ceiling. Feedback is a strong alternative. No estimate of continued learning follows from these independent episodes.

X01 consumed 672 rollouts, 672,000 commands and 10.5 measured worker CPU seconds. No GPU or paid API was used. Discovery costs of these historical programs are separate. [Full screening table](../tables/x24_screen.csv)

## Next tests and review

A subsequent experiment should compare the same frozen program with updates enabled, reset every episode, frozen after the first support and swapped across devices. New independent start and change sequences should distinguish initial calibration from continued tracking. A robust controller and classical identification are essential controls. Would a reduction in startup loss justify persistent calibration if robust control already matches the full-episode average? Should motor gain uncertainty be retained only if recovery improves with a stronger reference?
