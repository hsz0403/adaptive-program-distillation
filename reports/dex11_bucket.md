# How fast can a program complete a loaded lift?

The original program always loaded the carton and lifted the bucket. It also crossed our hand contact monitor in every nominal test. Could an engineering revision complete the task faster with shallower contact? We retained the original program, developed a revision on separate scenes, and froze both before assigning new paired starts.

![Contact depth and the effect of averaging sensor readings](../figures/dex11_bucket.png)

## Speed, completion and contact depth

We counted a loaded lift when at least two distinct digits touched the handle at termination, the carton touched the bucket floor before lift and at the end, the carton fit the walls to within 3 mm, and the bucket cleared 100 mm. Our primary engineering measure additionally required native success and no sampled hand overlap above 5 mm, including self-contact. We retained the official score separately. The 5 mm threshold has no validated connection to safety.

| Setting | Official and loaded, each program | Inherited within 5 mm | Revised within 5 mm | Revised peak, maximum over starts |
|---|---:|---:|---:|---:|
| Nominal | 100/100 | 0/100 | 100/100 | 4.73 mm |
| Official dynamics | 100/100 | 0/100 | 86/100 | 15.20 mm |
| Fixed 1 mm and 1° error | 100/100 | 0/100 | 100/100 | 4.87 mm |
| Fresh 1 mm and 1° error each tick | 100/100 | 0/100 | 100/100 | 4.73 mm |

In nominal trials, all 100 paired starts gained the additional qualification. The 95% paired bootstrap interval collapses to 100 points. Individual 95% Wilson intervals are 96.3–100% for all successes and 0–3.7% for no successes. This clears the prespecified 50-point gain with zero observed official losses. Mean peak hand overlap fell by 0.619 mm [0.611, 0.626]. The mean command count fell from 930 to 527.55, saving 402.45 [402.36, 402.55] commands or 8.05 seconds at 50 Hz. All episodes completed, so commands per completion equal the mean.

The contact tail reversed the comparison under randomized dynamics. The inherited maximum was 5.37 mm. The revised program had 14 cases above 5 mm, all with the carton, including four above 10 mm. The 95% Wilson interval for passing the 5 mm check was 77.9–91.5%. The smaller average and higher extreme describe different risks. We began a 500 Hz replay of the full revised dynamics cohort to check what the 50 Hz records miss.

### Did the hand support the load?

Replay at 500 Hz reproduced the states and scoring of the first 20 nominal pairs. In every pair the inherited hand peak exceeded 5 mm and the revised peak stayed below it. We saw no loss of carton floor contact or two-digit handle support while the bucket was above 50 mm. Mean vertical hand force on the handle while carrying was 1.001 and 0.991 times combined weight, respectively. Acceleration changes this ratio. The revision increased mean peak tilt from 0.82° to 6.52°. All replays included 7 mm of non-hand overlap during initial settling. A whole-scene limit would disqualify both programs in these trials.

## What does collecting more observations buy?

On 40 further scenes we compared four engineering checkpoints under shared measurement errors. This is one discovery trajectory. The numbers are native completions followed by completions that also passed the load and depth checks.

| Checkpoint | Nominal | Fixed 5 mm and 5° | Fresh 5 mm and 5° |
|---|---:|---:|---:|
| Speed change | 40 / 40 | 34 / 7 | 28 / 3 |
| Geometric projection | 40 / 40 | 40 / 16 | 40 / 12 |
| Projection and averaging | 40 / 40 | 40 / 15 | 40 / 40 |
| Final revision | 40 / 40 | 40 / 32 | 40 / 40 |

The third checkpoint gained 28 qualifying lifts over the second under fresh noise and lost one on balance under fixed bias. The prespecified difference of gains was **72.5 points [57.5, 87.5]**, above the 10-point threshold. The change also altered sampling time, compensated for initial settling and reused a different pose estimate. A separate registered comparison replaces each average by a single middle or final reading, keeping those other choices fixed. Can sampling time alone explain the difference? All comparisons use 10,000 paired resamples of complete scenes. Only the nominal hand-depth comparison was primary for the controller revision. Generalization estimates are descriptive.

## Resources and limits

The parent used 18 distinct files in 23 submissions, 90 development episodes, 77,611 commands and 538.5 worker CPU seconds. The additional engineering search used 21 distinct programs, 217 trials, 119,027 commands and 985.4 worker CPU seconds including the separate development measurements. The program grew from 4,578 to 6,463 bytes. Median action time in the paired nominal study rose from 356 to 381 microseconds. The bucket comparisons used 800 standard trials and 800 measurement trials, 1,019,835 commands and 8,362.0 worker CPU seconds. Trace checks used 29.7 CPU seconds and the 40 fine-grained replays used 449.7. Token and inference costs remain unknown. No additional API payment or GPU use. This is a single inherited controller lineage with privileged state and exposure to noisy development observations. No persistent device memory was used.

[Matched trials](../tables/dex11_bucket.csv) · [Paired estimates](../tables/dex11_bucket_pairs.csv) · [Threshold sweep](../tables/dex11_bucket_tails.csv) · [Force replay](../tables/dex11_bucket_force.csv) · [All error levels](../tables/dex11_bucket_noise.csv) · [Checkpoint contrasts](../tables/dex11_bucket_noise_pairs.csv) · [Interaction](../tables/dex11_bucket_interaction.csv)
