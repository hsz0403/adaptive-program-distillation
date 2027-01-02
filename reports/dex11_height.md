# When did the hammer estimate matter?

Heuristic Learning · January 2, 2027 UTC · RQ2 · Prespecified secondary diagnostic on the [image timing experiment](dex11_arrival.md)

In the hammer study, earlier sensing reduced the estimated height error relative to the nail in 56 of 60 visible layouts at planning. By the swing the count was 31 of 60. The two median height errors were 2.26 and 14.93 mm at planning, then 2.37 and 2.41 mm at the swing. Accurate late estimates coexisted with missed strikes.

![Vertical and lateral errors at the decision, late arrival and swing](../figures/dex11_height.png)

## Why measure intermediate errors?

Both image schedules had the same 40 ms delay. The image captured at tick 100 reached the controller at its planning step, tick 102. An image captured at 102 arrived at 104. Earlier capture improved loaded strikes passing the hand-overlap screen from 7/64 to 49/64. The original paired gain was 65.6 percentage points with a 95% interval of 53.1 to 76.6. A possible explanation is that the earlier image gave a persistently better estimate of where the hammer would land. We checked that prediction on the original trials.

We reproduced the controller's image inputs at their original release times and checked packet hashes. The analyst compared the inferred hammer face position relative to the nail against the corresponding physical displacement. We used the absolute vertical component and the norm in the horizontal plane. We also retained errors in the absolute face and tool position, rotation and commanded wrist tracking. Physical truth was never a sensor input. All five arms lost the same four initial detections. These failures remain in every task score and lack an error measurement.

| Control step | Median absolute height error, early / late | Lower with early image | Median lateral error, early / late | Lower with early image |
|---|---:|---:|---:|---:|
| 102, plan | 2.26 / 14.93 mm | 56/60 | 10.34 / 14.14 mm | 51/60 |
| 104, second delivery | 2.23 / 2.24 mm | 29/60 | 10.91 / 10.62 mm | 14/60 |
| 157, swing | 2.37 / 2.41 mm | 31/60 | 10.22 / 9.46 mm | 16/60 |

At planning the median paired reduction in vertical error was 12.98 mm. Differencing the two marginal medians gives a different quantity. The median lateral reduction was 4.23 mm. A persistent advantage in both components would predict lower errors at the swing as well. In fact the later image gave smaller lateral errors in 44 of 60 cases there. This weakens a simple endpoint-accuracy explanation.

## What stays unresolved?

The reset-only controller scored 12/64. With a second image and no delay the score was 49/64. Capturing at tick 97 and delivering at 102 yielded 51/64. The two delayed arms in the table remain the primary timing comparison. No method was selected using these results.

The estimated trajectories and physical movements both change after the plan. Comparing them cannot isolate height from horizontal position or prove that height caused the difference in success. Paired signs are descriptive. They concern one inherited motor program under a fixed simulated camera. The timing experiment does not validate wall-clock execution on hardware.

This diagnostic replays the original camera trials. It motivates a fresh test of whether recomputing the plan can recover the lost strikes. A separate experiment repeats planning on arrival and includes the identical extra computation without a fresh image. Would an advantage over both controls support a decision deadline, or could the earlier motion already impose an irreversible physical constraint?

Reproducing the serialized measurements on 320 archived trajectories used 324.11 CPU seconds and 338 allocated core seconds. No extra robot steps, model calls at deployment, GPU allocation or new API charge. Discovery inference usage remains unknown.

[All component medians and counts](../tables/dex11_image_error.csv) · [Within-layout changes and signs](../tables/dex11_image_components.csv) · [Additional costs](../tables/dex11_image_components_cost.csv)
