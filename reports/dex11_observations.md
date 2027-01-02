# When does a frozen controller need to see the scene again?

## Which measurements matter?

With full state the first frozen Heuristic Learning program on each of eleven tasks scored 550/550. Holding object position at reset cost 350 successes. Holding orientation instead cost 200. A material command change occurred in 1,150 sensor interventions. In 600 of those the robot still passed. Of the 550 reference passes, 500 had a physical event witness, 400 met the role check and 232 also fell within the sampled hand-depth screen. [Decision analysis](dex11_channel.md)

## A smaller set of late measurements

After a shared early peg correction, late position updates yielded 12/12 physical insertions and late orientation updates yielded 1/12. Five timed full readings also yielded 12/12. None of these trials met the two-hand requirement. These are development comparisons on 12 reused assembly layouts under exact, metered object sensing. The controller already knew how to insert the peg. Its observation schedule was designed with that motion in mind. [Matched development tests](dex11_sparse_pose.md)

January 2, 2027. [RQ2 and its competing explanations](dex11_hl.md) · [Sensing study](dex11_world.md) · [Earlier control interventions](dex11_feedback.md)

A second observation after 0.5 seconds raised official success from 178/528 to 225/528. Tablet unlocking gained 48 successes. The other ten tasks together lost one. With unannounced pre-grasp pushes, the microwave controller met the physical criteria in 133/144 trials at both 50 and 10 Hz. Different trials failed. A single extra food reading at either of two fixed times yielded 74 or 54 passes.

![Task-by-task early information and recovery under pushes](../figures/dex11_timing_questions.png)

## Can a common early refresh replace later feedback?

Objects can settle after reset. If that explains the cost of holding the initial scene, one more look before manipulation might restore much of the lost performance. We fixed an absolute gain of 15 percentage points and a positive lower 95% confidence limit as the criterion for a substantial rescue. The primary outcome was official success. Physical interpretation requires the [separate role and contact audit](dex11_replication.md).

We crossed 16 fresh native layouts per task with each of three independent frozen discoveries on each of 11 tasks. The 50 Hz robot stream stayed live. For the rest of the state we supplied the initial measurement alone, added one at 500 ms, supplied all 26 readings through 500 ms, or kept every reading. All 2,112 executions counted. No execution errors were observed. At the recorded resolution no hand touched an external body before the scheduled refresh. The median displacement of the tracked object was 3.4 mm on tablet unlocking and 31.5 mm on hammering. Displacement alone does not determine a reading's value.

| Measurements of external state | Official passes / 528 | Paired contrast | Difference in percentage points, 95% interval |
| --- | ---: | --- | ---: |
| Initial | 178 | Reference | |
| Initial and 500 ms | 225 | Against initial | +8.90 [5.11, 12.88] |
| First 26 | 254 | Against two | +5.49 [1.14, 10.04] |
| Every command | 496 | Against two | +51.33 [42.61, 60.61] |

The two-reading intervention missed the 15-point criterion. It converted 57 failures into successes and 10 successes into failures. Four of 33 programs improved on balance and one worsened. Of 318 full-feedback successes lost with initial readings alone, two readings recovered 57 and the prefix recovered 82. This leaves open whether one well-timed later update could succeed. The crossed bootstrap used 10,000 paired draws of discoveries and layouts independently within each fixed task, with common layouts across programs and equal task weights. Secondary intervals are descriptive. The 528 observations include repeated evaluations of the same programs.

[Counts and delivered measurements](../tables/dex11_settling_tasks.csv) · [Program outcomes and Wilson intervals](../tables/dex11_settling_programs.csv) · [Paired comparisons](../tables/dex11_settling_pairs.csv)

## Can two fixed observations handle a push of unknown timing?

A slower microwave approach previously allowed a late reading to compensate for some pushes. We tested the inherited version with its 48 extra waiting commands inside the native 1,100-command horizon. The only sparse channel was the food pose. The two scheduled corrections also smooth the adjustment, so those contrasts test the complete interventions. Sampling the live controller every fifth command isolates a change in cadence. No policy received the push time, sign or presence.

We drew 72 new layouts. For each, we paired an intact trial and both horizontal signs of a force of twice the food's weight for 60 ms. Onset was uniform over control steps 45–95, 96–115 or 116–135, with 24 layouts per band. This designed mixture tests uncertainty in timing. It does not estimate natural hazard rates. All 1,080 episodes counted. No push overlapped initial hand contact and no execution errors occurred.

| Food observations | Intact passes / 72 | Early / 48 | Middle / 48 | Late / 48 | All pushes / 144 | Official under push / 144 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Every command | 72 | 47 | 48 | 38 | 133 | 138 |
| Every fifth command | 72 | 48 | 48 | 37 | 133 | 135 |
| Initial and step 108 | 72 | 48 | 26 | 0 | 74 | 74 |
| Initial and step 132 | 72 | 20 | 17 | 17 | 54 | 66 |
| Initial only | 72 | 0 | 0 | 0 | 0 | 0 |

A physical pass required official success, the finite doorway sequence, both hand roles and no task overlap deeper than 5 mm at the sampled 50 Hz. Shorter contacts could escape this screen. We averaged the two signs per layout and used 10,000 paired resamples of layouts within bands. Live exceeded the two scheduled corrections by **40.97 points [31.94, 50.00]** and **54.86 [47.92, 61.81]**, respectively. Both met the prespecified 15-point requirement with positive Bonferroni-adjusted 97.5% intervals. The secondary contrast against 10 Hz showed three wins and three losses. Its interval included zero. Equal counts do not establish equivalence or a minimum rate.

Later sampling can miss the opportunity to correct an early displacement. A scheduled observation can also precede the disturbance. Both mechanisms can reduce reliability. A causal request policy must compete with periodic sampling and schedules taken from other trials at comparable cost. This remains an open test. These are within-episode interventions on one motor lineage. They cannot demonstrate persistent adaptation or independent rediscovery.

[Timing and official outcomes](../tables/dex11_pulse_summary.csv) · [Signs, costs and audits](../tables/dex11_pulse_times.csv) · [All prespecified and secondary contrasts](../tables/dex11_pulse_contrasts.csv)

## How often must a frozen program see the world?

At 10 Hz, frozen HL programs retained all 1,000 task events seen at 50 Hz and used 79.9% fewer external packets. Both schedules scored 1,100/1,100 officially. Adding the hand-role and 5 mm overlap checks reduced the 50 Hz count to 453. At 10 Hz only 400 passed. All 53 lost cases came from the mouse task. [Observation budgets across eleven tasks](dex11_frequency_study.md)
