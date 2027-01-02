# What did the coding agents infer between observations?

## Estimator discovery costs

Nine estimator searches each had 45 minutes and 52,000 simulator commands. Only two had a valid execution after one minute, four after five minutes and all nine after fifteen. By selection, valid results covered 3,065 to 46,212 commands per search. Of 169,180 charged commands, 4,415 finished after the deadline and another 876 finished after selection but before the deadline. [Resource audit](dex11_availability.md)

January 2, 2027 · RQ1 and RQ2 · Source development and a causal replay check

Three independent HL searches produced frozen assembly estimators. At steps between 2 Hz measurements, the mean peg position errors were 0.313, 0.764 and 0.311 mm on six development trajectories per search. Holding the last pose gave 61.5 to 63.0 mm on those same movements. This is a replay of selected development programs. All 157 recorded development episodes reproduced their estimates exactly with unrequested poses removed. We have no blind estimate of task benefit from these results.

![Same-trajectory comparison of five peg estimators](../figures/dex11_observer_replay.png)

## Why separate estimation from control?

A solution that carries an object with the wrist can make very large errors while the hand is still approaching. It can also complete a task despite those errors. We asked whether an agent given only the assembly interface and development rollouts could find a better estimator. Our hypothesis was that distinguishing phases of motion would reduce errors before the grasp while preserving tracking during transport.

Three fresh Codex contexts each had up to 45 minutes and 52,000 commands. They saw a task description, the permitted observation interface and development feedback, with a fixed motor behind that interface. No solution, paper, target motor, demonstrations or results from earlier searches were provided. Contexts were separate and workspace use was governed by instructions and source review. The filesystem was shared. We cannot certify operating system isolation. All three submitted eligible programs. The searches reused an existing motor, so this measures discovery of an observer, a program that estimates physical state from incomplete observations.

Each selected version had a six-episode development submission with a full initial reading and then one packet every 25 steps with randomized phase. The robot provided proprioception at 50 Hz. A separate replay process withheld all other external readings, reconstructed each delivery and compared estimates and message records with the original trace. For each of the three panels we kept the movements and observation times identical across estimators. The panel followed the motion induced by its own selected agent. Movements differ across panels. This asymmetry could favor each agent. Independent common movements are reserved for a separate test.

## How much position error remained?

For each episode, square the Euclidean distance between the estimated and recorded peg positions at each unmeasured step, average those squared distances and take the square root. The tables show the mean of six episode values in millimetres. The first table covers the first 100 commands, including the approach. The second covers the whole episode. The figure shows the full range within each panel. Selection and repeated development make sampling confidence intervals for a new scene inappropriate here.

| Search | Discovered | Engineered switch | Hold | Rigid | Velocity |
|---|---:|---:|---:|---:|---:|
| B01 | 0.065 | 0.834 | 0.834 | 120.088 | 2.001 |
| B02 | 0.609 | 0.609 | 0.609 | 121.523 | 3.633 |
| B03 | 0.119 | 0.708 | 0.708 | 122.159 | 4.102 |

| Search | Discovered | Engineered switch | Hold | Rigid | Velocity |
|---|---:|---:|---:|---:|---:|
| B01 | 0.313 | 2.611 | 61.458 | 60.383 | 57.254 |
| B02 | 0.764 | 2.884 | 63.009 | 61.091 | 58.105 |
| B03 | 0.311 | 2.668 | 62.441 | 61.520 | 58.946 |

Mean rotation error in degrees at unmeasured steps over the full episode used the shortest angle between orientations.

| Search | Discovered | Engineered switch | Hold | Rigid | Velocity |
|---|---:|---:|---:|---:|---:|
| B01 | 0.203 | 1.197 | 5.751 | 3.371 | 4.443 |
| B02 | 0.454 | 1.413 | 6.033 | 3.773 | 4.756 |
| B03 | 0.182 | 1.336 | 6.056 | 3.722 | 4.765 |

The stationary tray provides a negative control. Holding it already gave 0.006 to 0.007 mm mean position error. The discovered programs gave the same values to three decimals. A moving peg offers much more room for improvement.

All three solutions used measured wrist and finger changes and treated release separately. The inherited switch chooses whether to follow motion, while unrestricted rigid prediction applies hand motion even before grasp. The replay cannot tell whether the new programs require live finger measurements, recognizable timing or the particular motion of the development controller. Fine tuning to a single source is a plausible explanation. No persistent learning across episodes was tested.

## How much search and execution did this take?

| Search | Submissions | Distinct files | Commands | Episodes | Late commands | Selected bytes | Median µs | p95 µs |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| B01 | 6 | 4 | 13221 | 28 | 1182 | 6712 | 886 | 1026 |
| B02 | 4 | 3 | 7788 | 17 | 2357 | 4819 | 353 | 426 |
| B03 | 21 | 6 | 46212 | 112 | 0 | 5826 | 183 | 213 |

Latency columns give medians across six episodes of each episode's median and 95th percentile observer time. Each search used different numbers of development starts and repeated some layouts. Wait times in the [discovery table](../tables/dex11_observer_runs.csv) sum over submissions that can overlap. The three searches used 67,221 commands over 157 episodes and 785.78 worker CPU seconds. That includes 3,539 commands from two late batches that could not change the selected programs. Causal replay used 89.62 additional CPU seconds. The original motors and the engineering baselines have separate development costs. Token counts and the monetary value of inference are unknown. [Errors and ranges by object and time window](../tables/dex11_observer_replay.csv)

## What would count as transfer?

Before drawing fresh scenes we locked all three modules, the assignment of objects to hands, the task controllers and the analysis. The 9,750-trial study includes 50 matched layouts on each of 11 tasks. The primary test gives the ten non-assembly tasks equal weight. It measures official completion with a physical event witness at 2 Hz. Separate checks record hand roles and overlap. The registered criterion requires at least five percentage points over both held poses and rigid propagation, with positive lower bounds on both contrasts. We use 20,000 paired bootstrap draws within tasks and repeat with resampling of the three discoveries across all tasks. Each comparison uses the 1.25th and 98.75th percentiles for family coverage of 95%. Both analyses must pass. Three searches give limited information about discovery variability.

Other rates, velocity, engineering alternatives, simpler channel assignments and individual tasks are secondary. The programs receive no target development. Their motors already solve task-specific control problems. We will keep transfer outcomes closed until the six separate target discovery and refinement choices are locked.

For scientific review, how should we value gains in estimation that leave physical completion unchanged? Which comparisons could distinguish a causal role for finger motion from an accurate source-specific clock? [Related work and overlap](dex11_world_review.md)

## Bidirectional module transfer

Three estimators discovered for assembly scored 50/50 each there. Without modification they achieved 13, 13 and 49 verified hammer strikes out of 50. Transferring in the other direction gave zero insertions for each of three hammer estimators. [Independent target searches](dex11_reverse.md)
