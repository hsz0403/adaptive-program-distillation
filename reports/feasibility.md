# Is there enough recoverable loss on Finger?

[Advisor briefing](../STATUS.md) · **Development screen**

## Question and hypothesis

The target task must respond to motor calibration for a negative transfer result to be informative. We required nominal rewards of at least 0.20 on both tasks and a target advantage of at least 0.05 for compensation with known actuator multipliers.

## Setup and controls

We optimized the spin and turn controllers separately on nominal dynamics. Each development screen used 24 simulated devices per task and eight fresh starts per device. We compared nominal operation, attenuated operation without adaptation, fixed global corrections and privileged compensation. We measured mean step reward and clipping. The first accelerated observation check caught a sensor mapping error before search. We corrected it and checked observations against the reference simulator.

## Outcomes

| Development revision | Nominal spin | Nominal turn | Cold turn | Privileged turn | Recovery |
|---|---:|---:|---:|---:|---:|
| Initial controller | 0.4041 | 0.3749 | 0.3424 | 0.3620 | +0.0197 |
| Reserved actuator range | 0.2863 | 0.3048 | 0.3055 | 0.3048 | −0.0007 |
| Revised turning and stopping | 0.2863 | 0.3764 | 0.3511 | 0.3764 | +0.0253 |

The last recovery has a retrospective 95% paired device bootstrap interval of [0.0040, 0.0480] across 5,000 draws. A separate ten-pair pilot with eight starts per device informed the held-out sample size. Its student gained 0.1207 [0.0879, 0.1574] over cold start on spin. It did not enter the held-out analysis.

## Costs, negative findings and limits

The four main controller search and screening jobs consumed about 596 CPU seconds combined. The paired pilot used another 150 CPU seconds. Incremental paid API and cloud charges were $0. Initial privileged compensation clipped 83.1% of spin and 49.4% of turn commands. Removing clipping still left a small target effect. Privileged division by a known multiplier is a diagnostic with actuator limits. It does not bound optimal control.

## Next experiment and review question

The follow-up [puck study](puck.md) tests a system with observable timing. For another Finger study, should development eligibility be based on a lower confidence limit for recovery or on the point estimate alone?
