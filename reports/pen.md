# Does short probing help with a new pen?

[Advisor briefing](../STATUS.md) · [Aggregate outcomes](../tables/pen.csv) · **Same-goal development experiment**

## Question and hypothesis

A new pen can change grip dynamics. We asked whether a few observed drops improve the next attempt by at least five percentage points over a robust global choice.

## Setup, controls and sample

We checked the original Unitree simulator judge against two repeated identity replays per diameter. The same original controller passed 111 of 128 reference drops at 16 mm and 113 of 128 at 17.6 mm. Descriptive 95% Wilson intervals are 79.76% to 91.54% and 81.56% to 92.77%. These are two fixed scenes, not a population of independent pens.

In a separate study with feedback after each drop, we varied diameter, mass, inertia and scene friction. Eight development pens selected the global action from five options. Sixteen new pens received ten probes each and fourteen fresh confirmation starts each. The score requires touching the pen, avoiding floor contact and completing at least ten effective turns within a minute. We compare the original action, a fixed global choice, per-object empirical choice, swapped histories, adaptive exploration and random search.

## Evidence on new pens

| Method | Success | Difference from fixed in percentage points [95% interval] |
|---|---:|---:|
| Global fixed | 83.48% | Reference |
| Per-pen empirical | 80.80% | −2.68 [−8.93, 2.23] |
| Swapped history | 80.36% | −3.13 [−8.94, 1.35] |
| Original action | 79.46% | −4.02 [−9.82, 0.89] |
| Adaptive exploration | 79.46% | −4.02 [−9.82, 0.00] |
| Random search | 80.36% | −3.13 [−9.82, 3.12] |

We resampled eight exchange pairs 5,000 times. All methods faced the same confirmation starts. The reference and feedback experiments differ in observation budget.

## Costs, failures and limits

Reference replay consumed about 376 CPU seconds. The multi-object study used 1,398 event CPU seconds across 1,003 distinct simulated calls. Paid API and rented compute charges were $0. A single-pen pilot favored local choice by one of eight drops. The gain disappeared on independent pens. Only eight independent pairs and a narrow action menu limit the conclusion.

## Next experiment and review question

Estimate how often additional probes reverse the selected action on new development pens. Is the global strategy already robust, or does the trial budget make action rankings too noisy?
