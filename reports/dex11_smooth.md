# Does a short history make noisy contact timing usable?

## Closed-loop tablet comparison

With a biased tablet pose, 0.25 mrad of finger measurement noise reduced strict passes from 49 to 7 on 64 paired layouts. The fixed schedule retained 13 in each condition. On 50 further layouts a three-reading average recovered 32 strict passes versus 8 with raw timing and 15 with a fixed schedule. It lost two clean-signal grips. The joint requirement failed. [Results](dex11_signal.md)

January 2, 2027 · Heuristic Learning · RQ2 · Engineering and development selection

In four new tablet layouts, averaging three finger readings yielded 7/8 strict passes under 0.25 milliradian noise. The original controller passed 2/8 and a fixed schedule passed 5/8. Doubling the simulated noise left only 1/8 passes with averaging. At this level the fixed schedule still passed 5/8.

![Comparison of the control schedules and the candidate filters](../figures/dex11_smoothing.png)

## Hypothesis and controls

In the earlier [measurement pilot](dex11_precision.md) small constant offsets changed when the robot pressed keys but kept every pass. Comparable independent frame noise eliminated every pass in the live arm. Is the error coming from the decision to move on, or is the measurement also damaging the trajectory through other feedback?

The only change to each candidate was how past and current finger angles inform the timing decision. All versions received the same measured inputs on the same physical state. Any subsequent change in action altered the trajectory normally. The original feedback, a fixed calendar and three engineered timing rules all retained motion control. The filters used two successive confirmations or an average over three or four readings. The simulator ran at 50 Hz. No extra contact channel or runtime model was provided. The fixed schedule also received the noisy joint measurements.

## What changed

We paired four fresh starts across exact and biased tablet measurements, then crossed five variants with three levels of finger uncertainty. The nonzero levels are standard deviations of independent Gaussian errors. The same standardized sequence was used across levels, controllers and tablet conditions within a layout. All 120 trajectories passed input reconstruction, decision and action checks. No policy failures were excluded.

| Decision rule | Exact | 0.25 mrad | 0.50 mrad | Unconfirmed at 0.25 mrad |
| --- | ---: | ---: | ---: | ---: |
| Current signal | 7 | 2 | 0 | 6 |
| Fixed schedule | 5 | 5 | 5 | 2 |
| Two confirmations | 7 | 7 | 0 | 0 |
| Three-reading mean | 7 | 7 | 1 | 0 |
| Four-reading mean | 7 | 7 | 1 | 0 |

Each denominator is eight. The first three columns require native success, clean key entry, continuous left support and sampled hand overlap at most 5 mm. The last counts trials with at least one decision without sampled contact with the intended key since the preceding decision. The first decision starts at reset. Contacts between measurement ticks may be missed. An omitted decision cannot enter this count. The tables also give the number of events and completed sequences.

With the smaller noise dose all three filters achieved 8/8 official completions and 7/8 strict passes. The first decision lacked prior sampled contact on five of eight original paths and none under filtering. This supports the timing explanation. It does not prove that filtering fixed every other use of the sensor. At the larger dose, six of eight trials using the three-reading average still had an unconfirmed transition. The failure could reflect residual excursions or a change in trajectory before a press.

## Selection and uncertainty

The prespecified ranking first considered strict and official success at 0.25 mrad, then clean strict and higher-noise strict success. The two means tied. The shorter history won the final tie. The three-reading mean cleared the development gate. The small pilot has only four independent layout clusters and used outcomes for selection. Within one tablet condition even 4/4 has a pointwise 95% Wilson lower bound of 51%. We reserve the paired efficacy test for the independent layouts.

These 120 development trials selected the filter. A separate 50-layout test is locked. Changing the controller during engineering and using a fixed history at deployment are distinct from persistent learning. The new test requires at least a ten-point strict advantage over each of the original and fixed variants with positive paired lower limits under bias and 0.25 mrad finger noise. A separate one-sided 95% upper bound on losses with clean fingers must stay below ten points. These conditions must hold together. The open question for review is whether robustness at this dose warrants the delay of waiting for more evidence in other contact phases. The noise model is a diagnostic without measured hardware calibration.

The filter pilot and its verification used 56,471 commands, 860.87 CPU seconds and 880 allocated core seconds. Existing controllers are inherited. No new paid API or GPU use. Agent inference usage and economic cost are unknown.

[All cells](../tables/dex11_smooth_cells.csv) · [Pooled counts](../tables/dex11_smooth_summary.csv) · [Costs](../tables/dex11_smooth_costs.csv)

In the tables, anticipated refers to a first unconfirmed decision. Wrong counts trajectories with any unconfirmed decision. Delays are in commands and use the first sampled contact for the corresponding digit when it exists. The two counts use different risk sets.

## Timing control and correlation

At the same finger noise level, averaging three readings beat a one-step delay by 58 percentage points with independent errors and 12 points with persistent errors. The paired difference between these advantages was 46 points, with a 97.5% interval of 30 to 62. [Matched lag comparison](dex11_lag.md)
