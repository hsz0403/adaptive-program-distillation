# What did the camera programs aim at?

January 2, 2027 UTC · Heuristic Learning · RQ1 · Retrospective physical audit

Every one of the 500 official photography failures missed the axial tolerance at first shutter contact. In 343 the direction also failed. The full optical frame still contained the logo on all 1,600 starts.

![Each program’s median axial offset for the body and the viewing marker](../figures/dex11_projection.png)

## What counts as taking the photograph?

The [randomized study](dex11_marker.md) tested whether explicitly relating the viewing marker to a goal cylinder changes discovery. The official task checks the marker at shutter contact. Optical framing instead asks whether the whole logo falls inside a modeled pinhole view. A third question concerns the narrower crop shown on the camera screen. We reconstructed the physical reasons these tests can disagree. The robot manipulates a camera using state observations. This experiment does not evaluate visual perception.

The viewing marker sits 120 mm forward and 30 mm laterally from the camera body origin. Its world position is the body origin plus this offset rotated by the current camera orientation. Along the goal axis, the allowed displacement from the center is at most 100 mm. For a camera pointing straight down this axis, centering the marker can therefore leave the body origin outside the accepted region. Radial distance must be at most 160 mm and alignment error at most 10 degrees. We repeated the calculation using the body origin while keeping the shutter, orientation, target, radius and axial limits fixed. This alternative is a sensitivity check on the definition.

## First shutter contact

| Measurement | Standard wording | Explicit marker goal |
| --- | ---: | ---: |
| Independent discoveries | 8 | 8 |
| Native pass | 300/800 | 800/800 |
| Full optical frame | 800/800 | 800/800 |
| Full logo on cropped display | 698/800 | 800/800 |
| Within radial tolerance | 800/800 | 800/800 |
| Outside axial limit only | 157/800 | 0/800 |
| Outside axial and direction limits | 343/800 | 0/800 |
| Alternative body-origin check | 457/800 | 51/800 |

Measuring a different point on the camera would reverse the ordering of the two descriptions. First-contact counts would change from 300 versus 800 to 457 versus 51 out of 800 each. Official scores remain unchanged. Of the 157 standard-description misses recovered by the alternative calculation, only 57 kept the whole logo on the cropped display. Of the 343 that still failed, 341 fit the crop. The body-origin calculation is a poor substitute for verifying the photograph. Applying it at any shutter contact instead yields 458 and 51. That extra case illustrates why the first exposure and eventual alignment are distinct.

## Checks and limits

The audit used all 16 frozen programs with 100 separate starts each. It reconstructed contact and geometry at every recorded action and matched every stored official success flag. A second check replayed the first and last starts per program in the simulator. Viewing-marker displacement matched to an absolute tolerance of one nanometer and the shutter and success flags agreed at every action. The existing optical audit found no hand blockage on 65 sampled rays per first exposure. That screen cannot establish pixel quality or rule out every occlusion. The figure shows program medians. For the eighth explicit program the median body offset is near the boundary, and 51/100 individual offsets meet all alternative conditions.

The randomized test still has eight independent pairs and a two-sided probability of 0.0625. This retrospective geometry check adds no discoveries. Per-program rates and the paired uncertainty analysis appear in the [closed comparison](dex11_marker.md). The 500 failures concern five programs, each of which missed the task on all 100 starts. We cannot infer an independent wording effect from each picture. The result raises a concrete design question for future benchmarks. Should a photography task specify a physical landmark explicitly and also require a valid first display image? A new test would need to define both before discovery, preserve the native score and collect fresh programs.

The audit reconstructed 998,351 steps and repeated 19,966 commands in 32 simulator replays. It used 271.49 CPU seconds and 290 allocated core seconds including verification. The replays add no evaluation starts. Original discovery and testing costs are reported separately. No GPU allocation or additional paid API use. Model usage and cost remain unknown.

[Program medians and counts](../tables/dex11_projection_programs.csv) · [Totals](../tables/dex11_projection_summary.csv) · [Reclassifications](../tables/dex11_projection_switch.csv) · [Cost](../tables/dex11_projection_cost.csv)

Site and body offsets are signed millimeters relative to the goal center. Angle is in degrees. First denotes the official calculation at first press. Proxy denotes the alternative. Clear refers to the sampled hand rays. Photo refers to the crop.
