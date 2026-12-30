# Does timing matter in a contact simulator?

[Advisor briefing](../STATUS.md) · [Puck table](../tables/puck.csv) · **Custom MuJoCo development study**

## Question and hypothesis

We tested whether the timing effect on the [analytic slider](slider.md) persists when a moving puck also rotates. The hypothesis was that timing improves line-crossing performance even if endpoint control appears solved.

## Setup and controls

The simulator includes ground friction, torsion, initial spin and a delayed time measurement. The source goal is stopping within 0.06 m of a target. The second goal is crossing a line within 0.12 m/s of a target speed. Sixteen exchange pairs received 16 new starts per object per condition. We compared five passive source trials, no history, a donor, dropped timing, shuffled labels, classical identification, privileged physics and five direct target trials. We reused fits from the analytic study.

## Evidence

| Target condition | Success | Same-state advantage in percentage points [95% interval] |
|---|---:|---:|
| Cold | 12.11% | 87.89 [75.98, 97.07] |
| Wrong object | 20.51% | 79.49 [60.74, 95.51] |
| Timing removed | 52.73% | 47.27 [32.23, 61.72] |
| Correct, shuffled, classical, direct or privileged | 100% each | 0 [0, 0] |

Each target condition has 512 starts. Intervals use 5,000 paired group draws. Degenerate intervals describe the observed sample only. Source success was 100% both with timing and without it.

## Costs, negative results and limits

About 11.0 event CPU seconds and $0 incremental paid API or cloud charges. Timing distinguishes states here, yet matched labels add no detectable advantage. A ceiling masks small performance differences. The analytic 50% bound does not apply to this contact simulation.

## Next experiment and review question

Measure line-speed error continuously under independently varied delay and sensor noise. Should the main metric prioritize average error or the probability of a severe miss?
