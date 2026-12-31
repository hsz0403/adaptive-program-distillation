# Adaptive heuristic learning

[Advisor briefing](../STATUS.md) · [All screened shifts](../tables/ahl_shifts.csv) · 30 December 2026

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

Both candidate shifts show loss and recovery on their source tasks. At the weaker Spin gain, inverse compensation recovers nothing. The four-step lag heuristic recovers little. Hand delay caused no loss on this small tongs screen. These findings motivate prioritizing calibration offsets. The large offsets are stress tests and have no measured prevalence in hardware. Some fixed perturbations respond to a policy change alone. A sizable gap to an informed controller does not imply the student can identify the cause.

## Cost, limitations and next tests

Four CPU jobs used 833.5 CPU seconds and 1,112 allocated core seconds. No GPU, additional paid API or cloud use. The value of the coding sessions and exact model token counts are unknown. The pilot will separate discovery from support and deployment costs. Break-even analysis requires comparable task performance.

Fresh solvers receive only one task and development simulator. The first setting permits observations and commands only. No binary success feedback is delivered during adaptation. Freeze source and evaluation choices before unseen devices. Compare 0, 1, 2, 5 and 10 support episodes with cloned, non-updating test episodes. Investigate transfer only after testing within-task memory. The secondary pen study retains the original score and the acknowledged oscillation caveat. No novelty is claimed for that caveat.

**Questions for review.** Which shifts remain practically significant after tuning a single fixed program? Does any memory advantage survive a device swap and exceed the fixed control? Should scores be discounted for support failures before looking for transfer?
