# When an accurate reading comes too late

January 2, 2027 · RQ2 and RQ3 · Exploratory RGB deployment

A second RGB image reduced median mouse click-point error from 18.54 to 1.65 mm in the nine layouts that reached it. All 12 layouts produced physical clicks in both conditions. Adding a late-click and contact screen left 0/12 passes with one image and 1/12 with two. At 500 Hz, 11 of the 12 image-guided pushes had already exceeded 5 mm of hand overlap before the second reading. Even an exact mouse pose at that time produced only 1/12 late clicks within the limit.

![Localization error and late click outcomes across four paired conditions](../figures/dex11_mouse_vision.png)

## What the program could see

A monitor hides much of the mouse at reset. A fixed calibrated ego camera can see its purple pad. The program uses nominal pad geometry and the benchmark's 250 mm relative spacing to infer an initial location. The mouse heading is unknown and taken as nominal. The robot continues to receive wrist and finger measurements at 50 Hz. Neither visual branch receives object labels, camera metadata, depth, contacts, reward or model inference. These constraints separate visual program execution from the full-state comparator. A separate exact correction uses privileged state at one specified time.

The controller can slide the mouse. A verified click requires movement exceeding 20 mm and a new left button press on the pad with hand contact and table support. This does not establish a lift or carry. A stricter outcome requires that the first such event occurs after the observation opportunity at action 460, with no earlier off-pad left press, no right press and at most 5 mm sampled hand overlap. Contact depth is a numerical diagnostic. Click timing alone cannot identify intent.

## From a saved image to a live test

On the first 12 layouts the single-image, privileged correction and full-state arms each achieved 12 verified clicks. With the no-extra-click and 50 Hz contact screen, 1, 2 and 6 qualified respectively. Two visual trials ended before action 460. Of ten available diagnostic images, assuming placement at pad center gave click-point error within 10 mm on zero. Locating the visible component center gave four, and fitting known button geometry gave ten. Neither image nor fit was available to the original single-image motor at that time. Counting missing frames gives 10/12 opportunities for the best estimator.

We froze the two-image revision and used 12 different paired layouts. Each arm used the same motor and native scoring. Visual arms shared identical reset pixels and commands before the correction. If the trial ended early, no second reading was taken.

| Input | Official | Physical click | First click late | Late and within limits | Wilson 95% for last column |
|---|---:|---:|---:|---:|---:|
| One RGB image | 12/12 | 12/12 | 9/12 | 0/12 | 0–24.2% |
| Up to two images | 12/12 | 12/12 | 9/12 | 1/12 | 1.5–35.4% |
| RGB plus one exact correction | 12/12 | 12/12 | 9/12 | 1/12 | 1.5–35.4% |
| Full state | 12/12 | 12/12 | 12/12 | 4/12 | 13.8–60.9% |

Two images won one paired comparison against one image, with 11 ties and no losses on the strict endpoint. An exact two-sided sign test on that single discordance gives p = 1. A strong benefit in task completion is unestablished. The observed error reduction is conditional on reaching the sensing opportunity.

## The first contact constrains what sensing can fix

At 500 Hz, 11 of the 12 image-guided pushes had already exceeded 5 mm of hand overlap before the second reading. Even an exact mouse pose at that time produced only 1/12 late clicks within the limit. An independent check replayed the native motion and verified all saved states and success flags. In the second panel, the 11 early violations had peak contact against the mouse body. Only one single-image trial first exceeded the limit later, on a button. On the first panel, full state had six sampled breaches but seven at physics resolution. The original rates stay unchanged. A type mismatch initially stopped the verifier for the privileged diagnostic. We kept the originals and corrected the verifier's conversion of stored pose numbers. All 36 first-panel paths subsequently passed replay.

These are development results from a fixed camera, a known relative layout and one inherited Heuristic Learning (HL) controller. Three runs ended before the second image opportunity and count in all performance rates. A fixed early approach or unreliable contact regulation could explain these problems. Test whether changing push mechanics helps before investing in better late images. Would an earlier measurement help if even the continuously informed control often exceeds the overlap threshold? How much does the result depend on the fixed pad relationship?

Two separate 12-layout development panels used 84 simulated trials. Geometry fitting reused the first panel. The audit replayed all 84 paths at physics resolution. These stages consumed 1,571.97 settled CPU seconds across 1,697 allocated core seconds, including six unsuccessful verifier allocations. The two-image condition received 21 images across 12 starts. Computing resources and the earlier motor development are distinct costs. No GPU or additional paid API was used. Model usage and monetary cost remain unknown.

[Performance and intervals](../tables/dex11_mouse_clicks.csv) · [Paired counts](../tables/dex11_mouse_compares.csv) · [Localization](../tables/dex11_mouse_imaging.csv) · [Contacts](../tables/dex11_mouse_substeps.csv) · [Sensor and motor costs](../tables/dex11_mouse_pixels.csv) · [Compute](../tables/dex11_mouse_visual_usage.csv)
