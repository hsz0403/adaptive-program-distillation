# Which measurements matter after the first frame?

January 2, 2027 UTC · RQ2 · Registered closed-loop study · 11 fixed tasks and 11 frozen programs

With full state the first frozen Heuristic Learning program on each of eleven tasks scored 550/550. Holding object position at reset cost 350 successes. Holding orientation instead cost 200. A material command change occurred in 1,150 sensor interventions. In 600 of those the robot still passed. Of the 550 reference passes, 500 had a physical event witness, 400 met the role check and 232 also fell within the sampled hand-depth screen.

![Successful trials and command changes by measurement group](../figures/dex11_channel_map.png)

## Hypothesis and design

A controller may use state information to change its motion even when those changes rarely decide success. Our earlier replay could reveal a reaction but could not follow the altered physical trajectory. We predicted a loss after removing position updates and tested whether removing orientation updates also has a practical effect.

Fifty independent native randomized starts per task. We paired all conditions within a start and retained the first controlled discovery, including its limitations. All observations were exact at reset. The full reference updated all readings at 50 Hz. Each alternative kept exactly one group at its initial reading, with current robot measurements and other groups still available. The program never saw the intervention label. New closed-loop physics followed every action. Native task rules and horizons were unchanged. All 2,100 runs passed the delivery, initial-state, action and score audit. None had a runtime error.

* X and R cover translation and rotation of the sprayer, glasses, mouse, tongs, bucket, hammer, food, tablet, three disks, peg or camera, respectively.
* A covers scalar articulation and the microwave door pose so that a second door-angle cue cannot leak through. Six applicable tasks.
* F covers remaining support, fixture and target readings. We tested the three tasks with variation in this group in development, including the bucket contents, nail fixture and assembly tray.

## Official success and uncertainty

| Reading held | Live reference | Intervention | Loss in points | Registered paired interval | Conservative simultaneous interval |
| --- | ---: | ---: | ---: | ---: | ---: |
| Position | 550/550 | 200/550 | 63.64 | 63.64 to 63.64 | 40.92 to 68.68 |
| Rotation | 550/550 | 350/550 | 36.36 | 36.36 to 36.36 | 17.43 to 45.20 |
| Articulation | 300/300 | 300/300 | 0 | 0 to 0 | Secondary |
| Fixtures | 150/150 | 150/150 | 0 | 0 to 0 | Secondary |

The primary estimates weight tasks equally. Both met the prespecified five-point criterion with positive lower bounds. The 10,000 paired bootstrap draws resampled whole layouts within tasks. The two primaries use 97.5% intervals with Bonferroni correction. Secondary intervals use 95%. Every official task cell was 0/50 or 50/50. Their respective pointwise 95% Wilson intervals are 0 to 7.1% and 92.9 to 100%. Constant paired outcomes make the bootstrap intervals collapse. They provide no estimate of rare failures on future starts.

As a post hoc sensitivity check, take each probability of losing and gaining a pass separately within each of the 22 primary task contrasts. Apply exact binomial limits with tail area 0.05 divided by 88 across both tails and both event types. Subtract the upper gain bound from the lower loss bound, and conversely for the upper endpoint. Average across tasks. These conservative simultaneous 95% bounds allow dependence between the two contrasts and apply to these fixed programs. They do not include uncertainty over new coding agents or tasks.

## What changed physically?

* Tablet, assembly and photography failed every start under either pose withdrawal. Watering lost every pass only under rotation withdrawal. Glasses, mouse, tongs and hammer lost every pass only under position withdrawal.
* Bucket, microwave and Hanoi kept all official passes under either single withdrawal. The bucket changed its commands on all 50 starts in each pose contrast. Microwave never did. Hanoi lost no points but the physical verifier classified its behavior as indeterminate even with full input.
* A maximum absolute difference above 0.000001 in the action vector appeared on 500 position trials, 450 orientation trials, 150 articulation trials and 50 fixture trials. The first such difference can follow smaller changes on an already altered trajectory. The earliest exact divergence never preceded a changed input.
* Holding orientation in mouse clicking preserved 50/50 official passes. The stricter screen changed from 32 to 29 passes, with nine losses and six gains. The paired 95% interval for the six-point loss was −10 to 20 points. No firm directional conclusion follows.

The task event requires native success and independent evidence for the manipulation, including loaded hammer impact, clean tablet input or physical peg insertion where applicable. The role test adds intended bimanual participation where specified. The depth screen additionally requires sampled hand overlap at most 5 mm. Contact sampling is imperfect and these criteria do not certify safe hardware operation. A failed witness may reflect insufficient evidence. The screen also cannot establish whether a photograph has acceptable composition.

## Scope and next test

This isolates a single measurement group after initialization in each trial. Different discoveries could use different cues, and individual omissions do not identify a minimum joint sensor set. The analysis concerns privileged state in simulation. All observations were initially present. A held rotation can become inconsistent with live translation. Interventions can therefore hurt through inconsistency as well as missing information. The ongoing periodic measurement study preserves a coherent packet and tests several rates. A registered follow-up tests the other two independent discoveries per task on 50 fresh matched layouts. It asks whether the eleven task and channel combinations that lost every pass here predict greater losses in new programs. The test retains the two previously unsuccessful photographic discoveries and flags the resulting floor effect. The key review question is whether an apparent sensor requirement reflects physical necessity, the chosen solution, or the way measurements were removed.

The paired study used 2,100 episodes, 1,438,600 actions, 14,733.59 CPU seconds and 15,136 allocated core seconds. Across 111 allocations, eligible queue time summed to 2,578 seconds, overlapping across workers. No new agent search, paid API calls or GPU allocations. Historical inference costs remain unknown.

[Per-task outcomes and paired intervals](../tables/dex11_channel_effect.csv) · [Mean effects](../tables/dex11_channel_average.csv) · [Motion and outcomes](../tables/dex11_channel_motion.csv) · [First material change histogram in zero-based steps](../tables/dex11_channel_starts.csv) · [Costs](../tables/dex11_channel_cost.csv)

The histogram includes changed trials only. The motion table gives the number without a change at the stated tolerance. The tables store fractions and use native, witness, role and qualified for the nested endpoints.
