# What survives selection on independent devices?

[Advisor briefing](../STATUS.md) · Exploratory evidence

## Question and motivation

Does selecting a better imitation of an analytic teacher preserve useful device information across tasks?

**Hypothesis.** Fidelity-aware selection should raise the target advantage of correct over swapped memory with little loss on spin.

## Design and comparison groups

Evaluate all six locked rules on three archived and three fresh matched-label pools. A ranks source reward, B teacher fidelity, C their combination, D adds size, E constrains error and F uses the Pareto frontier. Within each pool the six proposals are shared. Five spin episodes provide the first 96 samples each. Public sensor and command histories are the only updater inputs. Device generation follows the freeze.

Same-device state, another device in the same group, training mean from 16 devices, reset, tuned fixed, true gain and direct calibration from five target episodes. The tuned turn state equals reset. An archived student and SI receive additional graded swaps.

**Sample and metrics.** 60 new devices in ten independent groups of six with independent uniform gains from 0.70 to 1.00. Four matched fresh starts per device and task. The primary endpoint is own minus uniformly sampled other. Report per-step reward, absolute gain error and the fraction of devices losing over 0.05 versus reset. Average three fits within each family and resample whole groups 5,000 times for paired 95% intervals. Identical simulation inputs run once.

## Results and uncertainty

| Family and rule | Gain MAE | Spin | Turn | Spin match effect | Turn match effect [95%] | Turn loss vs reset > 0.05 |
|---|---:|---:|---:|---:|---:|---:|
| student | 0.0688 | 0.2378 | 0.3534 | 0.0126 | -0.0118 [-0.0310, +0.0045] | +0.0667 [+0.0000, +0.1333] |
| si | 0.0014 | 0.2862 | 0.4027 | 0.0876 | +0.0463 [+0.0250, +0.0675] | +0.0667 [+0.0000, +0.1333] |
| oldA | 0.0675 | 0.2394 | 0.3563 | 0.0143 | -0.0033 [-0.0201, +0.0136] | +0.0667 [+0.0222, +0.1222] |
| oldB | 0.0371 | 0.2523 | 0.3720 | 0.0342 | +0.0006 [-0.0212, +0.0244] | +0.1167 [+0.0611, +0.1722] |
| oldC | 0.0432 | 0.2561 | 0.3670 | 0.0364 | +0.0001 [-0.0213, +0.0224] | +0.1111 [+0.0500, +0.1778] |
| oldD | 0.0432 | 0.2561 | 0.3670 | 0.0364 | +0.0001 [-0.0213, +0.0224] | +0.1111 [+0.0500, +0.1778] |
| oldE | 0.0371 | 0.2523 | 0.3720 | 0.0342 | +0.0006 [-0.0212, +0.0244] | +0.1167 [+0.0611, +0.1722] |
| oldF | 0.0478 | 0.2476 | 0.3632 | 0.0257 | +0.0008 [-0.0228, +0.0256] | +0.1111 [+0.0611, +0.1722] |
| freshA | 0.0163 | 0.2896 | 0.3908 | 0.0850 | +0.0397 [+0.0135, +0.0664] | +0.1000 [+0.0444, +0.1556] |
| freshB | 0.0015 | 0.2856 | 0.4033 | 0.0866 | +0.0469 [+0.0258, +0.0681] | +0.0722 [+0.0222, +0.1278] |
| freshC | 0.0029 | 0.2861 | 0.3967 | 0.0863 | +0.0384 [+0.0177, +0.0598] | +0.0944 [+0.0333, +0.1611] |
| freshD | 0.0029 | 0.2861 | 0.3967 | 0.0863 | +0.0384 [+0.0177, +0.0598] | +0.0944 [+0.0333, +0.1611] |
| freshE | 0.0163 | 0.2896 | 0.3908 | 0.0850 | +0.0397 [+0.0135, +0.0664] | +0.1000 [+0.0444, +0.1556] |
| freshF | 0.0063 | 0.2873 | 0.3972 | 0.0856 | +0.0396 [+0.0192, +0.0611] | +0.0889 [+0.0333, +0.1556] |

### What changes relative to reward-only selection?

| Rule minus A | Spin change | Turn change | Turn match effect change |
|---|---:|---:|---:|
| oldB | +0.0129 [+0.0048, +0.0215] | +0.0157 [-0.0092, +0.0411] | +0.0039 [-0.0178, +0.0276] |
| oldC | +0.0167 [+0.0108, +0.0228] | +0.0107 [-0.0080, +0.0299] | +0.0033 [-0.0149, +0.0233] |
| oldD | +0.0167 [+0.0108, +0.0228] | +0.0107 [-0.0080, +0.0299] | +0.0033 [-0.0149, +0.0233] |
| oldE | +0.0129 [+0.0048, +0.0215] | +0.0157 [-0.0092, +0.0411] | +0.0039 [-0.0178, +0.0276] |
| oldF | +0.0082 [+0.0020, +0.0144] | +0.0070 [-0.0079, +0.0225] | +0.0041 [-0.0114, +0.0199] |
| freshB | -0.0040 [-0.0051, -0.0028] | +0.0125 [+0.0068, +0.0186] | +0.0073 [-0.0063, +0.0203] |
| freshC | -0.0035 [-0.0047, -0.0022] | +0.0059 [+0.0024, +0.0102] | -0.0013 [-0.0190, +0.0137] |
| freshD | -0.0035 [-0.0047, -0.0022] | +0.0059 [+0.0024, +0.0102] | -0.0013 [-0.0190, +0.0137] |
| freshE | +0.0000 [+0.0000, +0.0000] | +0.0000 [+0.0000, +0.0000] | +0.0000 [+0.0000, +0.0000] |
| freshF | -0.0023 [-0.0032, -0.0012] | +0.0064 [+0.0026, +0.0108] | -0.0001 [-0.0168, +0.0145] |

### Graded mismatch

We compare the first archived student with classical system identification (SI). Each row gives reward with correct memory minus reward with another state. Distance is Euclidean in the true two-gain space and never enters the deployed program. The nearest, middle and farthest are ranks 1, 3 and 5. The random donor can overlap any rank.

| Reference | Distance | Student spin | Student turn | SI spin | SI turn |
|---|---:|---:|---:|---:|---:|
| near | +0.0793 [+0.0735, +0.0855] | +0.0066 [-0.0013, +0.0149] | -0.0095 [-0.0310, +0.0099] | +0.0343 [+0.0262, +0.0434] | +0.0393 [+0.0242, +0.0547] |
| mid | +0.1652 [+0.1466, +0.1828] | +0.0107 [+0.0023, +0.0223] | +0.0001 [-0.0212, +0.0175] | +0.1007 [+0.0766, +0.1274] | +0.0191 [-0.0106, +0.0481] |
| far | +0.2423 [+0.2242, +0.2592] | +0.0234 [+0.0100, +0.0393] | -0.0081 [-0.0223, +0.0050] | +0.1379 [+0.1200, +0.1587] | +0.0519 [+0.0102, +0.0895] |
| random | +0.1556 [+0.1385, +0.1739] | +0.0126 [+0.0055, +0.0204] | -0.0118 [-0.0310, +0.0045] | +0.0876 [+0.0739, +0.1031] | +0.0463 [+0.0250, +0.0675] |
| pop | — | +0.0080 [+0.0027, +0.0137] | -0.0069 [-0.0197, +0.0046] | +0.0569 [+0.0439, +0.0695] | +0.0430 [+0.0096, +0.0773] |
| reset | — | +0.1211 [+0.1027, +0.1414] | +0.0058 [-0.0158, +0.0222] | +0.1696 [+0.1545, +0.1870] | +0.0551 [+0.0163, +0.0939] |
| fixed | — | +0.0171 [+0.0119, +0.0228] | +0.0058 [-0.0158, +0.0222] | +0.0656 [+0.0518, +0.0790] | +0.0551 [+0.0163, +0.0939] |
| direct | — | — | -0.0495 [-0.0845, -0.0125] | — | -0.0003 [-0.0011, +0.0009] |

Spin mean reward was reset +0.1167 [+0.0991, +0.1317], fixed +0.2206 [+0.2075, +0.2341], truth +0.2861 [+0.2850, +0.2872].

Turn mean reward was reset +0.3476 [+0.2800, +0.4045], fixed +0.3476 [+0.2800, +0.4045], truth +0.4041 [+0.3560, +0.4535], direct +0.4030 [+0.3547, +0.4516].

Decompose matched minus random into matched minus training mean plus training mean minus random. On turn the mean-minus-random term was -0.0050 [-0.0250, +0.0120] for the archived student and +0.0033 [-0.0245, +0.0288] for SI. Negative values mean donors did better than the mean.

[All batches and paired contrasts](../tables/selection_transfer.csv) · [Rules and source-only validation](study-0003.md). The CSV uses d for own minus comparator and risk for the device fraction losing over 0.05. Program variance averages the two coordinates. Timing is in microseconds. The paired change rows compare with rule A in the same family.

## Compute and API costs

31,560 distinct simulated episodes including support, each 20 simulated seconds. Measured 430.57 simulation CPU seconds, 12.03 isolated extraction CPU seconds and 0.64 analysis CPU seconds. No fallback, deployment inference or incremental paid API and cloud charges. Setup and scheduling overhead are excluded.

## Interpretation and limitations

In fresh pools, fidelity-only minus reward-only increased turn reward by +0.0125 [+0.0068, +0.0186] and changed the matching effect by +0.0073 [-0.0063, +0.0203]. Spin reward decreased by about 0.004. Archived student spin is increasingly sensitive to distance. Its turn scores show no clear gradient. SI has a larger turn match effect, with a nonmonotonic distance profile.

**Negative results and caveats.** The gain in average target reward does not establish a larger device-specific benefit. The fresh generator changed the representation. Between-family differences cannot isolate selection. Only ten independent groups and four starts per device limit precision. The intervals are exploratory, conditional on these pools, with no multiplicity correction.

## Next experiment

Replicate the within-pool contrast on a more sensitive task. Compare with a source-only model writer and a common fixed estimator.

**For scientific review.** How large a source sacrifice is acceptable? Should an improvement over population memory be required alongside the swap endpoint?
