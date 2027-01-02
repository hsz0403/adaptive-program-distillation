# What changes when an estimator crosses tasks?

Heuristic Learning · RQ2 · January 2, 2027 UTC · Secondary analysis of [the original two-task comparison](dex11_reverse.md)

Three hammer estimators failed when transferred unchanged to assembly. All three reported the last measured peg position on all 48 starts without a new reading at the decision step. Median position error was 109.8 mm. The three assembly estimators had median peg errors of 0.39, 0.49 and 0.57 mm on those starts. On the hammer task only one of them estimated the striking face within 2 mm at the median between readings.

![Median errors in the predicted hammer face and peg at two fixed decisions](../figures/dex11_estimate_audit.png)

## Where the model disagreed with the scene

We reconstructed every delivered packet and the sensor grants on all 1,250 previously evaluated paths. Each task had 50 paired starts. The task-specific motor was fixed and each transferred estimator received allowed object poses at reset and 2 Hz with random phase plus 50 Hz robot measurements. For every estimate we computed the displacement from the last measured position and from where that measurement would be if the object had moved rigidly with its assigned hand. A match means the difference is less than one micrometre. Both comparisons use the program’s own realized trajectory. They cannot reveal the estimator’s internal intent.

We registered these secondary windows after the original scores were available. Step 229 in assembly was the earlier median onset of a command difference. There were 48 starts without a fresh packet there. On these starts the three hammer discoveries matched the last peg position. Their tray positions matched both the static and the rigid alternatives on every such start. The two hypotheses were indistinguishable for the tray at that instant.

The peg result extended to the surrounding period. For each hammer discovery all 5,712 unmeasured steps across steps 110 to 228 and all 3,840 across steps 230 to 309 matched the last peg position. Including the 48 decision samples gives 9,600 correlated observations per program across the same 50 trajectories. These are repeat measurements. The independent discovery count remains three.

## What transferred in the opposite direction?

On hammering the motor planned at step 78. Six of the 50 starts provided a fresh packet exactly then. On the other 44, the first two assembly discoveries each had a median striking-face error of 47.3 mm and produced seven verified strikes. The third reached 1.9 mm and 43 verified strikes. The three direct hammer estimators had median errors of 0.17, 0.14 and 0.36 mm on those same layouts. The classical switch reached 1.4 mm. All four produced 44/44 strikes. The complete table also gives the initial-only, continuous, constant-velocity and rigid controls and the three refined searches. The measured face point combines position and orientation errors.

## Equal scores need not imply equal programs

On hammering the first and second assembly estimates tied the last-reading baseline at 13/50 overall. Their entire action sequences were identical to that baseline on zero and 44 starts respectively. In reverse transfer all three direct hammer estimates tied the zero-insertion baseline, with exactly matching actions on 3, 3 and 50 starts. A different output or action is weak evidence of a useful adjustment. The archive comparison uses exact array equality for identity and a separate numerical tolerance for the first appreciable difference.

## Limits and the next experiment

This audit reuses the original trajectories. A new experiment swaps one object estimate at a time on 64 independent starts to test the explanation. We will compare the original module with independent substitutions of the peg or tray pose from a rigid predictor and a fully rigid control, keeping the motor unchanged. The primary question is whether replacing just the peg estimate restores physical insertion. Another explanation is that the effect depends on the changed action path and both estimated objects. This comparison concerns a module of a previously competent motor. No cross-episode update occurs here.

No new hypothesis test or independent confidence interval is assigned to the archived time samples. The original paired uncertainty remains in the [two-task results](dex11_reverse.md). The first verifier rejected the numerical type of an archived scalar before any score was available. We converted it to the required primitive type and verified the original packet hashes byte for byte. The initial audit failed before scoring. Its five workers used 2.579 CPU seconds and 22 allocated core seconds. Corrected replay used 40.666 CPU seconds and 66 allocated core seconds. No new simulation episodes, GPU use or paid API charge. Historical inference costs remain unknown.

[Task points and subsets](../tables/dex11_estimate_audit_points.csv) · [Position, angle and interval errors](../tables/dex11_estimate_audit_errors.csv) · [Output and action comparisons](../tables/dex11_estimate_audit_ties.csv) · [Failed and corrected replay](../tables/dex11_estimate_audit_compute.csv)
