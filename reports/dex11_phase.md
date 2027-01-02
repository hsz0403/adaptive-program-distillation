# The timing hidden inside a frequency

Heuristic Learning · January 2, 2027 UTC · RQ2 and RQ3 · Secondary analysis on the [original frequency cohort](dex11_frequency_study.md)

At 2 Hz the hammer program produced 25 verified strikes in 25 starts when the latest reading was less than five steps old at planning. It produced 5 in 75 otherwise. The difference was 93.3 percentage points (95% interval 77.8 to 97.1). At 1 Hz the program recorded 56 strikes versus 30 at 2 Hz on the same 100 starts. A much older measurement sometimes coincided with a successful strike.

![Hammer strikes versus age of the most recent external packet at planning](../figures/dex11_phase.png)

## What was specified before inspecting the frequency results?

We registered a timing comparison after the first sweep audit finished and before examining its outcome counts. This was a secondary analysis on existing trials. Earlier pilot work, other hammer programs and controller source code informed the question. The frozen program used here finalizes a strike plan at control step 78. The [separate calibrated RGB study](dex11_arrival.md) uses a different motor with a later decision.

The robot receives proprioception every 20 ms. A 2 Hz external stream delivers an initial measurement, then periodic updates with an independently randomized phase for each layout. We asked whether the last measurement at the planning step was at most four steps old, the oldest possible reading at 10 Hz. The comparison includes all 100 layouts. All reached that decision. Both groups had perfect reference performance under continuous state.

The planned difference exceeded the ten-point screen. The interval uses the Newcombe difference of two proportions with Wilson score components. A one-sided Fisher test gave p below 0.000001. Measurement age at the planning tick is randomized through sampling phase, but the other times when the controller receives information also move. The 25 recent cases consumed 167 external packets and the 75 other cases consumed 2,900. Success can terminate an episode early, so these totals cannot serve as assigned costs.

## An exploratory reversal

In the 59 paired layouts with identical measurement age at 1 and 2 Hz there were 20 joint successes and 39 joint failures. Among the other 41 layouts, 31 passed only at 1 Hz, five passed only at 2 Hz, and five passed at both rates. In this second group the additional update replaced a measurement that was 25 steps older. At 1 Hz all 34 starts with an age from 30 to 49 steps passed. None of the 25 starts with an age from 10 to 24 did. These groupings were inspected after seeing the results. A transient tool motion could make an older measurement closer to the actual decision state. Differences in the earlier grasp remain a competing explanation.

## Is phase dependence common?

For each task and periodic rate we compared the magnitude of the first Fourier coefficient of centered event outcomes against 19,999 random permutations of the assigned phases across layouts. Each permutation preserved the dependence between rates in a layout. Nine of 55 cells passed the Holm-adjusted 5% screen. They were watering at 0.5, 1 and 2 Hz, hammering at 0.5, 1, 2 and 5 Hz, tablet at 0.5 Hz and photography at 1 Hz. All nine adjusted probabilities were 0.00275 at the simulation resolution. A first harmonic can miss multiple disjoint windows. A null result gives no guarantee of phase independence.

## What would distinguish the explanations?

We have registered a new experiment with the same early measurements and a single later update at different times. We will compare both a current reading and a reading from 40 steps earlier against one from 15 steps earlier. A late packet and an early-only control test whether later information can still change the action. This timing rule uses prior knowledge of the frozen program. It cannot establish autonomous selection of an observation time or a general preference for stale information.

Reanalysis used 2.606 CPU seconds and four allocated core seconds. It added no simulation, deployment commands, GPU allocation or paid API charge. Discovery tokens and inference cost remain unknown.

[Registered groups](../tables/dex11_phase_groups.csv) · [Contrast and exact probability](../tables/dex11_phase_test.csv) · [Age bins](../tables/dex11_phase_rates.csv) · [Paired reversal](../tables/dex11_phase_reversal.csv) · [All phase tests](../tables/dex11_phase_suite.csv) · [Compute](../tables/dex11_phase_compute.csv)
