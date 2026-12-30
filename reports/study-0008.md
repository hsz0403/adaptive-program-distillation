# DexJoCo · Finger delay on unseen starts across six tasks

[Advisor briefing](../STATUS.md) · Exploratory evidence

## Question and motivation

Does lag compensation learned on tongs help a robot with a new scene, where it must select its own plan?

**Hypothesis.** The replay improvement on mouse persists when the controller chooses a demonstration from initial images.

## Design and comparison groups

Freeze the tongs probe, source-tuned global preview of eight steps and three-view RGB nearest-neighbor rule. Use 68 demonstrations per task in disjoint reference banks. Each trial selects a plan once, executes without feedback and uses the official task success criterion. Lag is uniform over two through eight frames, shared across all 16 finger joints and across tasks. Calibration sees only a 40-step tongs proprioception record and a nominal reference. It inferred the integer delay exactly.

Clean, delayed without correction, global preview, evaluator-only known preview, measured preview and reciprocal donor preview. The primary comparison is same minus swap on mouse. The other five tasks are descriptive.

**Sample and metrics.** 16 new devices and starts per task. Each device is shared across tasks and conditions. Success counts out of 16 and 95% paired percentile intervals on differences in proportions from 10,000 resamples of eight reciprocal groups. No pooling with replay.

## Results and uncertainty

| Task | Nominal | Reset | Fixed | Known | Same | Swap | Same − swap [95%] | Same − fixed [95%] | Known − reset [95%] |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| pinch tongs | 6 | 5 | 4 | 7 | 7 | 6 | +0.0625 [-0.1250, +0.2500] | +0.1875 [+0.0625, +0.3750] | +0.1250 [-0.1250, +0.4375] |
| click mouse | 9 | 12 | 9 | 9 | 9 | 12 | -0.1875 [-0.3750, -0.0625] | +0.0000 [-0.1875, +0.1875] | -0.1875 [-0.3750, -0.0625] |
| hammer nail | 5 | 4 | 5 | 5 | 5 | 4 | +0.0625 [+0.0000, +0.1875] | +0.0000 [-0.1875, +0.1875] | +0.0625 [-0.1250, +0.2500] |
| water plant | 13 | 11 | 15 | 12 | 12 | 12 | +0.0000 [-0.1875, +0.1875] | -0.1875 [-0.3750, -0.0625] | +0.0625 [-0.1250, +0.2500] |
| pick bucket | 8 | 5 | 9 | 8 | 8 | 7 | +0.0625 [-0.1875, +0.3125] | -0.0625 [-0.2500, +0.1250] | +0.1875 [-0.1250, +0.5000] |
| fold glasses | 4 | 5 | 2 | 7 | 7 | 2 | +0.3125 [+0.0625, +0.5000] | +0.3125 [+0.0625, +0.5625] | +0.1250 [+0.0000, +0.3125] |

## Compute and API costs

Measured 1224.53 CPU seconds including rendering. The 576 task episodes and 17 probes represent 4914.7 simulated seconds. Zero failed jobs, GPU use or incremental API and cloud charges.

## Interpretation and limitations

Correct lag lost 18.75 percentage points against swapped lag on mouse. Folding glasses gained 31.25 points in a secondary screen. On glasses, the matched state exceeded reset by only 2/16, compared with 5/16 over swapping. Three of those five net successes reflect the weaker donor control relative to reset.

**Negative results and caveats.** Exact lag identification did not ensure that the nominal plan was appropriate. Even clean mouse plans succeeded only nine times. The glasses comparison is one of several small exploratory screens. Their intervals have no multiplicity adjustment and only eight independent pairs. This was a classical probe with open-loop preview.

## Next experiment

Keep the mouse result. Independently replicate the glasses comparison against reset and global preview. Improve nominal control on development scenes before allocating a synthesis budget.

**For scientific review.** Would a reliable new-start controller change the sign of the mouse effect? Is the glasses result sufficiently strong to justify independent replication?
