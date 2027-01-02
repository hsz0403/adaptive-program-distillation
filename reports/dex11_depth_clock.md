# When the score hides the cost of sparse feedback

Heuristic Learning · RQ2 and RQ3 · January 2, 2027 UTC · Secondary physical audit of the [frequency study](dex11_frequency_study.md)

One frozen mouse program completed all 100 paired trials at both 50 Hz and 10 Hz. Checking every physics step, 52 full-rate trajectories and zero sparse trajectories stayed within 5 mm of simulated hand contact penetration.

![Contact depth limits and time above the five millimetre threshold](../figures/dex11_depth_clock.png)

## Did the control clock miss the same problem at both rates?

The original 50 Hz inspection sampled the last of ten physics steps per action. It identified 53 losses under a 5 mm screen. We asked whether finer inspection would remove the apparent advantage of full-rate observations. We froze an audit of every original command, replayed all 200 paths in native physics and verified the observations, terminal states and scores. We retained the first independent motor, E11, the original 100 native starts and original phases. External object and fixture measurements were held between packets. Robot measurements and commands stayed at 50 Hz.

| Quantity | 50 Hz external | 10 Hz external | Paired change with 95% interval |
|---|---:|---:|---:|
| Official completion and witnessed move plus click | 100/100 | 100/100 | 0 observed |
| Pass at the last physics step per command | 53/100 | 0/100 | −53 points (−63 to −43) |
| Pass at every physics step | 52/100 | 0/100 | −52 points (−62 to −42) |
| Mean peak overlap at 500 Hz | 4.96 mm | 10.17 mm | +5.21 mm (4.60 to 5.83) |
| Mean time over 5 mm | 81.6 ms | 817.3 ms | +735.7 ms (625.7 to 848.0) |
| Mean longest excursion | 52.8 ms | 252.4 ms | +199.6 ms (170.6 to 228.6) |
| Mean largest finger command change while sliding | 0.068 rad | 0.294 rad | +0.226 rad (0.220 to 0.232) |

Of the 53 original lost passes, 52 remained losses at 500 Hz. The 95% intervals use 20,000 paired resamples of complete layouts. They are descriptive, with no adjustment across diagnostics. The figure gives observed cumulative counts at specified thresholds. It cannot establish a physical tolerance.

## Where did contact change?

All 100 sparse trajectories reached their maximum during sliding. At full rate 83 peaked while sliding and 17 during the press. For 97 layouts the sparse peak was larger. The mean absolute maximum across finger command components on steps receiving a 10 Hz packet was 0.074 radians, compared with 0.018 radians on intervening steps. This association could arise from contact already in progress. A random phase changes the preceding trajectory as well.

**Label correction.** The first diagnostic called the non-hand partner “other” because its body name lacked the word mouse. The frozen task mapping and body tree identify all 200 peak pairs as hand against mouse or its articulated parts. We retained the original count and added the resolved count. Neither the hand mask nor the depth calculation used that object label.

## Interpretation and next test

A contact-depth diagnostic does not determine real forces, safety or hardware damage. The high-rate audit reuses the original starts. Reducing sensor traffic preserved completion and changed physical interaction. Replaying familiar contacts at higher resolution rules out a pure sampling artifact in this controller. It does not identify how much of the effect came from delay, abrupt updates, or their interaction. The next comparison separates a fixed pose delay from reconstruction between observed endpoints, including separate position and orientation controls. An open review question is which physical tolerances deserve primary status alongside completion.

Replaying 125,189 archived commands under both conditions used 880.272 CPU seconds and 908 allocated core seconds. The sensor stream fell from 62,597 to 12,596 packets. No GPU allocation, additional paid API call or new model search. Historical inference usage is unknown. Saving 79.9% of the external readings does not establish equal-quality economic savings when contact changes this much.

[Endpoints and corrected partner labels](../tables/dex11_depth_clock_groups.csv) · [Threshold counts](../tables/dex11_depth_clock_binned.csv) · [Paired intervals](../tables/dex11_depth_clock_pairs.csv) · [Replay costs](../tables/dex11_depth_clock_compute.csv)
