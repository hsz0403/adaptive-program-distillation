# When the timing signal is noisy

Heuristic Learning · RQ2 · Two prospective engineering comparisons · January 2, 2027 UTC

With a biased tablet pose, 0.25 mrad of finger measurement noise reduced strict passes from 49 to 7 on 64 paired layouts. The fixed schedule retained 13 in each condition. On 50 further layouts a three-reading average recovered 32 strict passes versus 8 with raw timing and 15 with a fixed schedule. It lost two clean-signal grips. The joint requirement failed.

![Strict tablet passes by noise and timing method in two separate cohorts](../figures/dex11_signal.png)

## Does a timing change affect completion?

An [earlier replay](dex11_joint.md) found that even slight finger noise could move a coding agent’s key-press decision. The robot might still press the right keys. We therefore ran closed-loop simulations with the same frozen motor, a detector that reads the current right index angle and a development-selected fixed timing control. Both retain motion feedback. Independent Gaussian errors with a standard deviation of 0.25 milliradians entered the measured angle at every step for the whole program. Within a layout we matched starts and noise streams. There was no direct change to the hand or key contact physics.

A strict pass requires official completion, clean digit entry, continuous left support and sampled hand overlap of at most 5 mm. The stricter tests are separate from the benchmark definition. Input reconstruction, command checks and event audits included every trial. Only the supervisor saw contact information.

| Layouts and tablet condition | Timing | Official, exact finger | Official, noisy | Strict, exact finger | Strict, noisy |
| --- | --- | ---: | ---: | ---: | ---: |
| 64 exact | Live | 64 | 4 | 64 | 4 |
| 64 exact | Calendar | 64 | 64 | 64 | 64 |
| Same 64 with persistent pose error | Live | 64 | 8 | 49 | 7 |
| Same 64 with persistent pose error | Calendar | 39 | 39 | 13 | 13 |
| 50 new with persistent pose error | Live | 50 | 10 | 35 | 8 |
| 50 new with persistent pose error | Calendar | 31 | 31 | 15 | 15 |
| 50 new with persistent pose error | Filtered | 50 | 48 | 33 | 32 |

Under persistent tablet bias the strict advantage of live over calendar timing fell from 36/64 to −6/64. The registered reduction was **65.6 percentage points** with a paired 95% interval of 53.1 to 76.6. This exceeded the 15-point requirement with a positive lower bound. The advantage fell on 42 layouts, increased on none and was unchanged on 22. The exact-tablet rows are descriptive. The detector completed its three decisions on fewer paths with noise, so looking only at recorded decision delays would undercount failures.

## Can short histories protect the controller?

The [development comparison](dex11_smooth.md) chose a causal three-reading average applied to the detector alone. We froze the choice before opening the first prospective scores. In the new 50-layout cohort it gained 26 strict passes and lost two against noisy live timing, a net **48 points** with a paired 95% interval of 32 to 64. Against noisy calendar timing it gained 18 and lost one, a net **34 points** with an interval of 20 to 48. Both exceed the required ten points with positive lower bounds. Intervals in both studies use 20,000 paired layout resamples. The observations within each layout belong together. The two cohorts test one engineered controller family.

With exact finger readings the filter retained all 50 official completions but lost two previously strict passes and gained none. Both lost left-hand support. The one-sided exact 95% upper limit on the probability of losing a pass over all 50 starts was 12.06%, above the required 10%. The joint criterion required all three comparisons to pass. This result leaves clean-signal preservation uncertain. It does not show that the true loss rate exceeds 10%.

## Interpretation and next test

A fast feedback signal can compensate for poor object measurements only if the signal itself is sufficiently accurate. This controller illustrates a trade-off between the two sensors. Hardware tolerance and transfer to other policies remain open. The filter represents an engineering change made offline. At runtime it uses recent measurements within the current episode. No weights, code or persistent state change between episodes. The simulated uncertainty is a sensitivity test without a measured sensor specification. Would the improvement survive temporally correlated noise, where adjacent readings carry less independent information? A fresh comparison should include a matched delay control to separate noise reduction from later decisions.

The two prospective tablet comparisons used 812 episodes and 336,822 commands. Simulation and verification took 4,773.85 CPU seconds and 4,968 allocated core seconds. Development and inherited motor costs are separate. No GPU or additional paid API use. Inference costs are unknown.

[Counts and event checks](../tables/dex11_signal_counts.csv) · [Paired contrasts](../tables/dex11_signal_pairs.csv) · [Losses and gains](../tables/dex11_signal_losses.csv) · [Resources](../tables/dex11_signal_fees.csv)

TT7 and TT8 denote the 64 and 50 layout studies. G0 denotes exact tablet pose and G2 bias a persistent pose error. Zero and n25 describe the finger channel. Fixed denotes calendar timing and mean3 the selected filter. In the first study a positive paired estimate is a **reduction** of the live advantage. In the second it is a **gain** over the named comparator. Delays count observed contacts with a timing decision, in control steps. Missing event fields are unavailable.

## Timing control and correlation

At the same finger noise level, averaging three readings beat a one-step delay by 58 percentage points with independent errors and 12 points with persistent errors. The paired difference between these advantages was 46 points, with a 97.5% interval of 30 to 62. [Matched lag comparison](dex11_lag.md)
