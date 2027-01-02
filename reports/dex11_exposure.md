# When should a robot pay for a second view?

January 2, 2027 · RQ2 and RQ3 · Development evidence in Heuristic Learning

At the same 40 ms delay, acquiring the second hammer image two control ticks earlier raised physical passes from 1/8 to 5/8. By swing time the median position errors were similar, 3.9 and 4.1 mm. In a different four-layout integration test, a single shared calibration and a fresh post-lift image both gave 4/4 audited photographs. Uncorrected wrist propagation gave 0/4. All twelve of these image-based attempts passed the official score.

![Planning error, subsequent error and strike outcome for a delayed reading](../figures/dex11_exposure_pilots.png)

## A fixed delivery delay

The [earlier 64-layout experiment](dex11_strike_images.md) found that a second hammer image helped under fixed calibration. That visual update took a median 25.5 ms before accounting for image capture or transport. At 50 Hz a controller has 20 ms between actions. We therefore asked whether a technically accurate observation can miss the decision that needs it.

Eight new development layouts shared the same reset RGB image across five conditions. The broker withheld any later image until its assigned delivery. The program propagated measurements using wrist history. No past action could be changed. We verified identical commands before the planning step and identical pixels for both arms exposed at step 102. Native success, a loaded impact and the 5 mm sampled hand overlap screen were all required. Their counts agreed.

| Second image | Exposure | Delivered | Passes | Wilson 95% interval | Median nail travel |
|---|---:|---:|---:|---:|---:|
| None | — | — | 0/8 | 0 to 32.4% | 25.2 mm |
| Immediate | 102 | 102 | 5/8 | 30.6 to 86.3% | 42.4 mm |
| After planning | 102 | 104 | 1/8 | 2.2 to 47.1% | 19.7 mm |
| Two ticks earlier | 100 | 102 | 5/8 | 30.6 to 86.3% | 42.6 mm |
| Five ticks earlier | 97 | 102 | 6/8 | 40.9 to 92.9% | 43.5 mm |

At equal 40 ms latency, the earlier exposure gained four passes and lost none. The median hammer-face error at planning fell from 18.9 to 4.3 mm. By the swing the errors were close, yet the executed strikes differed. A controller may commit to an inaccurate plan that its subsequent feedback cannot fully repair. Acquisition time also changes what is visible. The highest observed count in this small test cannot identify an optimal lead. This simulation controls delivery time. Hardware latency remains unmeasured. The initial image precedes robot motion throughout.

## A fixed grasp correction

The [previous optical check](dex11_lens.md) showed that one exact camera-object update after lift can recover framing. To test whether this is a repeatable settling error, we estimated a single fixed grip transform from two ordinary ego images and wrist measurements on each of eight prior development trajectories. No simulator camera pose entered this fit. A second program instead estimates the individual transform using two images from the current episode. We kept the same motor and nominal visual calibration.

| Input | New ego images per trial | Official | Optical pass | Median rotation error after lift |
|---|---:|---:|---:|---:|
| Continuous privileged state | 0 | 4/4 | 4/4 | 0° |
| Carry without correction | 1 | 4/4 | 0/4 | 17.10° |
| Fixed visual calibration | 1 | 4/4 | 4/4 | 0.74° |
| Per-episode registration | 2 | 4/4 | 4/4 | 1.76° |

These four new layouts were for integration only. All actions and native states were replayed. Optical success additionally required the physical witness, both hand roles, a fresh final shutter and a nonempty target away from the saved crop boundary. The 5 mm overlap check retained all optical passes. The Wilson intervals for 0/4 and 4/4 span 0 to 49.0% and 51.0 to 100%. The latter two visual arms agree on all four outcomes. This gives little precision about small differences. Per-episode registration took a median 43.9 ms.

A simple accounting exercise charges the shared correction all 16 development images. If the alternatives maintained equal performance and had no other differential costs, 16 plus one image per trial would match two per trial at 16 deployments. The second-view design also used development data. This illustration is a sensor count under asymmetric attribution. Performance parity, monetary savings and real-time feasibility remain unresolved.

## Decisions and limits

The camera follow-up was frozen before inspecting the integration outcomes. A separate hammer comparison met the pilot gate for confirmation. Both use 64 fresh paired layouts each, with no additional controller selection. In the hammer test we prioritize matched latency. For photographs the fixed calibration competes directly with a second measurement. Would variation in slip or in grasp geometry reverse the ranking? How much feedback after the decision can rescue an inaccurate plan?

These are small engineering pilots with two inherited Heuristic Learning motors. The evidence concerns sensing and reuse within frozen programs. There is no evidence here of autonomous learning across episodes.

The 40 hammer and 16 camera trials, shared calibration fit and checks used 870.61 CPU seconds and 922 allocated core seconds across 15 allocations. Eligible queue time summed to 325 seconds. The 16 development exposures used to fit the calibration came from the earlier camera studies. Inference costs are unknown. No GPUs or additional paid APIs were used.

[Measurements and costs](../tables/dex11_exposure_pilots.csv) · [Paired wins and losses](../tables/dex11_exposure_pairs.csv) · [Job accounting](../tables/dex11_exposure_costs.csv)

## Independent visual test

A fixed correction estimated from 16 development images gave 64/64 audited passes using just the reset image at deployment. A second image after grasp also gave 64/64. The second view beat uncorrected prediction but showed no advantage over the fixed correction. [Testing a second view](dex11_second_view.md)

## Independent timing study

At the same 40 ms delay, advancing a hammer image by two control steps raised audited strikes from 7/64 to 49/64. The paired gain was 65.6 percentage points, with a 95% interval of 53.1 to 76.6. This is a scheduled measurement for one frozen HL motor in simulation. In 22 of 60 early updates, visual processing alone exceeded one 20 ms control period. The delay experiment does not validate a real-time implementation. [Camera delivery](dex11_arrival.md)
