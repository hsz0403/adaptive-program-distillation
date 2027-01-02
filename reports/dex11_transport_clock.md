# Did both hands keep contact between commands?

Heuristic Learning · RQ1 and RQ2 · January 2, 2027 UTC · Prespecified replay and exploratory collision diagnosis

Every unrotated Hanoi pass in the replay sample survived the finer physical screen, 20/20 per independent discovery. Both hands touched the disk at every measured instant above the posts on all 318 passages.

![Hanoi contact checks and peak overlap on unrotated and rotated boards](../figures/dex11_transport_clock.png)

## Did 50 Hz sampling miss a loss of control?

A disk could spend almost a whole 20 ms between robot commands without hand support. We checked contacts every 2 ms during a replay of the [independent Hanoi evaluation](dex11_puzzle.md). The controllers, original task events and official scores were unchanged. For each of three separately discovered programs we took the first locked base start of each of twenty disk arrangements excluded from discovery. Each start had an unrotated board and two custom rotations. We used all 180 trajectories, including all failures. These custom layouts are separate from the native reset benchmark.

A replay had to match the initial conditions, robot and object observations, terminal events and the original sampled contacts. The original test required official completion and a legal sequence with witnessed coordination. The supplemental screen kept the same rules and added three requirements. At least one hand had to touch throughout each passage over the posts, both hands had to touch for at least 95% of each passage, and no scene contact could exceed 5 mm of overlap. We used the same conservative geometric test of clearance as before. All replays matched and no additional passages were seen between commands.

| Independent search | Original passes | Retained at 500 Hz | Largest unrotated reading | Rotated trials over 5 mm |
|---|---:|---:|---:|---:|
| 1 | 20/20 | 20/20 | 1.51 mm | 39/40 |
| 2 | 20/20 | 20/20 | 1.23 mm | 38/40 |
| 3 | 20/20 | 20/20 | 0.71 mm | 40/40 |

Each unrotated program made 106 verified passages. There were no gaps, including single-sample gaps. All 20 starts passed per program. A descriptive Wilson 95% interval for 20/20 is 83.9 to 100%. The arrangements form a fixed set and repeated measurements do not add independent searches. This subset excludes one original failure on another start. The complete trial totals remain 159, 160 and 160 out of 160.

## What did the faster check change?

After a six-degree rotation in either direction, 117 of 120 trials had a reported contact depth over 5 mm. No rotated trial achieved the official goal. The highest reading, 66.55 mm, also appeared with stationary commands before the hands arrived. The threshold classification itself agreed at both sampling rates in every case. Eighteen rotated trials exceeded 20 mm. On 29 no disk ever cleared the posts. No rotated trial had an original pass, so a conditional retention rate on these trials is undefined.

## Did the hand cause the largest overlap?

After measuring these peaks we selected the worst case for each program and direction. We replayed the corresponding six base starts at all three angles, totaling 18 trajectories. The largest contact in the six selected cases involved a disk and the board three times, a hand and a disk twice, and two disks once. All six had an active contact constraint. Only one of these six peaks occurred exactly at a command sample. These counts describe selected extremes. They do not estimate how often a collision occurs in an arbitrary episode.

The diagnostic initially assigned every pair to the catch-all category. We traced this to a broad set that contained every shape and used the separately recorded identities of the two actual bodies for these counts. We discarded the collapsed sequence of category changes. This labeling error did not affect the 500 Hz distances or the original support and task checks.

The 66.55 mm maximum involved two disks on the fifth physics step. The first disk displacement above 5 mm occurred much later. We tested whether a stationary command would reproduce this reading by pairing the first ten commands with a neutral control for all 180 starts. The first verification job stopped before producing outcomes because it omitted a recorded table field. We loaded that field and used the original cases with no change to the experiment.

Only one of 180 starts exceeded 5 mm in the first 200 ms. The two command conditions produced the same extreme at this start, on exactly one physics sample each. Neither had any hand contact with a disk. The maximum disk movement in the early window was 4.45 mm. No solver warning appeared. The contact had an active constraint with 48.6 N of reported normal force under both commands.

We transformed the two colliding shapes' local bounding boxes into world coordinates. Translating one box by less than 0.004 mm along a world axis would separate their interiors at this instant. This is an upper bound on the minimum translation to separate these two shapes. The reported depth cannot be interpreted as 66.55 mm of minimum geometric penetration. The check concerns one collision pair and does not bound the translation needed to separate a complete articulated object.

## What conclusion survives?

The original counts include the anomalous trial. Even among the other 119 rotated starts, 116 had a reported depth over 5 mm and none achieved the task. Thus this particular transient cannot account for the observed loss of completion. A peak contact distance alone is an inadequate explanation. More generally, contact geometry is insufficient evidence for secure force closure. The remaining question is whether a change of coordinates recovers coordinated completion without increasing questionable contact.

The 180 replays used existing commands, with one start per withheld arrangement and matched board orientations. These observations describe simulated contact geometry, without certifying force balance or real-world safety.

Replaying the 143,968 commands generated 1,439,680 substep observations. The pilot, full replay, verification and diagnostic cost 2,910.629 CPU seconds and 2,960 allocated core seconds. No new search, GPU allocation or separate paid API use. Historical inference cost is unknown. This includes accounting for the failed verifier and repaired replay. The additional neutral comparison used 3,600 commands across 360 short prefixes, with no new test layouts.

[Program and rotation](../tables/dex11_transport_clock_rates.csv) · [Move count](../tables/dex11_transport_clock_length.csv) · [Selected contacts](../tables/dex11_transport_clock_pairs.csv) · [Neutral commands](../tables/dex11_transport_clock_reset.csv) · [Resources](../tables/dex11_transport_clock_cost.csv)
