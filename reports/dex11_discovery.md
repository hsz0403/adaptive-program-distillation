# How much of an apparent success is rediscovered?

Can independent coding sessions reproduce both official scores and physical manipulation? The first attempts suggested that an agent could achieve a reliable score without using both hands or avoiding large simulated overlaps. We expected more consistent scores than manipulation strategies.

## Independent short-instruction attempts

Second solvers for Hanoi, hammer and bucket each scored 100/100 on nominal starts and 100/100 under official dynamics. The new Hanoi controller used only the right hand on the disks. All 100 hammer trials had a held strike but failed the 5 mm hand self-contact screen. The 95% Wilson interval at 100/100 is 96.3–100% and at 0/100 is 0–3.7%. These intervals concern starts for a particular controller. Together with [assembly](dex11_assembly.md) and [tablet](dex11_tablet.md), these are five task pairs with two separately generated programs each at 100/100 nominal. This snapshot is ordered by completed verification. It is too early to estimate general rediscovery reliability.

| Task | Attempt 2 | Nominal | Native dynamics | Physical evidence on 100 nominal starts |
|---|---|---:|---:|---|
| Hanoi | E19 | 100 | 100 | Tower complete in 100, left disk contact in 0 |
| Hammer | E25 | 100 | 100 | Tool strike in 100, joint physical check in 0 |
| Bucket | E26 | 100 | 100 | Loaded lift witnessed in 100 |

Each score column uses 100 scenes per task. New measurement checks for assembly E20, hammer E25 and bucket E26 were also 100/100 each for persistent bias and for temporal noise, 1 mm and 1° per measured pose. The tasks are privileged state-based and the disturbance does not corrupt proprioception. We did not combine matched conditions as independent scenes.

## Why the failures matter

In the first Hanoi solution both hands helped move the disks. In this second attempt, the left arm moved but never touched a disk at a sampled command. The right hand contacted both smaller disks on all starts. The final geometry was correct. This is evidence for one-handed manipulation even though the benchmark is bimanual. It motivates the separate complete-instruction study. The short instructions did not assign disks to specific hands.

The second hammer controller reproduced a concerning physical feature. At the physics rate we confirmed downward tool contact, positive normal force and at least two groups holding the tool in all 100 cases. Peak hand self-contact depth ranged from 7.2 to 14.9 mm, mean 8.8 mm. All exceeded the diagnostic 5 mm threshold. The [engineering comparison](dex11_hammer.md) tests whether contact can be improved. Bucket passed the independent loading and lift check on all starts. These checks do not certify hardware safety.

## Protocol, resources and review

Each controlled discovery had up to 3,600 seconds and 80,000 simulator commands, a fresh development bank, no demonstrations, no prior controller and no official success flag. We used isolated conversation contexts and separate working directories with a shared filesystem. Isolation relies partly on compliance. We retained unsuccessful revisions. Each solver selected its program before new test sampling. Differences in hand roles, language and independent contexts limit causal comparisons. Native and diagnostic rates are descriptive, without simultaneous error guarantees. The two discoveries on a task remain two even after hundreds of trials.

* Hanoi used 11 distinct files in 20 submissions, 102 development episodes, 79,444 commands and 1,444.3 worker CPU seconds.
* Hammer used 17 distinct files in 28 submissions, 195 development episodes, 55,957 commands and 560.0 worker CPU seconds.
* Bucket used 12 distinct files in 22 submissions, 122 development episodes, 76,486 commands and 630.7 worker CPU seconds.

These 1,200 additional episodes consumed 589,464 commands and 6,621.6 worker CPU seconds, excluding diagnostic replay. The hammer contact verification added 192.9 CPU seconds. Model tokens and inference costs are unknown. No separately paid APIs were used. [Costs and attempt records](../tables/dex11_discovery_runs.csv) include frozen discoveries still awaiting scoring. The worker measurements in this table cover the standard discovery runner. Extra engineering sweeps, inherited costs and verification are separate.

What changes if instructions explicitly assign the hands? Can ordinary goals induce physically clean strikes without targeted engineering? Use independent contexts under fixed resource limits, report unsuccessful agents, and separate program discovery from replay.

[Episode summaries](../tables/dex11_followup.csv) · [Hand and manipulation checks](../tables/dex11_replication_checks.csv) · [Earlier and later submissions](dex11_scaling.md)

## Second pass across all eleven tasks

A second independent discovery succeeded on all 100 nominal starts for 10 of 11 tasks. Photography fell from 100/100 to 0/100. The second program kept the logo in frame at shutter contact in all 100 trials. All eleven first attempts and ten second attempts reached every reporting threshold from at least one official success through 95% nominal success. This is 21 qualifying programs from 22 sessions across a fixed set of tasks. Mean within-task success on 100 starts each was 100% in pass one and 90.9% in pass two. Under native dynamics the two passes averaged 99.9% and 90.7%. The first tongs program lost one start. In addition to photography, two randomized tongs starts failed with two completed cycles. The second tongs program scored 98/100 for each of two additional 1 mm and 1° measurement conditions. The second watering program scored 100/100 with bias and 91/100 with temporal noise.

The discovery unit is a fresh session. The assigned ceiling was one hour and 80,000 simulator commands per session. Searches could end earlier. Each program was selected before independent draws. The first few short instructions included clarifications about placement, loading or insertion. These are repeat attempts under the same protocol, with wording differences documented in the [instruction study](dex11_wording.md). We did not select the better attempt after evaluation. The chance of a fresh solver succeeding on a new task is poorly identified. Neither treating starts as independent discoveries nor treating this particular benchmark as a random sample of robot tasks would give a credible population interval. Within-program Wilson limits are available in the table.

### Physical checks and task wording

The second microwave program completed the two-hand sequence on all 100 nominal starts. A third short-instruction tablet discovery, reported separately, unlocked 100/100 with and without native dynamics. It again failed the extra two-hand role check in all 100 nominal scenes. These are preliminary observations while the full-instruction comparison continues. In 200 failed photographs the camera body was in the scoring volume but its forward viewing point missed the axial boundary by at least 19.3 mm during otherwise qualifying contact. See the [camera geometry audit](dex11_photography.md). Can a development objective match the public physical goal and disagree with a precise scoring convention?

Across the first two controlled passes, 22 discovery sessions used 1,355,933 development commands and 14,329.2 worker CPU seconds. The 2,600 newly reported follow-up trials used 1,344,512 commands and 14,366.6 CPU seconds. These totals include the 400 matched tablet evaluations. No separately paid model was used. Model charges and token counts remain unknown.

[All 22 programs](../tables/dex11_rediscovery.csv) · [New physical witnesses](../tables/dex11_repeat_witness.csv) · [Follow-up tests](../tables/dex11_followup.csv) · [Discovery cost](../tables/dex11_discovery_runs.csv)

## Three controlled discoveries per task frozen

All 33 primary independent programs are frozen, three per task. Blind scoring and the cross-program physical review are still in progress. Separate experiments cover randomized task wording, transfer of the motion estimate, and robustness to a tray position error. The last of the 33, a hammering program, used 13 distinct files in 35 submissions, 259 development episodes, 66,154 commands and 657.9 worker CPU seconds. A complete discovery means that the policy was submitted and sealed. It does not imply successful evaluation. [Discovery receipts](../tables/dex11_discovery_runs.csv)

## Three complete primary passes

In 33 independent discoveries, all three programs on each of ten tasks reached 100/100 native success. The three photography programs scored 100, 0 and 0. The official mean was 93.94% across 3,300 unseen starts. The 33 frozen controlled programs now have 13,200 verified trials across native, randomized dynamics and two sensor conditions. The task matrix keeps the first selection as its reference. The chart shows all three. [All 33 outcomes and failures](dex11_replication.md)
