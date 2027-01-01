# How a new manipulation objective changes robustness

In 64 matched starts the mouse carry program scored 63 nominal clicks, 37 with a lighter body and only 3 with a heavier body. The sliding parent scored 64 at each mass. The revised watering program passed 40/40 starts under each of four measurement errors. With accurate sensing and a real −10° turn of the sprayer, it failed all 20 starts.

![Mouse body mass and physical sprayer yaw](../figures/dex11_robustness_limits.png)

The programs use privileged object poses and measured robot state. The airlift and watering revisions each inherit a specific independent discovery. Only the simulator sees true mass. None of the new scenes was used to select programs.

## Carrying a mouse versus sliding it

**Does randomization explain the drop?** The official setting links mass to table height through a shared random draw. We compared that setting with a separate mass stream on 64 new paired starts per program. The correlation between height and the mass multiplier fell from 1 to -0.098. E33 scored 46/64 with the original stream and 39/64 with separate streams. The primary change was **−10.94 percentage points [−28.13, +6.25]**, with 12 gains and 19 regressions. The point estimate missed our 15-point screen. The interval includes a consequential loss. The two streams produced slightly different mean multipliers (0.973 and 1.023). This comparison cannot isolate correlation from changes in the mass sample.

**Can mass alone disrupt the motion?** On those starts we also set the mouse body to 0.75 or 1.25 times its nominal mass, endpoints of the native range. We preserved inertia and other bodies. Nominal mass was 1.056 kg for the body and 1.125 kg for the complete simulated object. These substantial simulated masses limit extrapolation to hardware. Neither endpoint represents a uniform change in material density.

| Body mass | Official E33 | Change from nominal, points | With ordered airlift | Early button motion | Hand overlap above 5 mm |
|---|---:|---:|---:|---:|---:|
| 0.75× | 37 | −40.6 [−53.1, −28.1] | 30 | 29 | 34 |
| 1.00× | 63 | Reference | 63 | 1 | 11 |
| 1.25× | 3 | −93.8 [−98.4, −87.5] | 0 | 64 | 64 |

Counts are out of 64. At the heavy endpoint even the three official successes failed the extra transport objective. The right button moved on 60/64 trials. The [airlift check](dex11_mouse.md) requires 100 mm of supported airborne travel, grip release and a fresh grounded click on the pad. E34, the sliding parent, always completed the official task in all five settings and never met the airlift criterion. A claim of useful calibration for the original click task would have to address this strong fixed baseline. A separate development study asks whether an informed correction can recover the harder carry.

## Distinguishing true tool rotation from a misread orientation

In 20 other fixed positions we reset the upright bottle at its original angle and at signed changes of 5° and 10° around world vertical. The observations were accurate. We also evaluated three earlier variants frozen before the test. The original and two variants that retained information about initial yaw completed all five layouts in every position.

The primary comparison averaged the two signs at 5° within each scene. E51 and the inherited E09 both scored 20/20 at both signs. The difference was zero with no discordant scenes, missing the predicted 20-point loss. At 10°, the secondary difference averaged −50 points. The same signed split occurred on every start. At −10° the revised program never completed a trigger pull. At +10° it kept adequate aim on all 20 starts but only 12 stayed under the hand overlap limit. Both differences have zero empirical resampling width. They omit between-program uncertainty. Each 20/20 rate has Wilson limits of 83.9–100%, and 0/20 has limits of 0–16.1%.

A separate 5° sprayer-only bias left every revised command prefix unchanged. Physically rotating the object and cancelling that rotation at the sensor also produced the nominal measured initial orientation. In that case all 20 action streams diverged from their nominal matches. The median first change was command index 3. All these controls passed. It remains unclear whether the action changes were needed.

### A robust fixed controller under measurement errors

Another 40 starts were shared between programs and perturbations. A bias persisted through the trial. Independent noise was redrawn at each command. Both affect observed object and target poses. Trials without a trigger pull have no aiming error measurement and count as failures.

| Translation and rotation error | E09 | E51 | Official change, points |
|---|---:|---:|---:|
| Persistent 5 mm and 5° | 21/40 | 40/40 | +47.5 [32.5, 62.5] |
| Independent 5 mm and 5° | 19/40 | 40/40 | +52.5 [37.5, 67.5] |
| Persistent 10 mm and 10° | 11/40 | 40/40 | +72.5 [57.5, 85.0] |
| Independent 10 mm and 10° | 12/40 | 40/40 | +70.0 [55.0, 82.5] |

All parental failures in this table lacked a full pull. The revision passed the physical aim and contact check in every cell. A 40/40 rate has 95% Wilson limits of 91.2–100%. The revision had development experience with measurement error. Its calibration uses a regularity of the nominal reset. It retains no device memory between trials.

Does the assumed orientation explain both the sensor robustness and the signed failures? We froze a separate comparison of two variants on 32 other starts. A 3 × 3 experiment crosses real and measured yaw shifts, with matched pairs that initially look identical. The primary contrast tests whether the advantage of assuming nominal orientation is larger with pure sensing error than with genuine rotation. It also checks when the observations become distinguishable.

## Evidence, limitations and costs

All reported differences resample whole starts 10,000 times, retaining both signs and repeated treatments. Intervals are 95%. The two research questions have separate primary contrasts. Secondary intervals are descriptive without multiplicity adjustments. No equivalence claim follows from identical counts. Each program represents one development selection.

The mouse study used 640 trials, 454,015 commands and 3,249.0 worker CPU seconds. The watering study used 1,020 unique trials, 356,754 commands and 2,841.5 worker CPU seconds. Verification used 21.4 additional CPU seconds. Duplicate work during a repair is excluded from unique counts and included in scheduler accounting. A previously disclosed [worker repair](dex11_failure_analysis.md) required 26 verification replays. All matched exactly. There was no change to programs, cases or scoring. The simulated watering task has no model of fluid delivery. No GPU or new API payment was used. Model tokens and inference costs are unknown.

[Mass measurements](../tables/dex11_mass.csv) · [Paired changes](../tables/dex11_mass_pairs.csv) · [All 43 sprayer cells](../tables/dex11_tool_yaw.csv) · [Rotation contrasts](../tables/dex11_tool_pairs.csv) · [Sensing contrasts](../tables/dex11_tool_error_pairs.csv)
