# Does stating the hand roles change the manipulation?

All four new paired-instruction programs scored 100/100 nominally. Both full-instruction programs met their hand-role check on 100/100 starts. Neither short-goal program ever moved its left hand command. The contact result leaves a mechanical ambiguity. Either hand could steady an object while a fixture bears its weight.

## Exploratory comparison

We paired one independently synthesized controller per goal description for each task. Both conditions provided the same privileged geometric interface, with no demonstration, inherited policy or official reward. Solvers received either a short goal or the installed task description, which asks them to hold the tablet or to grasp the tray and peg with the specified hands. The change also affects other details. Each session had up to 3,600 elapsed seconds and 80,000 development commands. The order was randomized within each pair. After each selection and freeze, we drew 100 new native starts, with separate banks between programs.

| Task and goal | Program | Official | Official and roles | Official with randomized dynamics | Development commands |
|---|---|---:|---:|---:|---:|
| Tablet, short | E35 | 100 | 0 | 100 | 25,217 |
| Tablet, full | E36 | 100 | 100 | 100 | 78,182 |
| Assembly, short | E38 | 100 | 0 | 99 | 79,735 |
| Assembly, full | E37 | 100 | 100 | 100 | 79,737 |

Counts are out of 100. Wilson 95% limits are 96.3–100% for a perfect score, 94.6–99.8% for 99, and 0–3.7% for zero. Each contrast clears our descriptive 20-point screen without a nominal loss. We have **one discovery per cell**. Within-program limits cannot establish a reliable instruction effect. On tablet the full description coincided with more than three times as many development commands.

The tablet check requires a clean entry sequence with continuous measured left grasp. Left handedness is our diagnostic choice. The assembly check requires physical peg insertion by the right hand with both grasps at entry. In every full-description case, the stand still touched the tablet or the tray still touched the table. On assembly the full-description program transported the tray before entry but retained the peg at seating in all 100 cases. The short-goal program released the peg every time. All four programs remained below 5 mm of sampled overlap. Release and unsupported grasp are additional diagnostics.

## What did the second hand do?

We replayed the first 20 nominal starts of each full-description program, retaining every physics sample at 500 Hz. We checked static load direction before contact. We integrated over key entry for the tablet and the final 25 control ticks through insertion for the tray. The left hand remained in contact throughout both windows. With upward positive, mean vertical forces in units of object weight were as follows.

| Object | Left hand | Fixture | Cases supported clear of fixture |
|---|---:|---:|---:|
| Tablet | −0.032 | 1.037 | 0/20 |
| Tray | −4.352 | 5.352 | 0/20 |

In both cases the left hand pressed down on average. The assembly program applied a surprisingly large compressive load. A supported contact can still prevent sliding. None met the stricter screen of majority left support with sustained contact and no fixture support, with a Wilson upper limit of 16.1% for each program. We registered a comparison that withholds the left arm during both action replay and live feedback. Can the right hand complete the original task without that bracing? Does the answer depend on online corrections?

## Registered follow-up with a single added sentence

In a new randomized study, two fresh sessions per block receive the same short goal, with one additional sentence specifying grasp roles in a randomly assigned session. Each task has five blocks, for 20 sessions in total. Every session has the same resource ceilings as above. Sessions have disjoint development banks. We freeze before drawing 100 nominal scenes per submitted program. An exhausted discovery without a solution counts as zero for capability. An infrastructure failure is missing. All assigned sessions remain in the record.

The primary estimate is the average within-block change in official completion with the role check, weighting tasks equally. We seek a gain of at least 30 points with at most a five-point observed loss on official completion. This loss guard is descriptive. The primary test uses all 1,024 block sign assignments, two-sided. We will report 10,000 bootstrap resamples of blocks within tasks, intervals that also resample scenes, and all individual controller outcomes. No significance claim will be made for an incomplete or inequivalent design. Earlier pairs are excluded. A remaining question is how often explicit role instructions buy meaningful control rather than mechanically redundant contact.

These four discovery sessions used 262,871 commands and 3,921.3 CPU seconds. Their nominal and randomized tests used 323,546 commands and 4,641.2 CPU seconds. The 40 force replays used 16,019 additional commands and 154.9 CPU seconds. Model inference usage is unknown. No GPU or additional paid API was used.

[Controller outcomes and uncertainty](../tables/dex11_role_wording.csv) · [Forces and contact coverage](../tables/dex11_role_pressure.csv)
