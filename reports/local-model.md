# Can a small local model produce informative states?

[Advisor briefing](../STATUS.md) · **Separate source-only diagnostic**

## Question and hypothesis

Can a locally available model supply device estimates more accurate than a constant and generate a legal updater? A valid output shape alone cannot establish that observations influence the answer.

## Design, sample and controls

We ran Qwen3-1.7B in two separate rounds after the held-out study. Each round contained 96 histories from 16 training and eight fidelity devices, with four nested prefixes per device. Each episode was reduced to six observations. We changed the numeric example and the presentation format for the second round. Separate generation used matched, shuffled and absent labels across three attempts per condition per round. We compared gain error with a 0.85 constant on the same valid prefixes.

## Evidence and uncertainty

| Measure | Initial format | Revised format |
|---|---:|---:|
| Valid estimates | 91/96 | 69/96 |
| Valid fidelity prefixes | 31/32 | 24/32 |
| Mean absolute gain error | 0.0884 | 0.3088 |
| Constant error | 0.0787 | 0.0810 |
| Accepted programs after restricted normalization | 0/9 | 1/9 |

All 91 valid answers in the first round copied the given example. The sole accepted candidate in the second round always returned the neutral state. The other 17 candidates failed syntax, interface, range or execution checks. No candidate entered the held-out comparison.

The [device-level diagnostic](../tables/local-model.csv) gives retrospective 95% bootstrap intervals for the error difference from the constant. Prefixes from each device are resampled together. Missing responses remain in the validity counts. Error estimates condition on valid predictions and can be biased by selective failure.

## Costs and limits

Across both rounds, 569,655 input tokens and 9,291 generated tokens used 230 seconds of GPU allocation, including startup, with $0 incremental API or rented hardware charges. A small local model with short histories cannot settle how well a strong teacher performs. Multiple changes between rounds prevent attributing the difference to one prompt feature.

## Next experiment and review question

Vary the numeric example alone while keeping observation length fixed. Should invalid estimates incur a prespecified fallback loss or be modeled as a separate reliability endpoint?
