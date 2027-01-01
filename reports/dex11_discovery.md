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
