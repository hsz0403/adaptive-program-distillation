# The camera body and the point the benchmark scores

A second independent solver used the same short photography goal and a new development bank. Its own check for aiming and pressing passed 30 fresh development starts, yet the frozen program scored zero. We tested whether failure to press or aim explained this discrepancy. Another possibility was a difference between the position the agent controlled and the one the evaluator checks.

## Reconstructing the failure

In 200 failed photographs the camera body was in the scoring volume but its forward viewing point missed the axial boundary by at least 19.3 mm during otherwise qualifying contact. All held-out results remain as originally scored.

| Independent discovery | Native | Randomized dynamics | Median axial position of body at first contact | Median axial position of viewing point |
|---|---:|---:|---:|---:|
| First | 100/100 | 100/100 | −49.9 mm | +70.1 mm |
| Second | 0/100 | 0/100 | −0.7 mm | +121.1 mm |

The positions are signed displacements relative to the goal center on native starts. The allowed axial interval is [−100, +100] mm. Wilson 95% intervals for 0/100 and 100/100 are 0–3.7% and 96.3–100%. Each pair of columns reuses scenes within a program. There are two discoveries, with independent test banks. This is an explanatory analysis conducted after failure.

We reconstructed all 400 episodes from recorded poses and contact identities. The simulator checks the position of a specific viewing point offset from the camera body by 30 mm laterally and 120 mm forward in camera coordinates. When the lens faces the logo this moves the point along the narrow axis of the target volume. We found simultaneous shutter contact, aim within 10° of the specified axis and radial position within 160 mm on **every trial**. The second controller never met the remaining axial test at those instants. Computing the position check at the body origin instead would pass both programs in all trials. That counterfactual is solely diagnostic.

On 100 native trials the second controller placed the full logo inside the geometric frame at first shutter contact every time. A grip audit also found no qualifying left-hand grasp at that moment. The short discovery objective omitted that hand assignment. Good framing does not resolve that separate failure of the intended action. We did not evaluate rendered image quality.

### Independent verification and limitations

Replaying the first three cases from each of the four cells reproduced all shutter flags, viewing point displacements and native success flags. The recorded poses and contacts reproduced the outcome at every sampled step of all 400 trials. A replay checks reproducibility on the same inputs. It adds no discovery attempts.

The post hoc audit of 400 traces included 8,880 replay commands and used 110.4 worker CPU seconds. An initial check halted before replay because the object mask omitted child bodies. We retained the failure, included the whole camera and checked it against the simulator. Development cost for the first program was 9 distinct files in 22 submissions, 143 development episodes, 74,419 commands and 1,080.2 worker CPU seconds. For the second it was 12 distinct files in 18 submissions, 82 development episodes, 79,760 commands and 1,082.1 worker CPU seconds. No additional paid API was used and model usage is unknown.

The strongest follow-up is a prospective engineering repair on fresh starts. A position change may also change the finger contacts and alignment. Would a more explicit task description on its own produce reliable camera handling? The independent instruction study receives no scoring feedback. Keep a supervised repair separate from discovery reliability.

[Position and contact statistics](../tables/dex11_camera_geometry.csv) · [All independent discoveries](../tables/dex11_rediscovery.csv)

## A third independent attempt

The third independent short-goal photography controller scored 0/100 in both nominal and randomized physics. Across three nominal discoveries the individual results are 100, 0 and 0 out of 100. The latest failure involved a sustained shutter contact. A supervised repair of the second controller is in development. All 100 nominal traces showed shutter contact before the episode ended. No trace satisfied the two-hand role check. Early contact alone cannot prove the reason for failure. We will reconstruct the other geometric conditions separately. The pointwise 95% Wilson interval for each 0/100 result is 0–3.7%. Trials are clustered within three discovery trajectories.

The third discovery used 19 distinct files in 23 submissions, 88 development episodes, 80,000 commands and 1,182.5 worker CPU seconds. The planned position repair changes only the viewing reference on the second controller before a separate attempt at two-hand manipulation. Its development uses the earlier diagnostic. Those results belong to the engineering track.
