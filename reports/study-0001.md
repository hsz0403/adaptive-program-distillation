# What survives a memory swap?

[Advisor briefing](../STATUS.md) · Exploratory evidence

## Question and motivation

A large gain over cold start can arise even when the device identity is wrong. We asked whether classical identification retains more of the advantage of correctly matched memory.

**Hypothesis.** The reward difference between correct and swapped memory will be larger for classical system identification (SI) than for the compressed student.

## Design and comparison groups

This is a post hoc decomposition of the completed Finger study. Both estimators consumed the same source histories. No controller, candidate, start or device was changed. We computed the matched-minus-donor contrast for each estimator and subtracted the two contrasts within each pair.

Controls were cold start, swapped memory from another device and matched memory, with the first student fit and SI compared on identical starts.

**Sample and metrics.** 48 primary pairs and 16 extrapolation pairs, two devices each and 16 starts per condition. Entries are differences in mean step reward with two-sided 95% intervals from 5,000 whole-pair resamples. All four terms share each draw.

## Results and uncertainty

| Distribution and task | Donor vs cold | Student match effect | SI match effect | SI minus student match effect |
|---|---:|---:|---:|---:|
| Primary spin | +0.0950 [+0.0757, +0.1148] | +0.0093 [+0.0040, +0.0154] | +0.0651 [+0.0503, +0.0815] | +0.0558 [+0.0431, +0.0705] |
| Primary turn | +0.0030 [-0.0044, +0.0100] | -0.0018 [-0.0071, +0.0032] | +0.0268 [+0.0133, +0.0416] | +0.0286 [+0.0148, +0.0437] |
| Extrapolated spin | +0.0412 [+0.0288, +0.0547] | -0.0022 [-0.0043, -0.0006] | +0.0022 [+0.0009, +0.0035] | +0.0044 [+0.0022, +0.0069] |
| Extrapolated turn | +0.0805 [+0.0542, +0.1104] | +0.0056 [-0.0036, +0.0160] | -0.0027 [-0.0140, +0.0080] | -0.0083 [-0.0245, +0.0064] |

## Compute and API costs

Secondary analysis used 0.413 CPU seconds. No new simulator episodes or model calls. Incremental paid API and rented hardware charges were $0.

## Interpretation and limitations

The donor contrast measures the benefit that survives replacing the source state with another device’s state. The final column tests how much more sensitive SI is to matching. A positive value can reflect more accurate same-device state, more harmful donor state, or both.

**Negative results and caveats.** This analysis reuses the original sample and has no independent confirmation. The primary student did not establish a practical transfer advantage. The extrapolation split has fewer pairs and a narrower range of gains.

## Next experiment

Repeat the comparison on a fresh development sample with donors stratified by actuator similarity.

**For scientific review.** Should donor mismatch be treated as a graded intervention, and how should a useful match effect be distinguished from a costly mismatch?
