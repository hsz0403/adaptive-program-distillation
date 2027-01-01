# Contact depth during a sustained spray

Watering kept 100/100 official successes with both programs. The revision reduced mean peak hand overlap by 1.55 mm at a cost of 18.94 commands on nominal starts. Can a controller maintain a held, aimed trigger pull with shallower contact? We set a threshold of at least 50 points improvement on the combined check with at most five points loss in official success. We inherited the first-pass program, revised it with separate development trajectories including pose errors, then froze the selection. The revised result is engineering with exposure to sensor noise.

## Results on fresh matched starts

The two programs saw 100 shared initial scenes under nominal physics and the corresponding official dynamics condition. We required official success and at least 25 consecutive readings with trigger angle above 0.34 radians. The forward ray had to pass within 105 mm of the target and at least two finger groups had to hold the tool throughout the measured pull. We checked for hand contact with the trigger during the pull, no hand contact with the plant and at most 5 mm of peak hand overlap in the entire trial.

| Outcome | Inherited E52 | Revised E51 | Paired effect with 95% interval |
|---|---:|---:|---:|
| Nominal official | 100/100 | 100/100 | 0 points [0, 0] |
| Nominal combined | 0/100 | 100/100 | +100 points [100, 100] |
| Mean peak overlap | 5.511 mm | 3.957 mm | −1.554 [−1.565, −1.544] mm |
| Mean commands | 235.52 | 254.46 | +18.94 [18.80, 19.07] |
| Random dynamics official | 100/100 | 100/100 | 0 points [0, 0] |
| Random dynamics combined | 0/100 | 100/100 | +100 points [100, 100] |
| Mean peak overlap | 5.782 mm | 4.104 mm | −1.678 [−1.710, −1.647] mm |
| Mean commands | 239.48 | 255.38 | +15.90 [15.54, 16.26] |

Every pair had a smaller peak and a longer episode. The 5 mm screen alone accounted for all differences on the combined event. Both controllers passed all the other physical checks every time. The 10,000 paired resamples have zero dispersion for constant binary differences. Marginal Wilson intervals are 96.3–100% for 100/100 and 0–3.7% for 0/100. These quantify start variability for fixed programs.

## Checking missed contacts between observations

On the first 20 nominal pairs we replayed identical actions at 500 Hz, checking sensor and native outputs against the original 50 Hz records. Peak depths ranged from 3.91 to 4.08 mm for the revision and 5.48 to 5.59 mm for the parent. No classifications changed. All four digit groups stayed in contact and the forward ray remained inside the tolerance on every sampled pull. No resolved fluid flow or hardware safety test is available. Even a large change in a thresholded statistic can reflect a small movement across a cutoff.

Watering used nine distinct programs across 18 development batches, 424 episodes, 107,681 commands and 1,000.9 CPU seconds. The physics check used 9,801 replay commands and 76.7 CPU seconds. The parent (E09) used 19 distinct files in 40 submissions, 244 development episodes, 62,401 commands and 590.4 worker CPU seconds. No additional paid API or GPU was used. Model tokens and inference cost are unknown. An open question is whether robustness comes from ongoing sensing, initial pose estimation or a narrow orientation distribution. Separate yaw and sensor perturbation controls address this.

[Paired table](../tables/dex11_watering.csv) · [Physics-rate diagnostics](../tables/dex11_watering_physics.csv)
