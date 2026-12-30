# DexJoCo · Independent replication on mouse and glasses

[Advisor briefing](../STATUS.md) · Exploratory evidence

## Question and motivation

Does the apparent benefit on glasses persist on new devices? The six-task pilot suggested an improvement on glasses and a negative contrast on mouse.

**Hypothesis.** Useful matching should improve on the swapped state, a source-tuned fixed preview and no correction.

## Design and comparison groups

Freeze the same 68-demonstration bank per task, three initial public camera views, retrieval and subsequent open-loop execution. The source is still a 40-step tongs pose hold. A shared delay of two to eight 50 Hz frames affects 16 finger channels. The receiver gets only the estimated correction. No target tuning or added synthesis. Calibration recovered the integer delay exactly on all devices.

Clean nominal, delayed reset, source-tuned eight-frame preview, privileged lag, matched estimate and reciprocal donor estimate. Mouse was the original target. Glasses was chosen after seeing all six results, making replication especially important.

**Sample and metrics.** 64 newly drawn devices, 64 new scenes per task and 32 independent swap pairs. Tasks share the devices. Success counts out of 64 and paired differences in proportions. Percentile intervals use 10,000 resamples of complete pairs. Do not pool with the first 16.

## Results and uncertainty

| Task | Nominal | Reset | Fixed | Known | Matched | Swap | Match − swap [95%] | Match − fixed [95%] | Known − reset [95%] |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| click mouse | 43 | 40 | 38 | 40 | 40 | 45 | -0.0781 [-0.1875, +0.0312] | +0.0312 [-0.0781, +0.1406] | +0.0000 [-0.0938, +0.0938] |
| fold glasses | 21 | 16 | 14 | 19 | 19 | 20 | -0.0156 [-0.1406, +0.1250] | +0.0781 [-0.0312, +0.1875] | +0.0469 [-0.0938, +0.1875] |

On mouse, matching won three comparisons and lost eight, with 53 ties. On glasses it won eight and lost nine, with 47 ties. The [smaller screen](study-0008.md) found +0.3125 on glasses.

## Compute and API costs

Measured 1,420.09 CPU seconds. The 768 task episodes and 65 probes represent 8,063.78 simulated seconds. No failures of execution, GPU use, paid API or cloud charges.

## Interpretation and limitations

The glasses advantage did not replicate. Matching changed success by −1.56 percentage points on glasses and −7.81 points on mouse. Both intervals include zero. Known compensation did not improve the mouse average over reset. The original 16-device screen overstated the evidence for scaling.

**Negative results and caveats.** Initial image retrieval gives limited nominal success, especially on glasses. Preview cannot repair a poor plan. Clean delay identification and simulation conditions restrict the interpretation. These intervals do not establish equivalence.

## Next experiment

Pause program synthesis for these task and perturbation combinations. Develop a stronger nominal feedback controller on development data before testing recoverability again.

**For scientific review.** Should reliable nominal closed-loop success be a prerequisite for a new screen? How much recoverable loss would justify further work?
