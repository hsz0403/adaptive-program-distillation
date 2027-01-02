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

## Is the tool rotated, or is the angle reading wrong?

Two watering programs each scored 192/288. One failed every time the sprayer was turned −10°. The other failed every time the sensor added +10°. A single average concealed both failure boundaries.

![Native and physically qualified completions in the two nine-cell grids](../figures/dex11_yaw_tradeoff.png)

We compared two previously frozen programs from the same development trajectory. The first assumes the usual starting orientation. The second retains the measured yaw. They also differ in finger pressure control. We predicted that assuming the usual angle would help when the sensor was biased and hurt when the object itself had turned. These are custom stress tests of a level, stable sprayer, with native scoring. A 10° error is deliberately large.

On 32 new randomized layouts, we crossed three real starting rotations with three fixed angular errors on the sprayer measurement alone. The two programs saw the same layouts and intervention grid. We checked the applied rotations, the positions, the measurements passed to each controller, action validity and individual contact histories. We counted all nine settings at both programs. No errors interrupted these runs. Each cell contains 32 independent layouts. The 18 cells are paired.

### A prespecified contrast

For each layout we took the first program's success minus the second's, then compared that gap under a sensor error alone and an equal real turn alone. We averaged the two signs. With the sensor error alone the first program gained 50 points. With the physical rotation alone it lost 50 points. The difference of these differences was **+100 percentage points**, above our 30-point threshold. Every layout had that same contrast, so resampling 10,000 whole layouts gave [100, 100]. This collapse reflects the observed sample and the fixed programs. It cannot establish zero uncertainty on new programs.

We also checked that the trigger stayed past the pull threshold for at least 25 commands, with at least two digits holding the tool, trigger contact, forward aim within 105 mm and no hand touching the plant. All 384 official completions across both programs passed. The failures never reached the pull threshold. Requiring at most 5 mm sampled hand overlap reduced the two totals to 141 and 175 out of 288. On that stricter outcome the same contrast was +126.6 points [118.8, 135.9]. A difference of two gaps can span 200 points in either direction. This overlap monitor has no validated safety interpretation.

### How long were the two scenes indistinguishable?

Initial inputs matched within numerical tolerance for the equal-reading comparison. We also tested real turns cancelled by an equal opposite angular error against the unaltered scene. Across these 256 paired prefixes, actions first differed at zero-based command index 2 using a component threshold of 10⁻⁸. Proprioception diverged at indices 3–6. The differences were small. Through the command initiating first contact, the largest position-command difference was 0.00341 mm or less. The largest difference in measured sprayer center was below 0.00281 mm. First sampled hand contact occurred at indices 49–72. A 0.1 mm or 0.001 rad difference in the measured sprayer pose first appeared at 51–76, after first contact in every comparison.

Later measurements can help distinguish scenes that match at reset. Tiny early differences also make it important to rule out reliance on simulator precision. A follow-up development study keeps pressure control identical, compares intermediate angle estimates and checks whether any advantage remains for an informed choice before allocating a memory experiment.

The watering experiment used 576 trials, 289,053 commands and 2,382.9 measured worker CPU seconds. The trajectory checks used another 6.9 CPU seconds. No runtime model calls. The underlying programs are already counted in discovery costs. [All cell counts and Wilson intervals](../tables/dex11_yaw_errors.csv) · [Paired contrasts](../tables/dex11_yaw_differences.csv) · [Matched timing checks](../tables/dex11_yaw_timing.csv)

## Can one fixed motor handle both sources of uncertainty?

Holding finger control fixed, the two angle rules each passed 24/36 development trials. A simple blend reached 32/36. The remaining 11.1-point gap to an informed reference fell below the 15-point threshold for investing in memory.

We held the revised motor, finger pressure and timing fixed on four additional development layouts. All five variants saw the same nine combinations of turn and error on each layout. We used the physical pull, aim and 5 mm hand limit above within 400 commands. No official feedback was used. Every complete physical pull passed the contact limit. All other attempts reached the time limit.

| Angle at startup | Qualified starts | Per layout |
|---|---:|---:|
| Usual angle | 24/36 | 6/9 |
| Observed angle | 24/36 | 6/9 |
| Midpoint | 32/36 | 8/9 |
| Midpoint minus 3° | 32/36 | 8/9 |
| Midpoint plus 3° | 24/36 | 6/9 |

The informed reference reuses the 12 measured-angle cases without bias, all qualified. It represents perfect orientation correction across the grid and adds no independent trials. All four layouts gave the same aggregate changes. A bootstrap over four replicated layouts collapses, so we show the layout-level counts. This small study guides engineering without estimating performance on new continuous errors.

The midpoint failed when a −10° turn was hidden by a +10° sensor error. With the same apparent angle at reset, first contact occurred near command 49 on all four failed trials and at or after 68 in the two successful configurations. In the failed cases the thumb struck the tool body early. Trigger travel remained below 0.1 rad. The sprayer moved off its starting point, so a lift alone would have missed the failure. This timing difference suggests a possible corrective signal. It does not prove that a policy uses the signal.

We are checking if a different fixed approach handles the full ambiguous interval before testing persistent adaptation. The fixed-angle comparison added 52,130 development commands and 531.1 worker CPU seconds, plus 3.0 for trajectory checks. [Development counts](../tables/dex11_fixed_yaw_screen.csv)

## A thumb inside the table

The third independent watering controller scored 100/100 but placed the center of its simulated thumb tip below the tabletop on all 100 layouts. We retain its score and flag the motion as physically questionable.

This was a retrospective check prompted by unusually deep contact in an otherwise successful discovery. The same controller scored 97/100 with official dynamics, with 95% Wilson limits of 91.5–99.0%. Successful pulls were aimed in both settings. In every nominal and dynamics episode the largest overlap involved the distal thumb capsule and the table. We therefore cannot use the high score as evidence of physically credible manipulation by this program.

| Program | Nominal task success | Also qualifies at 5 mm | Mean of peak hand overlap | Deepest contact |
|---|---:|---:|---:|---|
| Short discovery 1 | 100/100 | 0/100 | 5.51 mm | Tool |
| Short discovery 2 | 100/100 | 0/100 | 6.80 mm | Tool |
| Short discovery 3 | 100/100 | 0/100 | 26.94 mm | Table |
| Earlier engineering revision | 100/100 | 100/100 | 3.96 mm | Tool |

Each program has a separate bank. The table describes outcomes across controllers and cannot identify the causal effect of engineering. The pointwise Wilson limits at these extremes are 96.3–100% and 0–3.7%.

**Independent geometry check.** We reconstructed the collision capsule from measured wrist and joint positions and the nominal chain of rigid transforms. Its radius is 12 mm. On all 100 nominal scenes its center descended below the surface for 119–121 samples, about 2.4 s. The entire capsule never went below the surface. The time over 5 mm from that reconstruction matched the logged count on every scene. In the first 20 exact replays at 500 Hz, the hand exceeded the 5 mm threshold for 2.868–2.884 s.

**Why did two depth measurements disagree?** On five layouts some logged depths differed from the deepest geometric intersection by as much as 15.58 mm. We replayed these and the first three starts with a separate geometry check. The measured-joint reconstruction agreed with the simulator's capsule transform to within 0.0001 mm at command boundaries. In all 1,545 discrepant physics samples the simulator reported one contact and its depth matched the other capsule endpoint within 0.01 mm. Maximum analytic depth across these replays was 28.82 mm. Counting logged contacts alone can understate geometric overlap. These eight selected replays are diagnostic.

We have registered a pair-specific contact stiffness test with an unchanged-settings control. It will ask whether reducing overlap hurts completion. We have no evidence yet that this program needs the overlap. No hardware safety claim follows from the contact model.

The third watering discovery used 15 distinct files in 26 submissions, 131 development episodes, 73,816 commands and 642.2 worker CPU seconds. Its 200 nominal and dynamics tests used 116,864 commands and 1,002.8 CPU seconds. The contact audits reused 800 records and ran 28 replays with 15,979 commands. Analysis and replay used 197.4 CPU seconds. [Depth and completion by program](../tables/dex11_sprayer_contact.csv) · [Independent geometry and replay checks](../tables/dex11_thumb_geometry.csv)

## Does a single robust choice suffice?

A fixed watering revision met all 54 physical checks across six development layouts and nine angle combinations per layout. Two alternatives passed 49 and 45. Their trigger pulls succeeded just as often. The difference came from contact depth.

Four previous development failures clustered at one ambiguous starting angle. We tested five versions on two more layouts where actual rotations and sensor errors cancel. On another six layouts we compared two fixed corrections with a third that became smaller as the range of possible real angles narrowed. All used the same motor. We withheld official flags. The winning version had a maximum sampled overlap of 4.93 mm, only 0.07 mm below the screen, so the choice could reflect the measurement convention.

We have locked a separate test with 160 continuously sampled angle pairs and 64 extreme pairs, using a fresh placement for each. We will compare the revision with the earlier midpoint choice and an accurate-sensor reference. A prespecified subset receives a full-rate peak check. The development gate for studying memory remains closed.

Additional development of the fixed watering motion used 49,027 commands in 192 trials, with 514.5 simulation CPU seconds. The combined development budget used 101,157 of 200,000 commands. [All versions including failures](../tables/dex11_sprayer_variants.csv)
