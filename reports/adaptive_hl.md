# Adaptive heuristic learning

[Advisor briefing](../STATUS.md) · [All screened shifts](../tables/ahl_shifts.csv) · 30 December 2026

## Current evidence

**Spin shows a small one-time benefit.** Relative to reset, reward rose by 0.019 after one episode and stayed there. The robust fixed comparison is inconclusive. Swapping states is highly damaging, which explains most of the much larger matched-versus-swapped difference. The effect-size gate for Turn was missed. An exploratory [timing analysis](../figures/ahl_timing.png) locates most of the benefit in the first 100 actions.

**Tongs remains unresolved.** Success rose from 15.9% with reset to 19.4% with correct memory. The paired interval includes no benefit. Classical calibration with a stronger historical controller achieved 75.0%. The newly generated controllers also struggled without offsets. Neither task qualified for a transfer test. [Main adaptation curves](../figures/ahl_full.png).

![Mean curves and paired contrasts on 64 devices per task](../figures/ahl_full.png)

[Paired estimates](../tables/ahl_contrasts.csv) · [Curves](../tables/ahl_curves.csv) · [Program comparisons](../tables/ahl_sessions.csv) · [Compute](../tables/ahl_costs.csv)

## Question and hypothesis

Can an independent coding agent discover both a controller and a persistent update rule through its own simulator interaction? A useful memory should outperform the same code with reset memory, state from another device and a robust fixed program on new starts. Previous evidence of within-episode feedback does not establish this. The 17 earlier programs and the preceding calibration studies remain frozen.

## Recoverable shifts on development data

A4 and D4 are the nominated frozen Spin and tongs policies. Nominal scores were 0.934 and 0.875. Spin reports mean native reward over 1,000 steps. Tongs uses native three-cycle and 30-step lift success. Each row varies one factor on the same 32 Spin or eight tongs starts. Intervals resample paired starts 5,000 times. They quantify start variation at a fixed setting. No held-out device was used. The exploratory gate requires average loss of at least 0.10 and recovery of at least 0.05 across the two settings.

| Task | Shift | Level | Uncorrected | Informed | Informed minus shifted [95%] |
|---|---|---:|---:|---:|---:|
| Spin | Object mass and inertia | 0.5 | 0.509 | 0.797 | 0.288 [0.268, 0.308] |
| Spin | Object mass and inertia | 2 | 0.792 | 0.951 | 0.159 [0.081, 0.263] |
| Spin | Contact friction | 0.4 | 0.495 | 0.942 | 0.447 [0.294, 0.597] |
| Spin | Contact friction | 1.8 | 0.909 | 0.909 | 0.000 [0.000, 0.000] |
| Spin | Joint spring | 6 | 0.210 | 0.789 | 0.579 [0.565, 0.592] |
| Spin | Joint spring | 16 | 0.211 | 0.871 | 0.660 [0.651, 0.669] |
| Spin | Motor gain | 0.6 | 0.000 | 0.000 | 0.000 [0.000, 0.000] |
| Spin | Motor gain | 1.6 | 0.622 | 0.934 | 0.312 [0.290, 0.332] |
| Spin | Delay in steps | 1 | 0.006 | 0.868 | 0.861 [0.794, 0.914] |
| Spin | Delay in steps | 4 | 0.079 | 0.108 | 0.029 [0.015, 0.044] |
| Spin | Encoder offset | -0.35 | 0.098 | 0.934 | 0.836 [0.790, 0.877] |
| Spin | Encoder offset | 0.35 | 0.000 | 0.934 | 0.933 [0.918, 0.947] |
| Spin | Command offset | -0.3 | 0.000 | 0.001 | 0.001 [0.000, 0.002] |
| Spin | Command offset | 0.3 | 0.004 | 0.011 | 0.007 [0.004, 0.011] |
| Tongs | Object mass and inertia | 0.5 | 0.625 | 0.750 | 0.125 [-0.250, 0.500] |
| Tongs | Object mass and inertia | 2 | 0.875 | 0.875 | 0.000 [0.000, 0.000] |
| Tongs | Contact friction | 0.4 | 0.000 | 0.625 | 0.625 [0.250, 1.000] |
| Tongs | Contact friction | 1.8 | 0.875 | 0.875 | 0.000 [0.000, 0.000] |
| Tongs | Joint spring | 0.45 | 0.250 | 0.500 | 0.250 [-0.250, 0.625] |
| Tongs | Joint spring | 2 | 0.750 | 0.750 | 0.000 [0.000, 0.000] |
| Tongs | Motor gain | 0.6 | 0.125 | 0.875 | 0.750 [0.375, 1.000] |
| Tongs | Motor gain | 1.6 | 0.875 | 0.875 | 0.000 [0.000, 0.000] |
| Tongs | Delay in steps | 1 | 0.875 | 0.875 | 0.000 [0.000, 0.000] |
| Tongs | Delay in steps | 4 | 0.875 | 0.875 | 0.000 [0.000, 0.000] |
| Tongs | Encoder offset | -0.05 | 0.375 | 0.875 | 0.500 [0.125, 0.875] |
| Tongs | Encoder offset | 0.05 | 0.875 | 0.875 | 0.000 [-0.375, 0.375] |
| Tongs | Command offset | -0.15 | 0.000 | 0.875 | 0.875 [0.625, 1.000] |
| Tongs | Command offset | 0.15 | 0.000 | 0.375 | 0.375 [0.125, 0.750] |

Mass and inertia scale together. Friction scales sliding coefficients on the interacting object and hand surfaces. Spin adds a proximal torsion spring in Nm/rad to a zero baseline. Tongs scales the existing hinge spring. Gain scales torque or finger servo stiffness. Delay is in 20 ms commands, affecting the two Spin motors or the hand joints. Encoder shifts are in radians, opposite on Spin’s two joints and common across the hand. Command offsets are normalized for Spin and radians for tongs.

For mass, friction and spring changes, the informed reference selects among four frozen policies on disjoint tuning starts per level, ten for Spin or four for tongs. It can fail even where a better controller exists. Other informed references use the known parameter to undo the measurement or command distortion, compensate gain under action limits, or align timing approximately. They are feasible comparison points, not optimality bounds.

## Confirmation and target sensitivity

On new development devices, each Spin encoder has an independent offset uniform over ±0.35 rad. This broad stress distribution replaces the two opposing endpoint settings. Tongs has a common additive error in all 16 position targets uniform over ±0.15 rad, with joint limits. Target tasks use the same hidden device, frozen Turn Easy B2 and mouse E1. Intervals below resample 16 devices, keeping each device’s starts together. The target screen is a prerequisite for transfer, not a transfer measurement.

| Task | Devices | Starts each | Nominal | Shifted | Informed | Paired recovery [95%] |
|---|---:|---:|---:|---:|---:|---:|
| Spin | 16 | 6 | 0.937 | 0.132 | 0.937 | 0.804 [0.676, 0.909] |
| Turn Easy | 16 | 6 | 0.950 | 0.754 | 0.950 | 0.197 [0.112, 0.287] |
| Tongs | 16 | 2 | 0.875 | 0.156 | 0.844 | 0.688 [0.500, 0.875] |
| Mouse | 16 | 2 | 1.000 | 0.719 | 1.000 | 0.281 [0.094, 0.469] |

Both candidate distributions show loss and recovery on their source tasks. At the weaker Spin gain, inverse compensation recovers nothing. The four-step lag heuristic recovers little. Hand delay caused no loss on this small tongs screen. These findings motivate prioritizing calibration offsets. The large offsets are stress tests and have no measured prevalence in hardware. Some fixed perturbations respond to a policy change alone. A sizable gap to an informed controller does not imply the student can identify the cause.

## Cost, limitations and next tests

Four CPU jobs used 833.5 CPU seconds and 1,112 allocated core seconds. No GPU, additional paid API or cloud use. The value of the coding sessions and exact model token counts are unknown. The cost ledger separates discovery and evaluation. The runtime table separates support and readout. Break-even analysis requires comparable task performance.

Fresh solvers receive only one task and development simulator. The first setting permits observations and commands only. No binary success feedback is delivered during adaptation. Freeze source and evaluation choices before unseen devices. Compare 0, 1, 2, 5 and 10 support episodes with cloned, non-updating test episodes. Investigate transfer only after testing within-task memory. The secondary pen study retains the original score and the acknowledged oscillation caveat. No novelty is claimed for that caveat.

**Questions for review.** Which shifts remain practically significant after tuning a single fixed program? Does any memory advantage survive a device swap and exceed the fixed control? Should scores be discounted for support failures before looking for transfer?

## Locked evaluation design

Each new session discovers two programs from the same 300 second allowance and development distribution, with four CPU cores and at most 2 million Spin commands or 100,000 tongs commands. One program has an explicit persistent update. The robust competitor receives no saved state. Their design resources are shared within a session. Allocation of effort to each entry is uncontrolled. A4 and D4 have a different historical development budget. The robust control may share strategies with the adaptive entry.

The two primary distributions are the independent encoder offsets and common target shift described above. The first session per task has four previously unseen pilot devices to test feasibility. If practical, retain that session unchanged and add four new independent sessions with identical inputs. Draw 64 other devices after all five submissions for each task have been locked. Pair consecutive random draws before observing scores. Use two fresh Spin starts per device or one for the slower tongs task. Readout starts repeat across conditions and budgets for pairing but are disjoint from support. The agent cannot see scores, test seeds or hidden physical parameters. Only a numerical list of up to 128 entries may persist between support episodes. Solver contexts and working directories are separate. Editor access still relies partly on instructions on a shared account. Simulation and policy subprocesses run in separate mount and network namespaces.

Support runs for exactly 500 Spin or 350 tongs commands, including after any success. Reset memory to its initial value or exchange the states within each pair. Run each test with a fresh state copy, without update access. Compare with frozen nominal programs, robust non-adaptive programs, observation-only classical calibration on an equal number of support windows and privileged correction. Duplicate deterministic evaluations can reuse an identical result. Spin failures on support use a 0.20 mean reward threshold. Tongs counts failure to complete the task within the support window.

Primary contrasts are the ten-episode score with correct memory minus reset, exchanged memory and robust fixed control. Compute area under the curve by trapezoidal integration divided by ten. Recovery divides improvement over reset by informed minus shifted performance of the historical controller when this gap exceeds 0.05. Different base programs make this a descriptive ratio. Bootstrap device pairs and independent sessions separately, preserving all repeated measures. Four-device pilot intervals condition on one program and only two pairs. Interpret them as diagnostics.

To advance to transfer, require both reset and exchange contrasts above 0.05 with 95% intervals above zero on the main sample. Report the robust comparison separately. Do not pool the pilot with later testing. No session selection by evaluation outcomes.

## Conditional transfer design

Before the main device draws, we specified the same transfer test for every qualifying source. Spin transfers to Turn Easy, tongs to mouse. A separate linear readout for each frozen program maps its numerical memory to the average of ten observation-only classical calibration probes on each of 32 source development devices. The readout uses standardized inputs, a fixed squared-slope penalty of 0.01 and no simulator labels or target data. All five source programs remain in the analysis.

Freeze the mapping before drawing another 64 devices with shared hidden offsets. After ten source episodes, pair target readouts across correct, swapped, uninitialized and development-average memory. Also measure no correction, a classical source probe, direct calibration on ten target episodes and privileged correction. Only the direct arm gets target adaptation. Use two new starts per Turn device or one per mouse device. This tests accessible information with an engineered interface and a previously frozen nominal target policy. It cannot establish autonomous discovery of that interface.

![Pilot adaptation curves and ten-episode contrasts](../figures/ahl_pilot.png)


## Pilot · Spin

1 synthesis session, 4 unseen devices. Brackets show paired 95% bootstrap intervals.

| Group | 0 | 1 | 2 | 5 | 10 [95%] | Normalized area [95%] |
|---|---:|---:|---:|---:|---:|---:|
| Correct | 0.688 | 0.742 | 0.742 | 0.742 | 0.742 [0.627, 0.857] | 0.740 [0.625, 0.854] |
| Reset | 0.688 | 0.688 | 0.688 | 0.688 | 0.688 [0.585, 0.790] | 0.688 [0.585, 0.790] |
| Swapped | 0.688 | 0.032 | 0.032 | 0.032 | 0.032 [0.024, 0.040] | 0.065 [0.052, 0.078] |
| Robust fixed | 0.688 | 0.688 | 0.688 | 0.688 | 0.688 [0.585, 0.790] | 0.688 [0.585, 0.790] |
| Frozen shifted | 0.613 | 0.613 | 0.613 | 0.613 | 0.613 [0.420, 0.807] | 0.614 [0.420, 0.807] |
| Frozen nominal | 0.940 | 0.940 | 0.940 | 0.940 | 0.940 [0.915, 0.964] | 0.940 [0.915, 0.964] |
| Classical | 0.613 | 0.940 | 0.937 | 0.931 | 0.811 [0.704, 0.918] | 0.887 [0.872, 0.903] |
| Privileged | 0.940 | 0.940 | 0.940 | 0.940 | 0.940 [0.915, 0.964] | 0.940 [0.915, 0.964] |

| Correct minus comparator | Final [95%] | Area difference [95%] | Worse session–devices |
|---|---:|---:|---:|
| Reset | 0.055 [0.043, 0.066] | 0.052 [0.041, 0.063] | 2/4 |
| Swapped | 0.710 [0.604, 0.817] | 0.675 [0.574, 0.776] | 0/4 |
| Robust fixed | 0.055 [0.043, 0.066] | 0.052 [0.041, 0.063] | 2/4 |
| Classical | -0.069 [-0.291, 0.153] | -0.148 [-0.277, -0.018] | 3/4 |
| Frozen shifted | 0.129 [-0.179, 0.437] | 0.126 [-0.182, 0.434] | 2/4 |

Reset minus swapped was 0.656 [0.561, 0.751]. Recovery fraction was 0.168 [0.122, 0.400]. Mean failures in ten support episodes were 1.250 [1.000, 1.500] for adaptive programs and 10.000 [10.000, 10.000] for active classical probes.

The first support changed reward by 0.055 [0.043, 0.066]. The next nine changed it by 0.000 [0.000, 0.000]. Of 4 session–device cases, stored values changed in 0, scores improved in 0 and scores declined in 0 between episodes 1 and 10. A counter can change without affecting actions. This descriptive split was motivated by the pilot.

This pilot has two independent swap pairs. A collapsed interval reflects no observed variability across those pairs. It does not establish equivalence.

## Pilot · Tongs

1 synthesis session, 4 unseen devices. Brackets show paired 95% bootstrap intervals.

| Group | 0 | 1 | 2 | 5 | 10 [95%] | Normalized area [95%] |
|---|---:|---:|---:|---:|---:|---:|
| Correct | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] |
| Reset | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] |
| Swapped | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] |
| Robust fixed | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] |
| Frozen shifted | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] |
| Frozen nominal | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 [1.000, 1.000] | 1.000 [1.000, 1.000] |
| Classical | 0.000 | 1.000 | 1.000 | 1.000 | 1.000 [1.000, 1.000] | 0.950 [0.950, 0.950] |
| Privileged | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 [1.000, 1.000] | 1.000 [1.000, 1.000] |

| Correct minus comparator | Final [95%] | Area difference [95%] | Worse session–devices |
|---|---:|---:|---:|
| Reset | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 0/4 |
| Swapped | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 0/4 |
| Robust fixed | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 0/4 |
| Classical | -1.000 [-1.000, -1.000] | -0.950 [-0.950, -0.950] | 4/4 |
| Frozen shifted | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 0/4 |

Reset minus swapped was 0.000 [0.000, 0.000]. Recovery fraction was 0.000 [0.000, 0.000]. Mean failures in ten support episodes were 9.250 [9.000, 9.500] for adaptive programs and 10.000 [10.000, 10.000] for active classical probes.

The first support changed reward by 0.000 [0.000, 0.000]. The next nine changed it by 0.000 [0.000, 0.000]. Of 4 session–device cases, stored values changed in 4, scores improved in 0 and scores declined in 0 between episodes 1 and 10. A counter can change without affecting actions. This descriptive split was motivated by the pilot.

This pilot has two independent swap pairs. A collapsed interval reflects no observed variability across those pairs. It does not establish equivalence.

## Main · Spin

5 synthesis sessions, 64 unseen devices. Brackets show paired 95% bootstrap intervals.

| Group | 0 | 1 | 2 | 5 | 10 [95%] | Normalized area [95%] |
|---|---:|---:|---:|---:|---:|---:|
| Correct | 0.881 | 0.900 | 0.900 | 0.900 | 0.900 [0.816, 0.950] | 0.899 [0.815, 0.949] |
| Reset | 0.881 | 0.881 | 0.881 | 0.881 | 0.881 [0.792, 0.929] | 0.881 [0.792, 0.929] |
| Swapped | 0.881 | 0.134 | 0.134 | 0.134 | 0.134 [0.055, 0.231] | 0.171 [0.094, 0.265] |
| Robust fixed | 0.885 | 0.885 | 0.885 | 0.885 | 0.885 [0.794, 0.933] | 0.885 [0.794, 0.933] |
| Frozen shifted | 0.188 | 0.188 | 0.188 | 0.188 | 0.188 [0.112, 0.276] | 0.188 [0.112, 0.276] |
| Frozen nominal | 0.917 | 0.917 | 0.917 | 0.917 | 0.917 [0.906, 0.927] | 0.917 [0.906, 0.927] |
| Classical | 0.188 | 0.892 | 0.883 | 0.849 | 0.814 [0.749, 0.870] | 0.818 [0.773, 0.857] |
| Privileged | 0.917 | 0.917 | 0.917 | 0.917 | 0.917 [0.906, 0.927] | 0.917 [0.906, 0.927] |

| Correct minus comparator | Final [95%] | Area difference [95%] | Worse session–devices |
|---|---:|---:|---:|
| Reset | 0.019 [0.001, 0.038] | 0.018 [0.001, 0.036] | 98/320 |
| Swapped | 0.766 [0.672, 0.856] | 0.727 [0.639, 0.813] | 10/320 |
| Robust fixed | 0.015 [-0.004, 0.036] | 0.014 [-0.004, 0.034] | 106/320 |
| Classical | 0.086 [-0.016, 0.176] | 0.080 [-0.012, 0.156] | 118/320 |
| Frozen shifted | 0.711 [0.595, 0.812] | 0.710 [0.594, 0.811] | 16/320 |

Reset minus swapped was 0.747 [0.655, 0.835]. Recovery fraction was 0.026 [0.002, 0.053]. Mean failures in ten support episodes were 0.347 [0.000, 1.078] for adaptive programs and 10.000 [10.000, 10.000] for active classical probes.

| Session | Correct | Reset | Swap | Robust | Gain over reset | Gain over robust | Action µs | Stored bytes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.741 | 0.713 | 0.057 | 0.713 | +0.028 | +0.028 | 2.42 | 16 |
| 2 | 0.950 | 0.917 | 0.111 | 0.922 | +0.033 | +0.028 | 3.12 | 16 |
| 3 | 0.951 | 0.936 | 0.162 | 0.936 | +0.015 | +0.015 | 2.28 | 16 |
| 4 | 0.944 | 0.921 | 0.138 | 0.926 | +0.023 | +0.018 | 2.06 | 16 |
| 5 | 0.912 | 0.916 | 0.203 | 0.925 | -0.004 | -0.014 | 2.23 | 16 |

Spin did not meet the two conditions for advancing to transfer. The robust comparison is a separate measure of practical value.

The first support changed reward by 0.019 [0.001, 0.038]. The next nine changed it by 0.000 [0.000, 0.000]. Of 320 session–device cases, stored values changed in 0, scores improved in 0 and scores declined in 0 between episodes 1 and 10. A counter can change without affecting actions. This descriptive split was motivated by the pilot.

## Main · Tongs

5 synthesis sessions, 64 unseen devices. Brackets show paired 95% bootstrap intervals.

| Group | 0 | 1 | 2 | 5 | 10 [95%] | Normalized area [95%] |
|---|---:|---:|---:|---:|---:|---:|
| Correct | 0.159 | 0.169 | 0.181 | 0.184 | 0.194 [0.041, 0.375] | 0.183 [0.038, 0.352] |
| Reset | 0.159 | 0.159 | 0.159 | 0.159 | 0.159 [0.022, 0.319] | 0.159 [0.022, 0.319] |
| Swapped | 0.159 | 0.087 | 0.091 | 0.087 | 0.081 [0.009, 0.175] | 0.090 [0.015, 0.183] |
| Robust fixed | 0.169 | 0.169 | 0.169 | 0.169 | 0.169 [0.025, 0.334] | 0.169 [0.025, 0.334] |
| Frozen shifted | 0.172 | 0.172 | 0.172 | 0.172 | 0.172 [0.094, 0.266] | 0.172 [0.094, 0.266] |
| Frozen nominal | 0.938 | 0.938 | 0.938 | 0.938 | 0.938 [0.875, 0.984] | 0.938 [0.875, 0.984] |
| Classical | 0.172 | 0.734 | 0.734 | 0.734 | 0.750 [0.641, 0.859] | 0.710 [0.605, 0.810] |
| Privileged | 0.719 | 0.719 | 0.719 | 0.719 | 0.719 [0.594, 0.828] | 0.719 [0.594, 0.828] |

| Correct minus comparator | Final [95%] | Area difference [95%] | Worse session–devices |
|---|---:|---:|---:|
| Reset | 0.034 [-0.031, 0.097] | 0.024 [-0.033, 0.084] | 16/320 |
| Swapped | 0.113 [0.022, 0.234] | 0.093 [0.012, 0.197] | 8/320 |
| Robust fixed | 0.025 [0.000, 0.066] | 0.015 [-0.004, 0.041] | 1/320 |
| Classical | -0.556 [-0.744, -0.334] | -0.527 [-0.707, -0.315] | 196/320 |
| Frozen shifted | 0.022 [-0.150, 0.225] | 0.011 [-0.154, 0.205] | 44/320 |

Reset minus swapped was 0.078 [-0.003, 0.184]. Recovery fraction was 0.063 [-0.056, 0.181]. Mean failures in ten support episodes were 8.275 [6.831, 9.534] for adaptive programs and 10.000 [10.000, 10.000] for active classical probes.

| Session | Correct | Reset | Swap | Robust | Gain over reset | Gain over robust | Action µs | Stored bytes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.062 | 0.016 | 0.031 | 0.062 | +0.047 | +0.000 | 28.67 | 16 |
| 2 | 0.469 | 0.391 | 0.156 | 0.391 | +0.078 | +0.078 | 18.84 | 8 |
| 3 | 0.078 | 0.062 | 0.016 | 0.047 | +0.016 | +0.031 | 30.58 | 16 |
| 4 | 0.344 | 0.312 | 0.203 | 0.344 | +0.031 | +0.000 | 37.00 | 16 |
| 5 | 0.016 | 0.016 | 0.000 | 0.000 | +0.000 | +0.016 | 20.13 | 16 |

Tongs did not meet the two conditions for advancing to transfer. The robust comparison is a separate measure of practical value.

The first support changed reward by 0.009 [-0.053, 0.078]. The next nine changed it by 0.025 [-0.013, 0.081]. Of 320 session–device cases, stored values changed in 320, scores improved in 12 and scores declined in 4 between episodes 1 and 10. A counter can change without affecting actions. This descriptive split was motivated by the pilot.

[Paired comparisons](../tables/ahl_contrasts.csv) · [Curves and intervals](../tables/ahl_curves.csv) · [Synthesis sessions](../tables/ahl_sessions.csv) · [Runtime](../tables/ahl_runtime.csv) · [Job totals](../tables/ahl_costs.csv) · [Cumulative failures](../tables/ahl_failures.csv)

Session numbers are local to this study. Pilot session 1 reappears unchanged on new devices in the main study. Candidate and command counts come from solver logs and can differ in granularity. Requests count simulator submissions. Program size uses file bytes and syntax tree nodes. Memory counts eight bytes per saved scalar, excluding container overhead. Action times are medians of episode means in microseconds, excluding message passing. Updates use the median time at episode end. Limit excursions count commands flagged before clipping.

The runtime table measures physically executed calls. It omits repeated, cached readouts. Session zero covers the classical probes and historical reference controls. Simulation process CPU includes communication overhead. Program wall time is measured inside the worker. These clocks overlap. Discovery is accounted at job level in the ledger.

## How much interaction did each phase use?

Physical execution counts exclude reused identical readouts. The development screen includes all candidate probes. Discovery totals are self-reported and use a conservative upper bound for early tongs scans. For core workloads each Spin command advances two integration steps and each tongs command advances ten. Verification and replay jobs appear in infrastructure CPU time, outside these counts.

| Phase | Task | Control commands | Physics steps |
|---|---|---:|---:|
| Development including target check | Spin | 1,744,000 | 3,488,000 |
| Pilot · Adaptive support | Spin | 20,000 | 40,000 |
| Pilot · Adaptive and robust readout | Spin | 16,000 | 32,000 |
| Pilot · Classical support | Spin | 20,000 | 40,000 |
| Pilot · Reference readout | Spin | 28,000 | 56,000 |
| Full · Adaptive support | Spin | 1,600,000 | 3,200,000 |
| Full · Adaptive and robust readout | Spin | 2,560,000 | 5,120,000 |
| Full · Classical support | Spin | 320,000 | 640,000 |
| Full · Reference readout | Spin | 896,000 | 1,792,000 |
| Discovery for 5 evaluated sessions | Spin | 9,825,167 | 19,650,334 |
| Development including target check | Tongs | 265,317 | 2,653,170 |
| Pilot · Adaptive support | Tongs | 14,000 | 140,000 |
| Pilot · Adaptive and robust readout | Tongs | 40,000 | 400,000 |
| Pilot · Classical support | Tongs | 14,000 | 140,000 |
| Pilot · Reference readout | Tongs | 9,480 | 94,800 |
| Full · Adaptive support | Tongs | 1,120,000 | 11,200,000 |
| Full · Adaptive and robust readout | Tongs | 2,863,202 | 28,632,020 |
| Full · Classical support | Tongs | 224,000 | 2,240,000 |
| Full · Reference readout | Tongs | 211,966 | 2,119,660 |
| Discovery for 5 evaluated sessions | Tongs | 423,583 | 4,235,830 |

## Adaptive HL cost ledger

| Component | Jobs | Failed | CPU s | Allocated core s | Sum of job durations (s) |
|---|---:|---:|---:|---:|---:|
| screen | 4 | 0 | 833.542 | 1112 | 62 |
| infrastructure | 7 | 0 | 697.182 | 1116 | 342 |
| discovery | 4 | 0 | 2239.839 | 14988 | 1455 |
| pilot | 2 | 0 | 393.887 | 668 | 167 |
| main | 4 | 0 | 19133.08 | 22248 | 1418 |
| diagnostic | 2 | 0 | 1195.713 | 1355 | 151 |

Completed batch jobs only. Parallel jobs overlap. Discovery includes the simulator workers for both programs. Evaluation includes support, readouts and controls. GPU allocation and extra purchases were zero. Codex inference time, price and token counts are unavailable. Failures are physical outcomes with no assumed dollar penalty. There is no like-for-like break-even estimate.


## What the pilot shows

On Spin, the first program’s reward changed by about 0.055 relative to reset. The much larger gap against exchanged memory mostly reflects damage from the wrong state. All observed improvement appeared by one support episode. This case is compatible with rapid calibration. It does not show continued improvement with additional experience.

The first tongs program failed on all four readout starts, even with correct memory. The robust entry also failed. Observation-only classical calibration paired with the historical controller succeeded on all four. A possible explanation is inadequate manipulation skill in the new controllers. This is a separate bottleneck from recovering the hidden offset. The classical comparison combines a different controller with an active calibration procedure.

Both pilots ran to completion. Both samples expanded under the locked rule with every program retained, including the unsuccessful session. A research advisor should examine how often a non-adaptive program solves the shift within one episode and how much of the swap gap represents harm.

## Replication and resource limits

All ten sessions froze both entries. The second and third tongs sessions reported 4 versus 5 and 0 versus 2 successes in separate 12-device development checks, comparing adaptive with robust. Different solver-defined protocols preclude pooling these numbers. The second tongs session uses upper bounds for its first three command counts. All are Codex coding contexts, with no externally billed model service. Exact model variants and per-session usage were unavailable.

Re-executing both pilots with the same frozen inputs reproduced all score, length and memory records exactly. Runtime measurements are excluded from equality checks. No independent session receives evaluation feedback. The manuscript checkpoint remains 8 January 2027.

The fourth tongs development check found 1 of 12 cold successes, 3 of 12 with one support episode and 3 of 12 with robust fixed control. The fifth found 2 of 16 successes with each submitted method at a shortened horizon. No development scores were used to drop sessions. All ten tongs programs were locked before the 64-device draw. Two pending allocations were replaced for scheduling reasons without using any CPU time or modifying that draw.

The later four Spin development comparisons were 0.949 versus 0.921, 0.964 versus 0.948, 0.951 versus 0.934 and 0.913 versus 0.919, using one support episode versus fixed control. Different development samples and protocols prevent a pooled estimate. The small differences motivate checking whether a competent within-episode controller leaves any additional value for retained memory.

## Main Spin interpretation

Memory helps relative to cold execution by 0.019 on average. Reset outperformed incorrect memory by 0.747. Thus most of the 0.766 correct-versus-swapped gap is a penalty for applying the wrong state. One of five sessions did worse than its own cold version. The mean contrast with robust fixed control includes zero in its interval. The new programs also differ from the historical controller, so the 0.711 advantage over that shifted controller cannot be credited to memory.

All 320 session–device histories retained exactly the same values after the first update, including every intermediate episode. These results support a small one-episode calibration benefit. They do not show ongoing improvement with more observations. The reset contrast failed the predeclared 0.05 effect-size criterion, so there is no Turn transfer test in this cohort.

The classical reference unexpectedly fell from 0.892 at one probe to 0.814 at ten. A retrospective evaluator-only check found that 2 of 64 devices exceeded 0.01 rad mean absolute encoder error after one probe, versus 19 of 64 after ten. The median error stayed below 0.000002 rad. Occasional large errors can affect the arithmetic mean even when the typical single probe is accurate. This diagnostic used ground truth only after evaluation. Any change to the estimator would require a new study.

**Native-task cross-check.** On three development starts per task, replaying a nominal and two shifted conditions through both the evaluation wrapper and the original environments gave identical rewards and termination flags for all 3,000 Spin and 2,226 tongs transitions. Maximum absolute observation discrepancy was below 10⁻¹⁵. This check covers the sampled trajectories.

An exploratory time split localized most of the small benefit. The first 100 actions account for 0.0162 of the 0.0191 full-episode gain over reset, about 85% of the point estimate. In the remaining 900 actions, the score difference was 0.0032 [−0.0118, 0.0260]. Cold execution largely catches up. The penalty for swapped state persists late into the episode. A prospective test could vary the allowed start-up time while keeping the physical shift fixed.

## What would make deployment worthwhile?

One Spin support episode consumes 500 commands, or 10 simulated seconds. Ten consume 5,000 commands, or 100 seconds, before a 1,000-command evaluation. Across these five programs the last nine windows consume 4,500 commands per device with no change to the measured score or memory. A tongs window costs 350 commands, or 7 simulated seconds. Ten consume 70 seconds. A robust fixed program needs no separate support window. A real deployment might credit useful work completed during support, so these counts are separate from monetary cost.

At comparable performance, a break-even number of deployments could be calculated by dividing additional up-front cost by positive net savings per deployment, including support, execution and the cost of failed attempts. Neither a narrow performance-equivalence bound nor a model price was established here. No dollar savings or deployment threshold can be inferred. The single-session time cap covers both submissions jointly and does not show how much more it costs to generate the adaptive version.

The nominal development diagnostic exposes a substantial skill gap on tongs. The cold adaptive programs solved 10% of unshifted trials and the robust programs solved 20%, against 87.5% for the historical controller on the same starts. Even without a shift, joint synthesis seldom produced a reliable manipulator. This limits what a failed adaptation comparison can establish. A new study should independently replicate competence under a longer matched development budget before comparing persistence, with no retrospective deletion of weak sessions.

## Main tongs interpretation

Correct memory solved 62 of 320 session–device tests, compared with 51 after reset, 26 after exchange and 54 with robust control. These 320 observations share 64 devices and five solvers. The paired interval for the 0.034 gain over reset spans zero. The 0.025 advantage over robust has a lower bound of zero. The correct-versus-swapped gap alone cannot establish useful adaptation. Tongs did not qualify for the mouse study.

Between the first and tenth support episodes, stored numbers changed in all 320 cases. Only 12 failures became successes and four successes became failures. Seven of the eight net gains came from one session. The paired interval for the additional nine episodes is [−0.013, 0.081]. A further limitation is that a single tongs start per device cannot separate within-device start variability from device differences.

The classical arm achieved 48 of 64 successes and informed correction 46 of 64. On paired starts the classical arm won three and lost one. Its 0.031 advantage has a device-pair interval of [−0.031, 0.094]. The informed correction respects joint limits, so it is not a performance ceiling. Active calibration probes intentionally prioritize measurement, which explains their high failure counts under the manipulation objective. Their controller was already strong, and these results do not assign its motor skill to the calibration procedure.

## Decision for scientific review

Retain a narrow finding about early performance and the risks of incorrect memory. Neither study establishes a sustained learning curve across independent discoveries. Preserve the closed studies and their negative results. The next decision is whether a time-limited deployment makes the small early benefit useful. Would a separately budgeted, competence-matched replication clarify the tongs result? What hardware measurements would justify these stress-test ranges?

The 23 completed CPU jobs used 24,493.243 CPU seconds and 41,487 allocated core seconds. The nominal check and timing replay are included. Two earlier requests were withdrawn before starting and used zero allocated time. No GPU or external paid API was used. A combined model-plus-compute price remains unavailable.

## Frozen discovery cohort

| Task | Sessions | Commands | Rollouts | Reported candidate evaluations | Structure stages | Tuning stages |
|---|---:|---:|---:|---:|---:|---:|
| Spin | 5 | 9,825,167 | 42,383 | 17,315 | 45 | 39 |
| Tongs | 5 | 423,583 | 2,399 | 1,827 | 38 | 21 |

[All ten sessions](../tables/ahl_discovery.csv) · Each row covers two programs produced under a single joint budget. The elapsed column starts at the first simulator request and excludes earlier planning. Each solver classified its own stages. Counting conventions differ, so candidate counts are descriptive. No solver saw another session’s results. A common coding model family and development distribution may induce correlated solutions. Session resampling cannot represent all future model families.

## Exploratory Spin replay by time window

![Spin time windows](../figures/ahl_timing.png)

After examining the five-session main result, we specified a split between the first 100 commands and the remaining 900. The 2,560 readouts reuse the frozen task, programs, starts and archived memory at budget ten. No additional adaptation was allowed. Each original whole-episode reward reproduced exactly. Each window reports its own fraction of successful steps with the same paired resampling scheme.

| Window | Condition | Mean [95%] | Correct minus condition [95%] |
|---|---|---:|---:|
| First 100 | Correct | 0.434 [0.290, 0.554] | — |
| First 100 | Reset | 0.272 [0.160, 0.371] | 0.162 [0.092, 0.241] |
| First 100 | Swapped | 0.077 [0.037, 0.129] | 0.357 [0.234, 0.476] |
| First 100 | Robust fixed | 0.300 [0.178, 0.392] | 0.135 [0.066, 0.204] |
| Last 900 | Correct | 0.951 [0.873, 0.995] | — |
| Last 900 | Reset | 0.948 [0.859, 0.993] | 0.003 [-0.012, 0.026] |
| Last 900 | Swapped | 0.140 [0.056, 0.243] | 0.811 [0.712, 0.900] |
| Last 900 | Robust fixed | 0.950 [0.860, 0.993] | 0.002 [-0.015, 0.025] |

[Segment results](../tables/ahl_spin_windows.csv) · Weight the early gap by 0.1 and the late gap by 0.9 to recover the full-episode gap. This reanalysis cannot validate a new policy or establish a causal mechanism.

## How competent are the new programs without a shift?

This retrospective diagnostic uses the first nominal start for each of 16 earlier development configurations. Reuse the historical controller’s score on each start. Run each newly frozen program on that same start with zero offsets and no support. The question is whether the underlying task is already difficult before any hidden shift. This is separate from the main unseen-device study. No entry was changed or selected.

| Nominal task | Historical | Cold adaptive | Robust fixed | Cold minus historical | Robust minus historical | New commands |
|---|---:|---:|---:|---:|---:|---:|
| Spin | 0.933 [0.903, 0.954] | 0.870 [0.775, 0.928] | 0.875 [0.777, 0.933] | -0.063 [-0.158, 0.007] | -0.058 [-0.154, 0.010] | 160000 |
| Tongs | 0.875 [0.688, 1.000] | 0.100 [0.000, 0.250] | 0.200 [0.037, 0.412] | -0.775 [-0.950, -0.562] | -0.675 [-0.887, -0.412] | 141906 |

The intervals resample five sessions and 16 paired starts independently. Historical references were developed separately and had different resources. The task of jointly discovering two new policies under a short deadline can limit basic motor skill. This comparison cannot isolate the cost of adding memory.
