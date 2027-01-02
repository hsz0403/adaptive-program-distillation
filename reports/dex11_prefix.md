# Why did more persistent noise help the live detector?

Heuristic Learning · January 2, 2027 UTC · RQ2 · Explanatory analysis of previously opened tablet trials

On 50 fixed pre-contact paths, the risk of any early trigger with a live finger reading fell from 68.55% to 34.05% when noise became persistent. The mean number of above-threshold ticks stayed near 1.18. For the three-reading average, the same change raised the risk from 1.33% to 22.10%. Holding the variance after averaging fixed reversed that increase.

![Early trigger risk and expected number of triggering ticks by error correlation](../figures/dex11_prefix.png)

## What the controller did

In the [original closed-loop comparison](dex11_lag.md), increasing correlation improved the live detector from 4 to 16 strict passes and reduced the average from 34 to 20 out of 50. One hypothesis was that the time available for errors to arise had changed as the robot moved. Another was that errors became concentrated in a smaller fraction of episodes.

We independently reproduced the first advancement in all 450 original sensor-driven trials. Under independent errors the live detector advanced prematurely on 32 layouts and never reached the first key on 31. Under correlated errors these counts fell to 20 and 19. The average advanced prematurely on zero and 13 layouts. All detectors advanced at least once. These counts include an advancement followed by no contact as premature. They cannot establish what the robot would have done with a different detector.

## What happens when motion is held fixed

We used each clean live trajectory up to, but excluding, the first physical key contact. All 50 paths qualified. Contact was available only to the analyst. We drew 2,048 paired noise sequences on each path for each correlation and retained all eligible ticks, including those after a hypothetical early trigger. No motor action was changed. An alternative geometry check fixed at the clean values gave identical risks and counts. Mean exposure was 25.8 eligible ticks.

| Detector | Correlation | At least one hit | Mean hits per path | Mean if any |
|---|---:|---:|---:|---:|
| Live | 0 | 68.55% | 1.176 | 1.71 |
| Live | 0.9 | 34.05% | 1.175 | 3.45 |
| Average | 0 | 1.33% | 0.015 | 1.11 |
| Average | 0.9 | 22.10% | 0.944 | 4.27 |
| Average with adjusted input | 0.9 | 0.50% | 0.013 | 2.61 |

For the live detector, the expected count is a sum of individual crossing probabilities. At fixed geometry and marginal error distribution, changing temporal dependence alone leaves that sum unchanged. The probability of *at least one* crossing can change. Among affected paths, the number of crossing ticks doubled. A one-tick delay gave nearly identical risks.

For the average, positive correlation also raises the variance of the filtered error. When we reduced input noise to hold that variance at the white-noise level, the risk dropped below the independent case. This diagnostic changes the sensor precision and is unsuitable for ranking controllers. At fixed input noise the average had its highest risk at 0.9 among the four tested correlations, then fell to 10.07% at 0.99.

Relative to independent noise, the risk change at 0.9 was −34.50 percentage points for the live detector (95% interval −35.31 to −33.68) and +20.78 for the average (+19.64 to +21.94). The change in expected live hits was −0.0006 (−0.0152 to +0.0138). These descriptive intervals use 10,000 paired resamples of layouts. They do not account for controller discovery, finite noise draws as a separate variance component or multiple comparisons.

## Limits and next question

This secondary analysis reuses prior movements. It identifies a sensor effect before first contact. It cannot predict the rest of the closed-loop trajectory. Repeated above-threshold ticks are potential detections along a fixed motion. An actual controller can change that motion on the first one. A prospective test could compare detectors under matched distributions of durations and sensor spectra. Which spectra and decision windows would be defensible for a physical tablet setup?

The extra analysis used 12.994 CPU seconds and 16 allocated core seconds. It added no robot episodes, action commands, GPU use or paid API charges. Model usage remains unknown.

[Risk by detector and geometry](../tables/dex11_prefix_risk.csv) · [Original timing decisions](../tables/dex11_prefix_decisions.csv) · [Paired changes](../tables/dex11_prefix_changes.csv)
