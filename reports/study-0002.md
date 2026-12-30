# How often does reuse hurt a device?

[Advisor briefing](../STATUS.md) · Exploratory evidence

## Question and motivation

A small population mean can conceal large losses on individual devices. How frequently do such losses occur?

**Hypothesis.** If the student is a dependable substitute for target calibration, large losses should be uncommon under a matched budget.

## Design and comparison groups

This is a secondary analysis of stored turn outcomes. Each device contributes its mean reward over the same fresh starts for each condition. We count differences strictly above 0.05 and strictly below negative 0.05. No new simulation, fitting or selection was performed.

Comparisons include cold start, another device’s state, same-budget direct calibration and classical identification.

**Sample and metrics.** 96 primary devices with 16 starts each. Percentile intervals use 5,000 resamples of 48 exchange pairs. Devices within a pair remain together. The middle portion includes ties and changes at or within the threshold.

## Results and uncertainty

| Comparison | Loss over 0.05 [95% interval] | Gain over 0.05 [95% interval] |
|---|---:|---:|
| Student vs cold | 10.4% [4.2%, 17.7%] | 12.5% [5.2%, 20.8%] |
| Student vs swapped | 10.4% [5.2%, 16.7%] | 5.2% [1.0%, 10.4%] |
| Student vs direct calibration | 27.1% [17.7%, 36.5%] | 7.3% [2.1%, 13.5%] |
| Student vs classical identification | 29.2% [19.8%, 39.6%] | 6.2% [1.0%, 12.5%] |
| Classical identification vs cold | 11.5% [4.2%, 19.8%] | 29.2% [19.8%, 38.5%] |

## Compute and API costs

Secondary processing used 0.315 CPU seconds. No model calls or incremental paid API and cloud charges.

## Interpretation and limitations

These percentages measure the frequency of observed device-level changes. They complement the mean contrasts in the original study.

**Negative results and caveats.** A loss relative to direct calibration can mean a missed improvement rather than deterioration below cold start. Finite test starts introduce classification noise. No acceptable risk ceiling was specified.

## Next experiment

Estimate device-level uncertainty on a new sample and prespecify a risk tolerance.

**For scientific review.** Should deployment require a bound on the loss fraction as well as mean noninferiority?
