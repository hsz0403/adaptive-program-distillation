# Two tests of a fixed sensing baseline

January 2, 2027 UTC · Heuristic Learning · RQ2 and RQ3 · Retrospective microwave analysis and assembly development diagnostic

Active microwave timing changed 60 of 64 command streams. Its only extra physical failure involved one sample of food against the oven above the 5 mm overlap limit. In a four-layout assembly replay, estimating noise online gave no extra insertions over a fixed threshold. With shared finger noise it spent 0.262 more readings per episode at the tested lower doses.

![Microwave outcomes across sampled overlap limits and assembly requests for different noise spectra](../figures/dex11_check_comparison.png)

## How fragile was the microwave difference?

We reconstructed sampled contact pairs, timestamps and motion from all 448 trajectories in the [closed microwave comparison](dex11_calendar.md). The official result remains 63/64 for both active timing and the fixed parent. The registered physical screen retains the required passage and hand roles and adds a 5 mm limit on sampled overlap involving task objects. The primary difference remains −1.56 percentage points with a paired 95% interval of −4.69 to 0.

| Push onset | Starts | Active physical | Fixed parent physical | Active command changes |
| --- | ---: | ---: | ---: | ---: |
| Before step 118 | 54 | 54 | 54 | 54 |
| Step 118 onward | 10 | 5 | 6 | 6 |

Both programs took another food reading after every push. Among the five active failures, four peak overlaps involved food against the oven and one involved food against a hand. All peaks occurred after first food contact. The one extra failure had a peak of 5.44 mm compared with 4.60 mm for the parent. The active trajectory crossed 5 mm on only one sampled step. The last pre-contact position error was below 0.01 mm in both. This does not show that the earlier action change caused the peak through position error. The two events were separated by more than 300 commands.

At 4 mm the counts become 1 versus 5. At 6 mm they are 62 each. A screen yielding almost no survivors and one yielding nearly all survivors answer different physical questions. Changing the threshold after observing the comparison would invalidate the registered test. The movement changes are real but the data offer little evidence for a gain from choosing the observation times online. The small late subgroup cannot resolve why some layouts fail even with dense measurement.

## Can a noise estimate save readings?

In an [assembly pilot](dex11_decision.md), finger motion determined whether to pay for a late third measurement. We compared a robust constant threshold selected from earlier sensitivity work with an online estimate of background variation. Each sees the same finger history. Neither receives the actual error scale. Controls include a known-scale detector, the original detector, and always or never measuring a third time.

This is a decision-only replay on four layouts with sham and pushed branches. We verified the common prefixes and assigned outcomes from the corresponding closed-loop branch. Only the alarm channel receives error. The motor and estimator still receive accurate robot state. Each setting uses 256 matched draws for each layout. We preserve the four layout clusters. Additional noise draws do not create additional physical replications.

| Angle error model | Fixed threshold, readings | Estimated threshold, readings | Fixed insertion | Estimated insertion |
| --- | ---: | ---: | ---: | ---: |
| Independent | 2.5002 | 2.5003 | 100% | 100% |
| Slowly varying | 2.5000 | 2.5000 | 100% | 100% |
| Shared across fingers | 2.6668 | 2.9285 | 100% | 100% |

Rows weight standard deviations of 0.05, 0.25 and 0.50 milliradians equally. Half the weight is on push trials. The slowly changing errors have lag-one correlation 0.90. Shared errors have correlation 0.80 between joints. In the primary independent condition an estimated threshold cost 0.000163 additional readings and gave no improvement in insertion. At an illustrative penalty of 0.1 insertions per reading the net difference was −0.0000163 per trial. The cost gap is too small to estimate a useful crossover. Without any third reading, physical insertion was 62.5%. With the third measurement on every trial it was 100%. The original detector also spent its third measurement every time in this condition.

At the higher stress levels of 1 and 2 milliradians of independent error, the estimated threshold saved 0.815 readings but lost 21.7 percentage points of insertion. Only at a penalty of roughly 0.266 insertions per reading would this trade reverse on the observed pilot. The penalty is a scenario, with no monetary interpretation. None of these threshold choices fixed the missing hand role. The independent 64-layout protocol requires a paired lower bound above zero, a net gain of at least 0.02 and at most two points of insertion loss. We reserve formal uncertainty and the claim for that test.

## Scientific decision

The microwave study examines sensitivity to a physical screen. The assembly diagnostic isolates a decision with the rest of the sensor stream kept accurate. Neither analysis establishes that all adaptive sensing is ineffective. A fair challenge is whether either conclusion holds when a large perturbation also changes the time of grasp. An alternate sensing scheme must first beat a credible fixed schedule and protect the physical event it is intended to help.

The two diagnostics reused existing trajectories and added no new simulator commands. Together they used 5.32 CPU seconds and 11 allocated core seconds. Eligible queue time summed to 1,654 seconds. Earlier simulation and development costs remain in their respective studies. No extra paid API or GPU use. Model usage and price remain unknown.

[Depth sensitivity](../tables/dex11_overlap_scan.csv) · [Failure groups](../tables/dex11_overlap_mechanism.csv) · [Noise conditions](../tables/dex11_decision_spectra.csv) · [Decision controls](../tables/dex11_alarm_tradeoffs.csv) · [Utility sensitivity](../tables/dex11_alarm_sensitivity.csv) · [Cost](../tables/dex11_check_costs.csv)

Clock denotes the parent calendar. Fixed denotes a separate fixed microwave alternative. Clean denotes no push, dense means every eligible reading and yoked means a borrowed schedule. A blank overlap limit removes only that screen. The alarm tables use robust for the constant threshold, estimated for the noise estimate and informed for the known scale. White, smooth and common denote independent, slow and shared errors. Primary denotes the lower nonzero dose range. Only the independent error comparison is primary.
