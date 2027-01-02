# How precisely must the robot measure its finger?

## Closed-loop tablet comparison

With a biased tablet pose, 0.25 mrad of finger measurement noise reduced strict passes from 49 to 7 on 64 paired layouts. The fixed schedule retained 13 in each condition. On 50 further layouts a three-reading average recovered 32 strict passes versus 8 with raw timing and 15 with a fixed schedule. It lost two clean-signal grips. The joint requirement failed. [Results](dex11_signal.md)

January 2, 2027 · RQ2 · Post hoc measurement diagnostic for Heuristic Learning

On 240 archived tablet paths, all 720 finger responses followed sampled contact with the intended key. The median delay was 40 ms. Adding 0.25 milliradians of Gaussian noise to the decision signal changed at least one event time on 236/240 paths. The effect reached all 80 layouts in at least one condition.

![Delay after key contact and the first changed decision on each path](../figures/dex11_joint_signal.png)

## Why examine the contact signal?

An earlier [paired intervention](dex11_tapping.md) showed a benefit from retaining the current keypress schedule under tablet pose error. A precise simulator channel may make this possible. The signal could track finger loading, or it could reflect repeatable motion in a narrow posture. Test how well the original events line up with physical contact, then ask which decision times survive a small perturbation without changing other measurements.

This is one engineered extension of one HL controller. The 80 layouts each have a clean, a persistent-bias and a frame-noise version of the tablet pose stream. Each path has three key decisions. The 720 events belong to the same 80 layout clusters. Each program received only permitted state at runtime. Evaluator contact traces were used offline.

## Timing

Using the first sampled fingertip contact with the intended key, 79 of 720 responses occurred one step later, 446 two steps later and 122 three steps later. All 720 had preceding contact. Median delay was two commands in each condition. The longest delay was two steps with clean poses, five with bias and eleven with framewise noise. Contacts sampled at 50 Hz can miss shorter substep events.

The median absolute angle at response was 0.714 milliradians. The median of the largest previous eligible reading was 0.328 milliradians. Some values fell within 0.001 milliradian of the effective 0.5 milliradian boundary. Conditioning on a threshold crossing creates this separation by design. Only the alignment with independently measured contact is evidence about physical timing.

## Where the decisions changed

We reconstructed the clean decisions on every recorded path. We then altered only the scalar input to the threshold. Position calculations and timing constraints were fixed. A positive or negative offset remained constant during a path. Gaussian noise had the listed standard deviation. The analysis reused a matched sequence across amplitudes and pose conditions within each layout. The simulated error levels are diagnostics, without a hardware calibration claim.

| Signal change at 0.25 milliradians | Earlier crossing | No crossing at original step | All three unchanged |
| --- | ---: | ---: | ---: |
| Positive bias | 10 | 213 | 17 |
| Negative bias | 230 | 4 | 6 |
| Frame noise | 221 | 15 | 4 |

Every row includes the same 240 paths. The categories describe the first deviation. Under frame noise 193 paths had a difference at the first key. No path kept all three decision times under any of the three error models at 0.50, 0.75 or 1.00 milliradians. The dose series is descriptive. It is neither an independent replication nor a confidence interval for deployment failure.

## Limits and next decision

The actions in this analysis are fixed. A change in an event time alone cannot establish a loss of task success. A separate closed-loop pilot tests that possibility on new layouts. A harmless one-command change could be common. A much earlier crossing could prevent a press. The pilot intervenes on the measured joint across the entire policy, including any geometric consequences. It keeps the same fixed-time control and restores native closed-loop dynamics. We will report task success and role checks separately from changed event counts. A scientific question is whether a controller can keep the observed timing advantage without relying on such precise proprioception.

The tablet diagnostic used 5.78 CPU seconds and 9 allocated core seconds to examine existing records. No new actions, GPU allocation or paid model calls. The original trials are charged separately in the preceding timing study.

[Event measurements](../tables/dex11_joint_times.csv) · [Delay distribution](../tables/dex11_joint_counts.csv) · [All perturbations](../tables/dex11_joint_decisions.csv) · [Costs](../tables/dex11_joint_cost.csv)

Key number zero in the event table pools the three digits. Absolute angle summaries use milliradians. Delay uses commands. Condition labels refer to the original tablet measurements, independent of the added diagnostic angle error.
