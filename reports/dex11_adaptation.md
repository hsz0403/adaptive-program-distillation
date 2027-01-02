# When would persistent adaptation help?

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
