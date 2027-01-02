# What brings the camera back after a push?

January 2, 2027 UTC · Preregistered physical diagnostic and separate development follow-up

**Bracing reduced peak camera displacement by 2.98 mm with live control and 3.00 mm during playback of undisturbed commands. On the same 24 layouts, late recovery could still depend on current measurements.** On these trajectories a much smaller initial deflection can be explained by the mechanical support available under the original command sequence. Live changes in high-level commands become important in a narrower condition later in the movement.

![Displacement under live control and clean action playback](../figures/dex11_brace.png)

## Test of the passive explanation

The two-handed task allows a pass even when the nominal supporting hand never participates. Does using that hand confer physical stability? We tested one engineering line, the revised camera controller E59 and its earlier axial version. For each version and each of 24 independent native starts we either left both arms active or kept the left target at its initial configuration. We applied a lateral force of 1.5 camera weights for 60 milliseconds in either direction starting at command 594, with a matched unforced reference. We repeated each branch by replaying the unforced commands from that same start, version and arm condition. This retained the contact dynamics and low-level servos. Unforced playback reproduced the reference. Controllers had ordinary state feedback and no disturbance notification. Playback is a diagnostic with advance knowledge of the unforced path.

The primary outcome is the peak camera-center displacement from the corresponding unforced path during the first 260 ms. We computed peak values before averaging the two directions within layout. The paired difference is parked minus active left hand. We required a 2 mm observed reduction and a positive lower 95% bound. Intervals resample whole layouts 10,000 times. Repeated directions and code variants do not add independent layouts.

| Comparison | Difference in peak displacement, mm | 95% interval |
| --- | ---: | ---: |
| E59 live, primary | 2.979 | 2.855 to 3.100 |
| E59 playback | 2.995 | 2.873 to 3.116 |
| E59 live minus playback effect | −0.017 | −0.019 to −0.015 |
| Earlier version live | 1.925 | 1.890 to 1.961 |
| Earlier version playback | 1.926 | 1.890 to 1.962 |

All 576 executions passed the official task. Only 144 passed the stricter photography screen, all in the E59 two-hand condition. This separates the benchmark event from meaningful bimanual handling. All 24 layouts favored the second hand on the primary outcome. The difference between the two reductions is small relative to the pulse response. The experiment does not isolate passive contact from the underlying servo action.

## Why the late trajectory matters

We counted recovery after an excursion when the camera returned within 1 mm and 1 degree of its own unforced path for five consecutive observations by 660 ms. Under the positive pulse with the supporting hand parked, E59 returned in 24/24 live runs and 0/24 playback runs. Mean displacement at 660 ms was 0.477 and 1.369 mm respectively. With both hands available all 24 returned in either direction in both conditions. Thus the strongest contrast concerns a degraded controller. This secondary observation motivated a separate test.

In four new development layouts we replaced one or both feedback channels during the response with readings from the corresponding time in the same layout's unforced trajectory. All other channels stayed live. The camera channel here is its rigid pose in the world. This experiment uses privileged state and includes no pixel input. Each run received only one stream. We checked delivered packets, action equality under two-channel replacement through the intervention and exact clean reproduction.

| Feedback replaced for 32 commands | Positive pulse, left parked, residual at 660 ms | Five-step return | Both hands, residual |
| --- | ---: | ---: | ---: |
| Neither | 0.632 mm | 4/4 | 0.347 mm |
| Camera pose | 2.169 mm | 0/4 | 0.811 mm |
| Robot proprioception | 0.701 mm | 4/4 | 0.189 mm |
| Both | 1.508 mm | 0/4 | 0.521 mm |

All 80 runs passed the official task, 40 passed the strict checks. Substituting the camera pose mattered most after the positive pulse. Replacing both channels sometimes caused less error than replacing just one. Inconsistent information may itself be harmful. These four layouts do not establish a population difference. A new 50-layout study specifies the residual effect of losing the camera response with both hands engaged as primary. A reviewer should ask whether a submillimetre improvement is useful when task completion already saturates, and whether changing impulse time or direction removes the advantage.

[All conditions](../tables/dex11_brace_recovery.csv) · [Contrasts](../tables/dex11_brace_contrasts.csv) · [Time series](../tables/dex11_brace_curve.csv) · [Channel intervention](../tables/dex11_camera_reactions.csv) · [Photography audit](dex11_photography.md) · [Costs](dex11_costs.md)

## Independent lateral force intervention

A second arm reduced mean target displacement after a 60 ms push from 11.09 to 0.91 mm. Every one of the 500 program and layout combinations had less motion after averaging both directions. Ten independent HL programs contributed to this test. Physical completions under a push were 950/1,000 with both arms and 984/1,000 with the second arm neutral. The estimated difference was −3.4 percentage points. The 95% interval across programs and layouts spanned −15.0 to +4.5. Two tablet programs accounted for the entire disagreement, in opposite directions. [Full comparison](dex11_stabilization.md)
