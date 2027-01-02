# When should an assembly program look again?

## Matched path replay

On four development layouts with four push directions each, the median assembly position error was 9.04 mm after an immediate measurement and 0.66 mm after a late one. The comparison holds the motion fixed. [Mechanism audit](dex11_settle.md)

January 2, 2027 · RQ2 · Development experiment with an inherited Heuristic Learning controller

On four assembly layouts with four push directions each, a finger-motion detector fired one command after onset in 16/16 cases. Taking a pose reading immediately yielded 3/16 physical insertions. Waiting 20 commands yielded 5/16. A fixed late reading gave 16/16 insertions with the same three readings on pushed trials. None of the 140 pilot trials passed the separate two-hand hold requirement. The detector failed its prespecified expansion rule.

![Physical insertions, official scores and direction-specific failures by query rule](../figures/dex11_trigger_timing.png)

## Why test an alarm?

In a previous [disturbance pilot](dex11_overview.md) two failed trajectories went over 200 commands without a new object reading. A measured change in finger motion followed each strong impulse. This suggested that a fast extra reading might prevent the failures. Alternatively, a measurement during the initial deflection could become stale before the precision step.

We kept a frozen assembly program and the third independently discovered observer. Its prediction logic stayed fixed. An investigator designed the new request rules. They use only measured finger motion, time and previously obtained information. The program cannot read force, contact truth, success, evaluator state or unrequested images. The readings here are privileged object poses. No RGB inference or persistent memory is involved.

## Comparisons and costs

Four new layouts each received four signed horizontal peg forces and a matched sham. Each push lasted two commands at five times the peg weight. This strong simulated stress is a diagnostic. We randomized onset across the four layouts at steps 160, 175, 188 and 199. Timing and layout are confounded. Each of the seven methods used all 20 cases. Sparse arms read at reset and step 138. Each could use at most one more reading. We independently checked timing, masked packets, physical motion, action validity, native outcomes and replay.

| Rule for an additional reading | Official on pushes | Physical insertion | Readings per sham |
| --- | ---: | ---: | ---: |
| None | 6/16 | 3/16 | 2 |
| Immediate | 5/16 | 3/16 | 2.25 |
| After 8 steps | 4/16 | 4/16 | 2.25 |
| After 20 steps | 9/16 | 5/16 | 2.25 |
| At step 223 | 11/16 | 6/16 | 3 |
| At step 265 | 16/16 | 16/16 | 3 |
| Continuous reference | 16/16 | 16/16 | 393 |

Every method passed all four sham insertions. One sham produced a false alarm. All 16 pushed trials used three readings with each trigger. The late fixed schedule gained between one and four physical insertions per layout over the selected 20-step delay. No sampling interval is offered for a development-selected contrast across four layouts. Each set of four directions shares the same layout. These are not independent discoveries.

## Where the responses differed

* Immediate sensing and no third reading both failed all eight X-axis challenges. The late reading recovered all eight. The gap was also present under Y-axis force. A mechanism confined to one push direction cannot explain it.
* The median peak peg deviation in the first 40 steps was 17.19 mm. Under every rule, only three of the 16 pushed cases came back within 2 mm of the matching nominal path for five consecutive steps in this interval. Later task completion can occur without early path recovery.
* The late rule and continuous sensing passed the insertion and sampled hand overlap checks on all 16 pushes. The two-hand criterion additionally requires simultaneous holds at insertion. The existing motor never met it here. The strongest result concerns insertion only. Official scores on their own overstate success under several sparse rules.

The assembly trigger pilot used 107,270 executed commands plus replay checks, 2,759.74 measured CPU seconds and 2,815 allocated core seconds. No GPU use or additional paid API calls. Historical motor and observer discovery costs are separate. Inference costs and token usage remain unknown.

## Decision

The best trigger needed 12 of 16 physical insertions, at least two net gains over two readings and fewer than three readings on average without a push. It satisfied only the last two conditions. The proposed confirmation of this version is closed without testing. This decision does not change the separate trial of the original independent programs.

A useful alarm need not indicate a good time to measure. All trials used one inherited motor. Only four layouts are independent. This result makes no claim about learning between episodes. One next test can separate deciding **whether** to spend a reading from choosing **when** to spend it. An alarm could authorize the same late observation while skipping the expense on undisturbed trials. A serious comparison needs the always-late schedule and a matched-cost control. Would the advantage survive different disturbance times or a motor that maintains both grasps?

[Conditions](../tables/dex11_trigger_cells.csv) · [Layout comparisons](../tables/dex11_trigger_differences.csv) · [Compute](../tables/dex11_trigger_costs.csv)
