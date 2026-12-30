# What does reward-only selection discard?

[Advisor briefing](../STATUS.md) · [Selector means](../tables/selectors.csv) · [All batches](../tables/selector_batches.csv)

## Question and hypothesis

Our hypothesis is that prioritizing fidelity preserves more device information at a small source cost. A student can earn high source reward while discarding details of how each device behaves. We tested whether choosing by agreement with the analytic teacher preserves more variation between devices and how much source reward changes. Paired transfer on independent devices is required to tell whether that variation is useful.

## Design and controls

We reused 72 archived candidates in 12 six-program batches. Reward-only selection recovered all 12 archived winners byte for byte. The primary comparison uses the three matched-label batches. The nine remaining batches cover shuffled labels, unlabeled and generic feature controls. Their teacher-aware rerankings are diagnostics because giving these selectors clean validation labels changes the controls.

We generated 18 fresh programs in three six-program batches on the same 16 source training devices. Each batch had four proposals and two revisions based on the strongest initial source reward. The fresh family fits local motion models to effective commands inferred from analytic teacher labels. It varies the motion features and the degree of outlier filtering. These are researcher-designed inductive biases. A comparison across the old and fresh families changes both the representation and generator, so only comparisons within a pool isolate selection. No foundation model supplied per-example labels.

Each rule ranked the same six programs within each batch. R is mean spin reward over eight validation devices, each with six shared starts and 1,000 steps per start after five support episodes. E is absolute student to teacher error averaged equally over the same devices, both state coordinates and nested history lengths of 1, 3, 5 and 10 episodes. Each support episode contributes 96 recorded observations. Size is measured in UTF-8 bytes. Rules and coefficients were fixed before rescoring.

| Rule | Selection criterion |
| --- | --- |
| A | Maximize R |
| B | Minimize E |
| C | Maximize R − E |
| D | Maximize R − E − 0.01 times size in KiB |
| E | Maximize R subject to E ≤ 0.05, falling back to B when infeasible |
| F | Keep nondominated triples of reward, error and size. Choose the closest point to the componentwise ideal using squared distance scaled by each full-pool range. |

No separate fidelity devices, hidden physical values or target outcomes entered the ranking. This source-only diagnostic used archived reward records for existing candidates and new spin simulations for the fresh pool.

## Source validation results

The table gives three-batch means with descriptive 95% bootstrap intervals over eight paired validation devices. Variance is the sample variance across devices at five episodes, averaged over the two state coordinates and batches. Latency is median / p95 wall time per five-episode update in microseconds. Measurements use 12 repetitions per device and program after warm-up, including initialization inside the interpreter and excluding interpreter startup and input serialization.

| Pool | Rule | Mean reward [95% CI] | Teacher MAE [95% CI] | Variance | Bytes | Latency µs |
| --- | --- | --- | --- | --- | --- | --- |
| old | A | 0.26412 [0.24180, 0.28069] | 0.06105 [0.04718, 0.07550] | 0.001679 | 972.0 | 392 / 410 |
| old | B | 0.24947 [0.22870, 0.26867] | 0.03916 [0.03020, 0.04940] | 0.005692 | 975.3 | 391 / 411 |
| old | C | 0.25673 [0.23957, 0.27235] | 0.04563 [0.03872, 0.05344] | 0.004531 | 973.7 | 393 / 411 |
| old | D | 0.25673 [0.23957, 0.27235] | 0.04563 [0.03872, 0.05344] | 0.004531 | 973.7 | 393 / 411 |
| old | E | 0.24947 [0.22870, 0.26867] | 0.03916 [0.03020, 0.04940] | 0.005692 | 975.3 | 391 / 411 |
| old | F | 0.25262 [0.23079, 0.27251] | 0.04888 [0.04247, 0.05602] | 0.003969 | 972.7 | 385 / 411 |
| fresh | A | 0.28827 [0.28537, 0.29074] | 0.01654 [0.01209, 0.02141] | 0.007468 | 619.3 | 547 / 649 |
| fresh | B | 0.28075 [0.27735, 0.28381] | 0.00099 [0.00081, 0.00117] | 0.008522 | 1074.7 | 779 / 863 |
| fresh | C | 0.28474 [0.28236, 0.28702] | 0.00365 [0.00306, 0.00427] | 0.008439 | 859.0 | 680 / 746 |
| fresh | D | 0.28474 [0.28236, 0.28702] | 0.00365 [0.00306, 0.00427] | 0.008439 | 859.0 | 680 / 746 |
| fresh | E | 0.28827 [0.28537, 0.29074] | 0.01654 [0.01209, 0.02141] | 0.007468 | 619.3 | 547 / 649 |
| fresh | F | 0.28560 [0.28297, 0.28819] | 0.00688 [0.00569, 0.00803] | 0.008234 | 813.7 | 647 / 742 |

### Paired changes relative to reward-only selection

These intervals independently resample eight validation devices and three generation batches in 10,000 paired bootstrap draws. Each draw retains pairing across rules. Negative error changes mean closer agreement. All intervals condition on the observed winners and reuse selection devices. They cannot account for selection optimism. Three generation batches give little information about between-batch uncertainty.

| Pool | Rule | Reward difference [95% CI] | Error difference [95% CI] |
| --- | --- | --- | --- |
| old | B | -0.01465 [-0.03442, +0.00733] | -0.02189 [-0.04343, -0.00097] |
| old | C | -0.00739 [-0.02671, +0.00903] | -0.01541 [-0.03708, +0.00000] |
| old | F | -0.01150 [-0.03021, +0.00215] | -0.01216 [-0.03333, +0.00172] |
| fresh | B | -0.00752 [-0.01193, -0.00459] | -0.01554 [-0.02070, -0.01090] |
| fresh | C | -0.00353 [-0.00510, -0.00184] | -0.01288 [-0.01850, -0.00803] |
| fresh | F | -0.00267 [-0.00460, -0.00056] | -0.00965 [-0.01689, -0.00272] |

## Compute and API costs

The incremental source study recorded 34.62 CPU seconds across instrumented events and 864,000 new control steps, equivalent to 17,280 seconds of simulated time. Scheduler accounting across the three jobs measured 57.11 CPU seconds including orchestration, with 164 allocated core seconds. Timing hardware was Intel Xeon Gold 6242 at 2.80 GHz, one thread per worker. This excludes previously collected logs, archived training and archived validation rollouts. The experiment used no GPU or paid model calls and incurred $0 additional API charges. Model usage for coding assistance is unavailable. There were 0 failed events among the source experiment records and 90 candidates were scored. Coarse CPU timer resolution produced zero medians in an initial timing diagnostic. We retained those records privately and repeated timing with a high-resolution monotonic wall clock in a common job after freezing.

## Interpretation, limitations and negative findings

Every fidelity-only winner differed from its reward-only counterpart. The more faithful winners also had higher between-device variance and lower observed source reward. A stronger representation reduced discrepancy even with reward-only selection. The explicit complexity penalty changed no winner relative to C. The fixed error bound selected B in every primary archived batch and A in every fresh batch. All 18 fresh candidates met the bound. These coincidences limit the evidence for a specific scalarization. More variance alone could also reflect noise.

## Next experiment and review questions

Evaluate the already frozen choices on new independent devices, pairing correct memory with swapped memory, reset and a tuned global state. Report true physical error only in the evaluator, then test whether preserving information changes the paired transfer contrast without a material loss in source utility. What source noninferiority margin would be scientifically defensible? Should future constraints account for teacher uncertainty or use an absolute physical tolerance? Which cost should constrain deployment when program size and runtime rank policies differently?
