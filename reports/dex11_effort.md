# What does another search buy?

## Testing a stopping rule

A three-trial check would have stopped 13 of 33 Heuristic Learning searches at five minutes. Charging the checks left a 17.7% reduction in simulator commands, below the registered 20% requirement. Across 1,056 new paired starts the rule lost 10 official passes and 65 passes under the additional physical, role and depth checks. A stricter stopping rule preserved all observed totals but cost 7.8% more commands than continuing every search. [Paired comparison and cost audit](dex11_routing.md)

January 2, 2027 UTC · Six-hour sensing study review · RQ1 and RQ3

Among three independent Heuristic Learning searches per task, every task had a program with at least 90 official passes in 100 trials. Nine tasks met the same threshold for intended hand roles and six also met the sampled depth screen. If a search stopped at the first program to meet the hand-role threshold, the three-try ceiling would cost 1.93 million discovery and validation commands across eleven tasks, averaged over all orders. This is a retrospective scenario.

![Expected coverage and simulated commands for one to three attempts](../figures/dex11_retry_budget.png)

## What the accounting measures

Suppose a developer can inspect a completed search before asking a coding agent to try again. How much more coverage could this buy with a stricter acceptance rule? Reuse the [controlled discovery study](dex11_replication.md). Every task has three independent searches with the same one-hour and 80,000-command ceilings. Consider all six orders of each existing triple. For each order, charge the entire discovery and all 100 evaluation episodes of every attempted program. Simulate stopping at the first to cross the stated screen or exhausting a ceiling of one, two or three. Count all unsuccessful attempts. No earlier test was reopened for tuning. These are counterfactual orderings of historical searches. None of the agents actually used this stopping rule.

For a task with *h* qualifying programs, the probability of finding at least one in *k* tries drawn without replacement is one minus the number of size-*k* subsets of the 3 − *h* failures divided by the number of size-*k* subsets of all three. Sum these probabilities across the eleven tasks for expected coverage. For costs we also verified each program's probability of being reached by counting the possible preceding failures. This independently reproduced all enumerated command totals. The six permutations are exhaustive conditional on a given triple. They do not add independent agents or estimate the uncertainty of a fourth discovery.

## The acceptance rule changes the economics

Each screen requires at least 90 passes in 100 historical evaluation starts. The task event requires physical evidence as well as the native success flag. The role screen also checks the intended use of both hands where applicable. The final screen additionally requires hand overlap no deeper than 5 mm at the sampling instants. This is a diagnostic sensitivity analysis. It does not establish physical safety.

| Screen | Expected tasks with one try | Up to two | Up to three | Total commands with up to three | Development CPU seconds |
| --- | ---: | ---: | ---: | ---: | ---: |
| Official | 10.33 | 10.67 | 11 | 1,447,254 | 8,893 |
| Physical event | 9.33 | 10.33 | 11 | 1,624,803 | 10,289 |
| Hand roles | 7.33 | 8.33 | 9 | 1,930,648 | 12,672 |
| Plus depth screen | 3.33 | 5.00 | 6 | 2,776,433 | 16,860 |

Under the role criterion, the last increment from two to three tries buys two thirds of a task on average for about 346,330 commands per additional qualifying task. With the additional depth screen it buys one task at roughly 618,417 commands. This calculation includes expenditure on tasks that never qualify. The ratio is an average over orders. It cannot indicate which future task would benefit. It would be incorrect to treat a different endpoint as a price premium for the same delivered quality.

## Can the historical screen predict new performance?

We froze a separate check before reading the new replication outcomes. Only the second and third original discoveries remain eligible, because we have already evaluated the first in the [channel study](dex11_channel.md). The fresh check asks whether a program with 90/100 historical passes reaches 45/50 on the full-feedback arm of the new matched layouts. It counts false acceptances and false rejections. Coverage receives zero if neither program passed screening or if the accepted one misses the fresh threshold. No post-test substitution. The two orders and both ceilings have frozen acceptance weights. The threshold concerns an observed pass fraction, without a lower-bound guarantee. The historical calculation remains retrospective.

## Limits and next decision

The retry analysis reuses 33 historical searches and their validation records. There are no new simulation commands. The three-try role scenario includes 1,053,432 development commands, 877,216 validation commands and 12,672 measured discovery worker CPU seconds on average. Counts are rounded separately. These scenario costs overlap the original expenses. Model inference cost is unknown. We include the activity time recorded by each agent session, which can include queue waits. The CPU column excludes model inference, review effort and validation CPU. A benchmark command does not have a fixed dollar value. A fourth attempt might be cheaper, more expensive or less productive than this small sample suggests. We have no evidence for a universal stopping rule, a price comparison to neural policies or a prescription for robot hardware.

A decision for scientific review is whether future discovery budgets should be spent retrying the same task description or clarifying the physical requirement. The [randomized instruction study](dex11_instruction.md) suggests task wording can change hand behavior even when the official score is saturated. The costs and success rates of those additional searches stay outside the three-try scenario.

[Order averages for each task](../tables/dex11_retry_tasks.csv) · [Budget totals and marginal costs](../tables/dex11_retry_cost.csv) · [Frozen two-program screening weights](../tables/dex11_retry_frozen.csv) · [Original discovery expenses](../tables/dex11_controlled_cost.csv)

Assignment columns are the probabilities of stopping with each historical discovery. Their sum can be less than one due to abstention. Count denotes attempted searches. Elapsed is the sum of recorded activity times in seconds. Charged combines validation and development commands. The row totals are expectations over discrete orders.
