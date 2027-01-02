# When would persistent adaptation help?

## Shared sensor error across four tasks

On 64 fresh devices across four tasks, a single table touch per episode improved completion with the required hand roles by 18.8 percentage points over the strongest fixed controls and 30.1 points over the same motion without its measurement. Mouse accounted for 39 of 48 extra completions over fixed controls. All 64 calibrated mouse runs exceeded 5 mm of sampled overlap. With the depth screen the pooled advantage fell to 5.9 points. Fresh calibration achieved 64/64 role-qualified completions on each task. No task met the registered condition for testing whether persistent memory improves success. Avoiding repeat probes is a separate efficiency question. [Test and uncertainty](dex11_touch.md)

A controller that corrects motions using live state can still have no memory from one episode to the next. We begin with strong fixed alternatives. The [tongs](dex11_density.md) and [tablet](dex11_tablet.md) studies evaluate those alternatives on new scenes. Neither supplies a persistent-learning result.

## Decision after fixed-control tests

With twice the nominal tongs density, a fixed revision recovered 49 of 50 starts from 0 of 50 for the parent. The gain was 98 percentage points [94, 100]. The informed selector chose the very same program. A separate fixed tablet revision gained 87.5 points [82, 92.5] across two measurement-error conditions without losing nominal success. Neither revision carries state across episodes. For these two stress families a strong fixed strategy already recovers much of the apparent room for adaptation. A density-aware selector limited to the development pool did no better. This does not bound all parameter-aware policies. The tool dropped once after the third closure, and a fixed screen pose model may break down if the object or fixture moves. Continue testing combined and physical interventions before spending on repeated support trials.

Do other persistent shifts justify a memory study? Require meaningful loss, demonstrated recovery, identifiable information through allowed observations, and a gap remaining against a competent fixed baseline. Changing the simulated device after a fixed solution succeeds solely to elicit an adaptation result would make the comparison difficult to interpret.

## Further checks before studying memory

Choosing a mouse controller with true mass gained 2.8 points over the best pooled fixed alternative [−5.6, 11.1]. The heavy setting defeated every attempted carry, even with parameter information.

Holding finger control fixed, the two angle rules each passed 24/36 development trials. A simple blend reached 32/36. The remaining 11.1-point gap to an informed reference fell below the 15-point threshold for investing in memory. Both are development decisions. No evidence of repeated learning follows from a choice made with known parameters. [Carry screen](dex11_mouse.md) · [Angle ambiguity](dex11_watering.md)

## Before testing memory, can a grasp identify a position error?

Both assembly programs completed 4/4 clean insertions. A 3 mm tray localization error left 6/16 and a 6 mm error left 0/16 for each program. The smaller error allowed all 16 pegs to enter the opening. Ten of those insertions per program failed the sustained seating test.

**Development evidence.** The radial clearance is 2.4 mm. We deliberately misregistered the tray measurement relative to the other channels, leaving the physical scene unchanged. Each of four new layouts received all four horizontal directions at each nonzero magnitude. E03 uses a supported tray and E17 lifts it. We checked sustained physical seating within 700 commands and withheld native scoring. The clean trajectory also represents exact cancellation of a fixed sensor offset. These stress levels follow the simulated clearance. We have no evidence they represent the error distribution of a particular camera.

Cheok, Franaszek, Van Wyk and Marvel studied registration error in *Improving Automated Insertion Task in Robotics by Reducing Registration Error* (International Precision Assembly Seminar, 2021). Marvel, Bostelman and Falco surveyed search methods in *Multi-Robot Assembly Strategies and Metrics* (ACM Computing Surveys, 2018). The question here is whether a frozen program can use information in ordinary manipulation before dedicating any extra trials to calibration.

A constant translation cancels in the difference between successive tray readings. It can still change that difference by moving the hand's approach point. With the lifted tray, we tried four linear calibration models using the deliberately imposed development offsets. Average error was 1.96 mm with a simple displacement estimate. Using the observed tray movement and finger configuration reduced that estimate to 0.20 mm. All 36 errors were below 1 mm for this last fit when leaving one full layout out at a time.

These numbers helped select the representation. The interventions covered two axes and only four layouts. We froze the calibration and registered 36 fresh development layouts with new directions. We will compare insertion with uncorrected measurements, the simple displacement estimate, the selected fit and exact correction. This is classical calibration using known development perturbations. No program in this comparison learns across episodes. Can an estimate obtained during the grasp already remove the advantage of carrying information from one trial to the next?

The socket screen used 41,028 commands and 606.6 simulation CPU seconds. The four repeated layouts cannot support precise estimates of reliability. A failed diagnostic export was retained. A corrected calculation clipped rounding errors before converting angles and saved arrays correctly, without rerunning any trial.

[Physical outcomes and layout ranges](../tables/dex11_socket_screen.csv) · [Calibration errors](../tables/dex11_socket_estimates.csv)

## Fixed-control alternative on watering

A fixed watering revision met all 54 physical checks across six development layouts and nine angle combinations per layout. Two alternatives passed 49 and 45. Their trigger pulls succeeded just as often. The difference came from contact depth. [Development comparisons](dex11_watering.md)

## Does a shared height error create a useful calibration problem?

In all eleven tasks the surface height varies across starts. A common vertical registration error can preserve every displacement between visible objects while changing the hand's approach to the surface. We moved the measured heights of every object, fixture and the table together, keeping the underlying scene and robot readings exact. These are custom 5 and 10 mm shifts in both directions. The magnitudes are sensitivity tests. We have no specific hardware calibration measurements.

The development screen pairs five conditions on six starts per task using one prior engineering controller each. We will consider up to four tasks with at least five physical completions on six clean starts and a mean decline of at least 15 percentage points under the shifted measurements. Perfect correction is equivalent to restoring the unmodified inputs. A robust fixed strategy or calibration from one interaction may already suffice. The limited range of table heights could itself support a statistical estimate. We will test such alternatives before attributing a gain to persistent manipulation memory.

## When do hand and object heights have to agree?

On new development scenes a common height error left Hanoi and photography at 24/24 official completions each. Only 8 and 12 trials respectively passed the physical screen. Mouse lost 15 official completions and watering lost six.

The table gives **official / physical** counts, each out of six development layouts. Physical counts require official completion and a task-specific interaction check. We varied every nonrobot pose height together. Each layout contributes to all five columns. This is a coarse screening experiment on one existing engineering program per task, with neither new discoveries nor a benchmark average. At this size 6/6 gives a 95% Wilson interval of 61.0 to 100%. A single lost start changes the rate by nearly 17 points.

| Task | Motor | Clean | −5 mm | +5 mm | −10 mm | +10 mm |
|---|---|---:|---:|---:|---:|---:|
| Water plant | E51 | 6 / 6 | 6 / 6 | 6 / 6 | 6 / 6 | 0 / 0 |
| Fold glasses | E55 | 6 / 6 | 6 / 6 | 6 / 6 | 6 / 6 | 0 / 0 |
| Click mouse | E33 | 6 / 6 | 1 / 0 | 2 / 1 | 6 / 1 | 0 / 0 |
| Pinch tongs | U05 | 6 / 6 | 6 / 6 | 6 / 6 | 6 / 6 | 6 / 6 |
| Pick bucket | E53 | 6 / 6 | 6 / 6 | 6 / 6 | 6 / 6 | 6 / 6 |
| Hammer nail | E12 | 6 / 0 | 6 / 0 | 6 / 0 | 6 / 0 | 6 / 0 |
| Microwave cook | E57 | 6 / 6 | 6 / 6 | 6 / 6 | 6 / 6 | 6 / 6 |
| Unlock ipad | E14 | 6 / 0 | 6 / 0 | 6 / 0 | 0 / 0 | 0 / 0 |
| Hanoi | E23 | 6 / 6 | 6 / 6 | 6 / 2 | 6 / 0 | 6 / 0 |
| Assembly | E17 | 6 / 6 | 6 / 6 | 6 / 6 | 6 / 6 | 6 / 6 |
| Photograph | E59 | 6 / 6 | 6 / 6 | 6 / 0 | 6 / 6 | 6 / 0 |

The prespecified screen selected mouse, Hanoi, photography and watering by mean physical decline. Watering and glasses tied, so the lower maximum contact depth determined the fourth slot. Hammer results use a provisional command-frequency check that can miss strikes. The historical tablet controller used the stand and missed the holding condition even without error. These rows cannot diagnose lost hand roles from a clean success. Four tasks retained all physical completions across the tested shifts. No individual device was observed repeatedly.

### Can the initial packet alone reveal the error?

We constructed pairs of plausible scenes with a **20 mm** difference in true surface height. The lower scene received +10 mm measurement error and its higher counterpart −10 mm. We used the same random draws except for table height and translated object placements with the surface. We varied height within the supported range. These are custom controls, without official task scoring.

At reset the largest difference in any permitted scalar after quaternion sign alignment was below 3 × 10⁻¹⁶ across 88 pairs, eight per task. Only 60/88 agreed exactly on every scalar comparison. We issued the same admissible resting command for 25 actions, with no deliberate probing. Robot measurements remained identical. Four pairs developed differences above 10⁻⁶ in other channels, one for tongs, one for Hanoi and two for assembly. The maximum was 0.000344 in the packet's native units. This suggests that tiny numerical differences can grow during passive contact. We cannot claim that every quiet history is indistinguishable.

### A strong alternative explanation for a memory gain

Suppose a sensor has a stable, uniform bias of width D = 20 mm, the true height varies independently over H = 50 mm, and the observation is the sum. A reading restricts the range of possible biases. After n different starts the remaining posterior is uniform on the intersection of these intervals and the original range. Two candidate biases separated by x survive the same observation with conditional probability 1 − x/H. Integrating over possible pairs gives the expected absolute error of the posterior midpoint in mm.

$$
\operatorname{MAE}(n) = \frac{1}{2D} \int_0^D (D-x)(1-x/H)^n\,dx.
$$

Before seeing any height the error is 5.00 mm. The query start alone reduces it to 4.33 mm. With ten support starts and the query, the error falls to 1.68 mm. These are analytical predictions about a passive sensor under an explicit distribution. They do not measure task success. We must compare a program that acts on the object with this simple source of information and with an in-episode probe. Can touching the table briefly recover the missing height with enough time left for manipulation? Should a costly dedicated calibration be repeated on every episode?

The height screen used 330 development episodes, 168,664 commands and 1,810.6 simulation CPU seconds plus 5.8 seconds to check the physical outcomes. The controlled scene comparison added 176 episodes, 4,400 commands and 66.4 CPU seconds. These reuse existing motor programs or simple rest commands.

[Screen and Wilson intervals](../tables/dex11_height_screen.csv) · [Paired state checks](../tables/dex11_height_identity.csv) · [Analytical prior benchmark](../tables/dex11_height_prior.csv)

### Can the robot measure the table itself?

The first hand motion missed the surface in all 16 endpoint trials. The wrist was still 14 mm above its commanded height at the last reading in one example. After increasing the available travel and changing the finger posture, the probe touched in 16/16 new trials. At the first detectable flexion the physical contact had begun one or two samples earlier. We used the observed posture and known geometry to estimate the height, including a small correction fitted in development. The peak sampled overlap was 1.91 mm or less.

We froze this **classical calibration** for 32 further development trials at four intermediate offsets on two new layouts for each of the four tasks. The controller received robot and scene observations without contact measurements or feedback from the evaluator. Contact occurred on all 32. The reconstructed height estimate had mean absolute error **0.201 mm** and maximum **0.431 mm**. The peak sampled overlap was 1.95 mm or less. The recorded overlaps are geometric estimates at 50 Hz. They cannot rule out transient forces or damage. Only eight layouts underlie these 32 measurements.

The first 64 calibration probes used 12,848 commands and 207.6 worker CPU seconds, excluding wrapper and audit overhead. [All three development stages](../tables/dex11_height_probe.csv)

The probe consumes 239 commands, or 4.78 seconds. We are checking whether it leaves time for the actual task. The 84-trial development comparison includes repeated motion with the estimate discarded and with the exact state restored after probing. These comparisons can separate an inaccurate estimate from the cost of the motion itself. A successful calibration on a single start could reduce the incremental value of persistent memory.

## Can a fresh measurement replace stored calibration?

A correction estimated from a single tray grasp restored 128/128 supported insertions at nominal mass and 127/128 with randomized mass. Simple displacement correction yielded 81/128 and 76/128. No memory passed between trials. [Insertion study](dex11_calibration.md)

A separate development test used finger motion to measure table height before four tasks. It costs 239 commands, or 4.78 seconds, inside each official horizon. On the first mouse integration test nine episodes produced illegal handoff commands. We retained all nine failures. A bounded revision passed four of four new active tests, versus one of four with the same motion but no correction.

On 12 additional validation cases across mouse, Hanoi, photography and watering, the probe completed 12/12 with assigned roles versus 6/12 for the matched sham and 12/12 for exact post-probe readings. Every mouse probe still exceeded 5 mm of sampled hand overlap. Across development we charged 95,520 commands against the 120,000 ceiling. These are engineering checks. [Aggregates including failures](../tables/dex11_height_validation.csv)

A separate 64-device test has seven methods per task and 1,792 paired executions. Unknown vertical errors span ±10 mm and are shared across the four tasks. The primary comparisons require gains over the sham and the strongest population fixed alternative per task, with whole-device resampling and two-comparison adjustment. A persistent transfer test requires at least 80% role-qualified competence with exact inputs and ten points of room above both fresh and fixed calibration. No memory claim follows from changing an estimate.
