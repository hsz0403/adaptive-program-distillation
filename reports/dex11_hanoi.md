# From a two-move preset to a full three-disk puzzle

**Development evidence only.** The native goal is an ordered stack on post C, with the largest disk already there. Can an engineering revision solve full towers and handle different initial arrangements without extending the native 1,500-command horizon? A policy that executes two well-rehearsed transfers could fail when it needs to move the largest disk.

The new custom test changes only the initial disk placements. There are 27 assignments of three disks to three posts, including the solved goal. We excluded that goal. Four passive checks per remaining layout verified post alignment, object support, bounded settling and no unintended completion, 104 checks in all. We retained the 50 Hz command rate, physics, robot pose, table and base distributions, standard observations and native scoring. These layouts are a separate engineering study. They do not change benchmark coverage.

## Discoveries and failures

The unchanged parent scattered all three disks on the first full tower from A. It lifted multiple disks together and produced 12.6 mm sampled overlap. The engineering revision inherited its coordinated motor skill and selected a legal move sequence from the measured geometry. The first working version finished seven transfers in 1,419 to 1,439 commands on three development examples. Speeding up the motion enough to finish one example in 846 commands increased maximum sampled penetration to 9.0 mm. That trial reached the stack and failed our physical screen. Extra release clearance did not remove the alignment error. We then changed the timing of approach and descent and kept a clearance margin.

We qualified one program on four fresh development starts in each of six layouts. All 24 ended in a released stack with the shortest number of legal transfers and passed the physical audit. Eight required seven moves, using 1,214 to 1,230 commands. Peak sampled penetration across these 24 traces was 2.02 mm. The same revision reached the ordered stack from the native layout in 372 to 373 commands on four development starts. These are trajectory diagnostics without official score feedback. Some earlier alternatives share starts. Qualification was part of program selection. A confidence interval from those 24 episodes would understate uncertainty about performance on other layouts.

## What counts as physical evidence?

We reconstructed all stable stacks from geometry and sampled support contacts. We required legal changes to the top disk, passage above the post, no simultaneous lifts, other disk displacement within 5 mm, hand contact throughout free passage and both hands in contact for at least 95% of that interval. Overlap above 5 mm failed this engineering screen. We independently enumerated adjacent legal positions to recover shortest distances. These observations can miss events between commands. Contact does not establish the load carried by each hand.

## Independent tests after the freeze

The revised program has a separate 100-start native check. The custom study compares the parent with the revision on 208 new matched starts per method, eight per layout. The primary contrast uses 160 pairs from 20 layouts wholly withheld from policy development. We will report changes in native success and in success with supported legal execution separately. The latter is the primary engineering endpoint. We will resample complete pairs within each fixed layout 10,000 times. This is a census of a particular three-disk system, with one revised controller. Which physical changes or longer sequences would distinguish broadly useful coordination from a narrow solution to this geometry?

The parent used 15 distinct files in 23 submissions, 126 development episodes, 69,986 commands and 1,185.2 worker CPU seconds. Revision and qualification added 8 distinct files in 15 submissions, 38 development episodes, 29,843 commands and 594.9 worker CPU seconds. No GPU or separately billed model service. Model cost remains unknown. The [development table](../tables/dex11_hanoi_engineering.csv) retains each batch, including both physical failures. Layout letters denote posts from largest disk to smallest.

## Does the solution depend on the board frame?

Our hypothesis was that the original solution tolerated translation better than rotation and that a fixed change of coordinates could restore accuracy. We applied a separate state-based engineering revision to the first controller, with no adaptation between starts. Both versions were frozen before 20 new paired scene draws. We moved the board and its contents together, leaving the native task score, action limits and clock unchanged. These are custom stress conditions. A separate study changes the puzzle layout.

At ±3° of board rotation the original and revised Hanoi controllers both finished on every start. At ±6° the original finished on none and the revision finished on all 20 starts in each direction. At each sign of ±1° and each lateral displacement of ±40 mm both finished 20/20. Both also finished 20/20 at zero. The prespecified primary contrast averaged the two 3° signs within each start. It was zero. At 6°, a secondary comparison, all 20 paired starts favored the revision. Pointwise Wilson intervals for 0/20 and 20/20 are 0–16.1% and 83.9–100%. Paired bootstrap intervals collapse at these extremes. The opposite angles are repeated observations of the same scenes and are not 40 independent layouts.

### Grasp changes preceded task failure

At both signs of 3°, both programs made the ordered moves and completed the physical stack. Only the original failed our additional shared-carry screen. A follow-up on the sampled contact histories showed **both hands still touched the small disk at every sample above the posts**. The median fraction of transport samples with opposed contact geometry was 68.2% at −3° and 44.7% at +3°, below a 95% screen. The revised controller reached a median of 100% at both signs. The contact test uses the angle and distance of each hand's mean contact point from the disk center. In particular, a negative result on this screen does not establish a drop, loss of physical support or a wrong-handed carry.

At 6°, the original lifted the medium disk in every trial but never seated it on the destination post. Peak sampled overlaps reached 12.9 mm. These failures are retained. Further testing should distinguish a loss of grasp stability from a placement error. Does the frame correction preserve the same margins on new initial disk arrangements? One revision does not establish invariance beyond the measured range.

The board experiment ran 360 trials, 181,432 commands and 3,018.2 worker CPU seconds. The revision added 5 distinct files in 8 submissions, 34 development episodes, 15,714 commands and 248.7 worker CPU seconds to the inherited 15 distinct files in 23 submissions, 126 development episodes, 69,986 commands and 1,185.2 worker CPU seconds. Model cost is unknown. No separately paid API was used.

[All angles and displacements](../tables/dex11_board.csv) · [Paired effects](../tables/dex11_board_pairs.csv) · [Contact audit](../tables/dex11_board_contact.csv)

## Can the controller solve more than the two-move preset?

A single engineering revision completed all 160 new scenes on 20 withheld Hanoi layouts with audited legal, coordinated moves. Its parent passed the native score in 24 but passed the combined audit in none. This is a separate engineering experiment from rotating the board. It uses the original coordinated controller as a starting point, with up to 90 minutes and 140,000 additional simulator commands. The same privileged pose inputs, motion limits, table and board variation, native 1,500-command clock and native score apply. Only initial disk placement changes. The policy infers the arrangement from state. No layout identifiers or reference actions were supplied. Neither the solver nor the deployed controller received the official score.

There are 27 assignments of three disks to three posts. We excluded the already solved tower and verified passive stability for each remaining arrangement on four base scenes. Six arrangements were available during development. We froze both programs, drew eight independent scenes per layout and paired the programs on each. The primary endpoint required native completion, a supported sequence of legal moves reconstructed from contacts and geometry, continuous sampled hand contact during clearance and two-hand contact in at least 95% of clearance samples for each move. The preregistered threshold was a 50 point improvement on unseen layouts. We also required at least 80% audited completion on the seven-move subset with native performance preserved.

| Custom initial configurations | Paired scenes | Original score | Original plus audit | Revised score | Revised plus audit |
|---|---:|---:|---:|---:|---:|
| Development-eligible layouts, fresh scenes | 48 | 16 | 8 | 48 | 48 |
| Layouts withheld from discovery | 160 | 24 | 0 | 160 | 160 |
| All non-goal layouts | 208 | 40 | 8 | 208 | 208 |
| Seven-move subset | 64 | 8 | 0 | 64 | 64 |

All revised trajectories used the minimum legal move count, including 16 starts from full towers. The latest completion left 270 commands unused. Peak sampled overlap was 3.09 mm or less. The same revision achieved 100/100 on separate unmodified native starts. The original controller had 32 custom score successes without a strict pass. In 24 of those the audit flagged an illegal transition and simultaneous disk clearance. This distinguishes reaching a stack from executing the intended puzzle. Contact at 50 Hz does not prove continuous physical support between samples.

### Precision and interpretation

The primary change was +100 points, 160 wins and no losses. The 95% stratified interval from 10,000 paired resamples collapsed to the observed effect. The exact two-sided paired sign test under independent symmetric discordances gives a probability below 10⁻⁴⁷. For a conservative sensitivity calculation, even treating an entire layout as one directional comparison gives 20 wins, no losses and a two-sided sign probability of about 0.0000019 under that symmetry model. The marginal Wilson interval for 8/8 on any one layout is only 67.6–100%. The arrangements form a census for this fixed puzzle, not a random sample of tasks. The seven-move subset overlaps the other rows. No claim about other objects or independent solver reliability follows.

Layout engineering added 8 distinct files in 15 submissions, 38 development episodes, 29,843 commands and 594.9 worker CPU seconds to the original 15 distinct files in 23 submissions, 126 development episodes, 69,986 commands and 1,185.2 worker CPU seconds. The 416 custom trials used 277,091 commands and 4,581.8 CPU seconds. Token counts and inference costs are unknown. No extra paid API was used. Would performance survive board rotation on these longer sequences, and does both-hand contact represent shared load? Those questions require new tests.

[All 26 layouts](../tables/dex11_layouts.csv) · [Groups and costs](../tables/dex11_layout_groups.csv) · [Paired effects](../tables/dex11_layout_effects.csv)

## Are both hands actually bearing weight?

Both hands shared vertical load in all 126 disk transfers sampled across the 26 Hanoi layouts. Each hand supplied at least 40% of disk weight on average during every sampled crossing. We registered a mechanical diagnostic after the layout scores were available but before viewing reaction forces. We used the first indexed scene in each layout with the revised program. All replayed disk poses and native scores agreed with their archived values. We measured the vertical component of each hand's contact forces at 500 Hz over the interval from first to last sampled clearance above the posts.

| Disk | Transfers | Median left load | Median right load | Median combined load |
|---|---:|---:|---:|---:|
| Small | 72 | 45.0% | 45.0% | 89.3% |
| Medium | 36 | 44.6% | 44.1% | 88.2% |
| Large | 18 | 45.5% | 42.7% | 88.9% |

For each transfer, we required at least 10% of weight from each hand on average, half the weight in total, at least 95% simultaneous positive normal contact and at most 1% external support. Both hands exerted positive pressure at every sampled physics step, with zero external load. The total hand force averaged below one weight because the disk entered this interval moving up and left it moving down. The measured force impulse matched the change in vertical momentum after accounting for gravity. A stationary sign check was within 0.1% of weight. Medians need not add.

The independent replay unit is the layout trajectory. All 26 passed every move. A descriptive Wilson interval is 87.1–100% for 26/26, conditional on comparable trajectories. Multiple moves in a sequence are correlated. The layouts are a fixed census and there is only one program. These results do not establish that two hands are necessary. A one-hand solution may be possible on the same boards. Would the same load balance survive a larger geometry change, and does the frame correction compose with layout planning? A new paired study tests the second question without further joint tuning.

Mechanical verification used 22,008 replay commands and 571.4 worker CPU seconds. Inference use and charges are unknown. No additional paid service was used.

[Contact and force summaries](../tables/dex11_layout_force.csv)
