# Discovery time and reliability

Can the coding agent use more discovery time to develop new control structures, or does it mainly tune constants? We record development-selected, time-stamped versions from each solver. The latest eligible selection at 1, 5, 15, 30 and 60 minutes is binding within its trajectory. Missing submissions count as discovery failures. A controller retained after search stops cannot be described as further reasoning. Independent short sessions test whether knowledge of a shorter deadline changes the strategy.

## First five-minute sessions

The opening comparison allocated five minutes and two CPU cores per session. Command limits were two million for Spin and 100,000 for tongs. The ten attempts comprised one each of standalone adaptive, inherited module, nominal, robust feedback and second-stage adaptive discovery per task. Each made a selection by both the one-minute and five-minute deadlines. The agents issued 10,210,587 simulator commands combined. Three development requests returned an error. All final programs could execute on fresh pilot draws. There was no additional paid service or GPU.

[Archived discovery counts](../tables/x24_discovery.csv) · [Pilot outcomes](../tables/x24_pilot.csv)

The table repeats a session's final totals across its checkpoints. Count them only once. Resets include partial trajectories. Checkpoint counts include only requests finished by that deadline. Structural and tuning labels count agent-designated submissions. Some self-reported candidate counts disagree with archive annotations, so the number of distinct evaluated policies is unresolved. Per-agent inference tokens and expenses are unavailable.

These records establish operational feasibility. There is no independent scaling conclusion yet. The unit of discovery is one agent session. Scores from different cutoffs of that session are correlated. The next comparison needs independent short runs, genuinely longer structural search and fixed-structure numerical optimization. A central review question is whether the same quantity of simulator interaction yields different outcomes when search can modify structure. The prespecified competence thresholds are .80 mean Spin fraction and .50 tongs success. Nominal and shifted scores are distinct endpoints.

## Second five-minute wave and separate short searches

Ten further five-minute sessions archived a program at both deadlines. They used 10,197,242 simulated commands in 163 development requests. Separately, four solvers told they had only one minute each made an eligible selection within that time. Those four used 479,470 commands in 19 requests. No request in these two groups returned a nonzero status. Program availability does not imply competence. The three independent hour-budget trajectories are still in progress. No performance from them enters this update.

## Numerical comparator

A separate researcher-designed search starts from each one-minute selection. It can alter floating-point values while preserving the normalized syntax tree, discrete structure, controller interface and any inherited motor. Match the ceiling to the number of new simulated commands the agent actually completed by a deadline. Unused commands and failures count in the ledger. The same early selection without change is a further comparator. This isolates a restricted numerical continuation under an interaction ceiling. Scoring, elapsed time and the number of proposals can still differ.

The first two Spin branches evaluated 442 and 501 new proposals. They used 1,654,500 of 1,654,588 and 1,878,000 of 1,878,353 available commands respectively. The same incumbent was re-evaluated on matched development cases within each comparison. These are resource measurements only. No test performance is available at this milestone.

### Completed initial numerical branches

All four first branches reached their interaction ceilings within the cost of a last paired comparison. The first tongs branch used 64,800 of 64,931 commands, testing 38 new numerical proposals. Its module counterpart used 85,131 of 87,501 commands, testing 94. The two tongs searches took 434 and 594 seconds of elapsed compute, respectively. They do not represent additional agent reasoning. Across both tasks a second analysis reconstructed the candidate ancestry, choices, normalized structure and logged commands. No proposal was invalid in this batch. The four branches used 1,343.3 measured CPU seconds and 2,400 reserved core seconds. The audit used 2.5 CPU seconds and five reserved core seconds. [Numerical resource table](../tables/x24_numeric.csv)

Observe the unmatched granularity. In this experiment tongs used one development device per comparison because of rollout cost. Spin used two for a full comparison. A large candidate count alone cannot establish search quality. A held-out comparison will also need to include the initial unchanged program.
