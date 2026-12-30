# Does the right device’s memory help on a new goal?

[Advisor briefing](../STATUS.md) · [Aggregate table](../tables/finger.csv) · **Independent simulation, exploratory**

## Question and hypothesis

A robot may collect measurements while performing useful work. We asked whether those observations can improve another controller before it sees a single target calibration trial. The hypothesis required the matched student to beat both cold start and a swapped state by at least 0.05 mean reward, with each paired 95% interval above zero.

## Design and controls

In the Finger simulation, one controller spins the mechanism and another aligns its tip. A device retains the same two hidden actuator multipliers across tasks. Five passive source episodes produce a two-number state. Only commands and public sensor readings enter estimation. The controllers were fixed before evaluation. Test episodes reset independently and produce no feedback for calibration.

Comparators include reset, a global constant tuned in development, the partner’s state, classical system identification (SI), no labels, shuffled labels, privileged compensation and direct target adaptation. The privileged controller still faces action limits. Direct adaptation uses five target episodes and a target-specific estimator. SI on source histories provides a closer estimator match.

## Sample and endpoints

The primary distribution contains 48 independent pairs with actuator multipliers between 0.70 and 1.00. An additional 16 pairs have multipliers between 0.55 and 0.67. Each device receives 16 matched starts per condition. We average reward over control steps, then over starts. We resample exchange pairs 5,000 times. The panels show the first of three fits. The other fits appear in the [label study](labels.md).

![Paired target contrasts and equal-time learning curves](../figures/transfer.png)

## Quantitative evidence

| Student minus comparator | Mean difference | Paired 95% interval |
|---|---:|---:|
| Spin, reset | +0.1044 | [0.0840, 0.1243] |
| Spin, donor | +0.0093 | [0.0040, 0.0154] |
| Spin, tuned constant | +0.0171 | [0.0122, 0.0224] |
| Turn, cold | +0.0012 | [−0.0064, 0.0088] |
| Turn, donor | −0.0018 | [−0.0071, 0.0032] |
| Turn, direct | −0.0240 | [−0.0371, −0.0122] |
| Turn, SI | −0.0250 | [−0.0379, −0.0131] |

SI beat its own donor on turn by 0.0268 [0.0133, 0.0416]. Its contrast against five direct target episodes was +0.0010 [−0.0022, 0.0049]. The student’s reward curve averaged 0.3296 over zero to ten additional target episodes versus 0.3498 for direct adaptation, normalized by the budget interval. On extrapolation, the student gained 0.0861 [0.0582, 0.1170] over cold start and just 0.0056 [−0.0036, 0.0160] over its donor.

## Costs, failures and limits

The evaluation used 1,407.61 event CPU seconds over 110,592 tests and 3,200 support episodes, with no execution failures, no deployment model calls and $0 incremental paid API or cloud charges. Compared with cold start, 10.4% of primary devices lost more than 0.05 on turn. The source result missed the required donor and fixed margins. The [feasibility screen](feasibility.md) also failed. Later hypotheses are exploratory. We cannot equate this simulated perturbation with field wear.

## Next experiment and review question

Cross the calibration task with the estimator family under matched sensor and time budgets. Should a future confirmatory test require a minimum gain over the donor as its first endpoint?
