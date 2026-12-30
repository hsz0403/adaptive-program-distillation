# DexJoCo 1 v1.1 · From tongs to mouse clicks

[Advisor briefing](../STATUS.md) · Exploratory evidence

## Question and motivation

Can the same hand calibration learned while pinching tongs improve mouse clicks? A useful target should first lose performance under a plausible shift and recover it when compensated.

**Hypothesis.** A flexion zero offset causes recoverable click errors. Memory from the same device should outperform another device’s calibration on fresh starts.

## Design and comparison groups

DexJoCo 1 v1.1 on MuJoCo 3.4, following arXiv 2605.16257. We obtained 100 randomized-object demonstrations per task. Each 50 Hz action includes a wrist pose and 16 finger positions. Tongs require three cycles and sustained lift. Mouse success requires a click on the pad and sustained placement. An evaluator adds a shared signed reference displacement of magnitude 0.04–0.12 radians to nine flexion joints. Only the evaluator can apply the known offset. A classical 40-step source pose hold compares observed joints with a factory reference. This is dedicated calibration, with no learned teacher or passive adaptation.

Compare clean nominal, perturbed reset, one fixed correction selected on eight tongs devices, known correction, same-device and reciprocal swapped estimates. Matched-scene replay restores official starts. A single script and a separate nearest-image policy face new starts. The latter selects among 68 demonstrations per task by three initial RGB views. It runs open loop afterwards. It has no simulator state, hidden offset or start identifier.

**Sample and metrics.** Entries are success counts. Differences are fractions of starts. Paired 95% percentile intervals use 10,000 resamples of reciprocal exchange groups. Restored scenes have 12 pairs. New image queries have eight independent pairs. The single script reuses four device pairs with fresh starts. Other replay screens reuse two pairs and are descriptive only.

## Results and uncertainty

**Headless checks.** All six tasks passed the first recorded scene. The official replay routine succeeded on four of four tongs and four of four mouse examples, overlapping the first checks. Offline dataset loading initially failed because the metadata still required videos. A separate metadata view omitted video features. The numeric actions and scenes were retained. These are compatibility checks.

| Setting and task | n | Nominal | Reset | Fixed | Known | Matched | Swap | Match − swap [95%] | Match − fixed [95%] | Known − reset [95%] |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Replay, pinch tongs | 24 | 24 | 7 | 13 | 23 | 13 | 4 | +0.3750 [+0.1667, +0.6250] | +0.0000 [-0.2500, +0.2500] | +0.6667 [+0.5000, +0.8333] |
| Replay, click mouse | 24 | 24 | 22 | 22 | 24 | 24 | 23 | +0.0417 [+0.0000, +0.1250] | +0.0833 [+0.0000, +0.2083] | +0.0833 [+0.0000, +0.2083] |
| New, fixed script, pinch tongs | 8 | 1 | 0 | 1 | 1 | 1 | 1 | +0.0000 [+0.0000, +0.0000] | +0.0000 [+0.0000, +0.0000] | +0.1250 [+0.0000, +0.3750] |
| New, fixed script, click mouse | 8 | 1 | 1 | 1 | 1 | 1 | 1 | +0.0000 [+0.0000, +0.0000] | +0.0000 [+0.0000, +0.0000] | +0.0000 [+0.0000, +0.0000] |
| New, image retrieval, pinch tongs | 16 | 6 | 2 | 6 | 6 | 6 | 2 | +0.2500 [+0.0625, +0.4375] | +0.0000 [-0.2500, +0.2500] | +0.2500 [-0.0625, +0.5625] |
| New, image retrieval, click mouse | 16 | 11 | 13 | 9 | 11 | 12 | 13 | -0.0625 [-0.2500, +0.1250] | +0.1875 [+0.0625, +0.3750] | -0.1250 [-0.3125, +0.0000] |
| Other replay, hammer nail | 4 | 4 | 3 | 1 | 4 | 4 | 4 | +0.0000 [+0.0000, +0.0000] | +0.7500 [+0.5000, +1.0000] | +0.2500 [+0.0000, +0.5000] |
| Other replay, water plant | 4 | 4 | 3 | 3 | 3 | 3 | 2 | +0.2500 [+0.0000, +0.5000] | +0.0000 [-0.5000, +0.5000] | +0.0000 [+0.0000, +0.0000] |
| Other replay, pick bucket | 4 | 4 | 2 | 2 | 4 | 3 | 2 | +0.2500 [+0.0000, +0.5000] | +0.2500 [+0.0000, +0.5000] | +0.5000 [+0.5000, +0.5000] |
| Other replay, fold glasses | 4 | 4 | 2 | 1 | 4 | 2 | 2 | +0.0000 [+0.0000, +0.0000] | +0.2500 [+0.0000, +0.5000] | +0.5000 [+0.5000, +0.5000] |

The dedicated tongs calibration probe had mean absolute error 0.00076 rad on the image-retrieval devices. Both retrieval banks returned 14 distinct demonstrations across 16 queries. The mouse comparison with a fixed state looks favorable, yet reset and swapped memory both succeeded more often. No task was chosen on these results.


## Compute and API costs

Measured 1,783.76 CPU seconds over 12 jobs, including 328.35 seconds from two failed attempts. The first parallel screen exhausted memory and was rerun unchanged with more RAM. No GPU, inference during simulation or incremental paid API and cloud charges.

## Interpretation and limitations

Tongs were sensitive to the displacement. Matched memory beat swapping on fresh image queries, yet tied the fixed correction. Mouse performance remained high under perturbation. This screen gives no clear reason to fund a large synthesis study on mouse clicks.

**Negative results and caveats.** Small samples and open-loop contact dynamics limit generalization. Near-perfect angle recovery did not reproduce known-compensation success on tongs. A zero-width bootstrap interval with few pairs does not rule out a population effect. The simulated offset distribution is hypothetical.

## Next experiment

Test a short command delay and examine the gap between known and estimated correction. Require independent starts and measurable recovery before scaling.

**For scientific review.** Should the primary gate require known compensation to improve on both reset and a fixed source-tuned correction? Does dedicated probing represent the intended deployment setting?
