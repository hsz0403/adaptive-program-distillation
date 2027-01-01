# What determines the value of a fresh measurement?

With the same two object readings per second, hammering scored 25/25 with the freshest timing band and 1/25 with the oldest. Assembly failed at every tested clock offset. We asked whether a program that performs well under sparse sensing needs an occasional well-timed observation or can tolerate stale inputs throughout its motion.

![Sensitivity to sensing rate and clock offset](../figures/dex11_measurement_timing.png)

## Intervening on the first five selected programs in this study

We retained full-rate robot feedback. All nonrobot readings were held at their initial values or updated together every 100, 25, 5 or 1 commands. We used a new intervention panel of 20 starts per program, previously scored with native observations. The full-rate replay reproduced each reference. We reconstructed the exact bytes delivered to the controller from the saved measurement times and the corresponding physical states. Programs saw no future samples. All 600 episodes finished without action or environment errors.

At 10 Hz, every task retained 20/20 successes. At startup-only, the bucket program changed actions on 20/20 starts but retained all native completions. Microwave commands did not measurably change on any of the 20. Watering scored 14/20 with only initial readings and 13/20 at 0.5 Hz. A slower stream can interrupt an otherwise useful initial estimate. With only 20 starts, standard Wilson limits for these two rates are 48.1–85.5% and 43.3–81.9%. The apparent loss of one success does not establish a penalty.

## Separating clock timing from measurement count

With one 2 Hz clock, hammering scored 20/20. In a second experiment we tested 25 other starts with five clock offsets per start. This balanced the 25 possible phases with five starts each. Every start appeared once in each group defined by the age of the last object reading at the preselected decision near swing preparation. The exact decision time was locked after reviewing the frozen controller and before opening this panel. The same experiment also covered assembly. New interventions on these previously scored starts are exploratory.

The hammering gain between the freshest and oldest readings was **96 percentage points [88, 100]**, above the 50-point threshold. On 24 starts the freshest band won. One tied and none regressed. Every scene had at least one win and one failure across its five offsets. With phases equally weighted, hammer success was 24.8% [21.6, 28.0]. The 10,000 paired resamples use the 25 starts, retaining the five measurements from each. All 25 intact replays per task succeeded. The 125 sparse assembly trials gave no successes, with repeated observations on 25 starts.

Shifting the clock moves more than one reading. In the first hammer panel a separate matched test gave just two updates after initialization. An early update alone yielded 0/20. A reading at the later decision alone yielded 20/20. With both updates the score was 20/20, remaining 20/20 when the later reading was 100 ms older and falling to 0/20 at an extra 200 ms. The policy and underlying dynamics remained fixed. A perfect sample of 20 has a Wilson interval of 83.9–100%, and 0/20 has limits of 0–16.1%. No binary outcome here establishes role compliance or impact quality.

## A mechanism to test in assembly

If the arm is moving while the object pose remains fixed in the controller's input, the apparent grasp can slip even with a rigid physical hold. In a four-scene development probe, matching object motion to the measured carrying wrist restored 4/4 supported insertions from 0/4 with sample-and-hold. The other wrist gave 0/4. Holding the tray measurement alone preserved all four completions. The pilot used only one clock phase. We locked a separate 50-scene, phase-balanced study with position and orientation controls. This is a researcher-designed estimator. Does it still work when both objects move?

Sensing interventions used 900 runs, 693,023 commands and 8,500.1 worker CPU seconds. The two independent signal audits used 8.3 additional CPU seconds. No GPU or additional API payment was used. Model inference usage is unknown. The independent evidence about algorithms comes from one fixed program per task. No comparisons here assume that a fresh solver would choose the same sensing strategy. Secondary intervals are descriptive and unadjusted.

[Task rates and action changes](../tables/dex11_measurement_rate.csv) · [Every phase and age group](../tables/dex11_phase.csv) · [Paired timing effects](../tables/dex11_phase_pairs.csv)
