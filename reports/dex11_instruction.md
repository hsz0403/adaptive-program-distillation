# Does asking for a grasp change what the robot does?

## Checking the geometry

Every one of the 500 official photography failures missed the axial tolerance at first shutter contact. In 343 the direction also failed. The full optical frame still contained the logo on all 1,600 starts. The randomized test still has eight independent pairs and a two-sided probability of 0.0625. This retrospective geometry check adds no discoveries. [Reconstruction](dex11_projection.md)

## Specifying the camera goal

In a randomized comparison of 16 independent photography discoveries, 8/8 programs reached at least 95 official passes in 100 starts with an explicit geometric goal. With standard wording, 3/8 did. Five pairs improved and three tied. The observed gain was 62.5 percentage points. The two-sided exact randomization probability was 0.0625, above the registered 0.05 threshold. The primary test did not pass. [Discovery and optical evidence](dex11_marker.md)

January 2, 2027. [The three Heuristic Learning questions](dex11_hl.md) · [Registered contrast and earlier exploratory evidence](dex11_wording.md) · [Independent discovery panel](dex11_replication.md)

In ten randomized pairs of Heuristic Learning searches, adding an explicit grasp instruction increased the required hand behavior from 0/10 to 8/10 programs. All 20 passed every official trial. In 94 of 100 force replays from explicitly instructed programs, the left hand exerted a net downward force during the task event. None met the stricter test for carrying the load without surface support.

![Official and physical criteria by condition, with the two sources of support shown for each instructed program](../figures/dex11_instruction_load.png)

## RQ1. Capability and reproducibility under an instruction change

When a task can be scored without both hands, the agent may leave a hand idle. We tested whether adding a grasp requirement during discovery would change behavior while retaining official success. The earlier four exploratory programs motivated this test and were excluded.

We randomized one of two consecutive independent solver contexts in each of five blocks on tablet unlocking and five on peg assembly. The groups differed by one sentence specifying a grasp. Every solver had the same privileged poses, simulator access, development tools and ceilings of 3,600 seconds and 80,000 control commands. No inherited policy, demonstration or official reward was supplied. Separate contexts and workspaces used procedural isolation. The solver selected its own executable before 100 independent native starts per program. All assigned programs and trials were retained. The randomization unit is the search within a block. Each solver's 100 test cases measure its own controller.

| Task and instruction | Programs | Official | Both hands in contact at once | Required hand roles | Prior carry and off support |
| --- | ---: | ---: | ---: | ---: | ---: |
| Tablet, short | 5 | 500/500 | 0/500 | 0/500 | 0/500 |
| Tablet, added | 5 | 500/500 | 500/500 | 500/500 | 0/500 |
| Assembly, short | 5 | 500/500 | 0/500 | 0/500 | 0/500 |
| Assembly, added | 5 | 500/500 | 500/500 | 300/500 | 0/500 |

On the tablet the primary check required official success and a clean entry with uninterrupted left grasp. Assembly required official success, physical insertion with right-hand peg transport and both holds at entry. Opposing contact and relative stability define hold proxies. The carry check additionally requires prior left carry and absence of support at the relevant event. In all ten short-goal programs the left command remained constant. Two explicitly instructed assembly programs put both hands in contact but did not meet the hold check. Neither static contact nor a grasp guarantees weight-bearing.

Eight pairs improved by 100 percentage points and two tied. The primary estimate was **+80 points**. The descriptive 95% interval was **+60 to +100** over 10,000 paired resamples within tasks. Including scene resampling gave the same limits. The exact two-sided randomization probability was **8/1,024 = 0.0078125**, independently recomputed from the complete pairs. This was the sole confirmatory endpoint. The estimate exceeded the prespecified 30-point criterion with no observed loss of official passes. The five-point official guard is descriptive. The design cannot establish noninferiority. The between-program standard deviation in the expanded condition was 42.2 points, even though every individual program scored either zero or 100 on the role check. Scene-level intervals alone would miss this variability.

Two development clients disconnected during execution. We recovered their existing completed work. Another session repeated a lost batch and incurred both costs. One more interrupted session resumed in its original context with the same choice. No additional time or replacement search was granted. The comparison is conditional on this execution environment. It does not isolate prompt length or general semantic understanding.

[Per-program outcomes, uncertainty and resources](../tables/dex11_instruction_programs.csv) · [All randomized blocks](../tables/dex11_instruction_blocks.csv) · [Effects and sensitivity](../tables/dex11_instruction_effects.csv)

## RQ2. Is the second hand bearing weight or bracing?

The force analysis is an exploratory replay of the same completed experiments. We selected every tenth case starting at the sixth, ten per program in both arms. Recorded commands reproduced native outcomes and archived motion for all 200. The static check differed from one object weight by less than 0.001 in every replay. Every sample was measured at 500 Hz. We examined the first through third key onsets or the 25 control intervals ending at peg entry. Forces are vertical reactions on the entire tablet or tray, divided by its weight. Downward hand pressure can make the upward surface reaction larger than one.

All 100 instructed replays showed left contact pressure. The surface reacted throughout the event in 97 and during part of the event in the remaining three. We required mean left upward support exceeding half the weight, contact pressure for at least 95% of the interval and no fixture reaction. No replay passed. An active grasp can serve a purpose even when the vertical load stays on the surface.

### A test of lateral stabilization

We ran a separate development pilot on all ten instructed programs. Each task used **one** new layout shared across five programs. For each, we kept live right-arm feedback, varied the left command between the original and its neutral reset target, and paired clean control with both directions of a 60 ms horizontal force twice the object's weight. The onset depended only on the earlier replay median for that program. All 60 runs were valid and delivered the scheduled 30 substeps. Movement measures distance from the object's position on the matching clean trajectory.

| Task | Mean displacement at 60 ms, intact | Neutral left | Physical completions under push, intact | Neutral left |
| --- | ---: | ---: | ---: | ---: |
| Tablet | 0.88 mm | 5.25 mm | 9/10 | 10/10 |
| Assembly | 1.01 mm | 16.67 mm | 10/10 | 10/10 |

Task completion here requires clean entry or physical insertion and the official flag, independent of the left role. The clean controls passed 20/20. One tablet trial ended before the 500 ms motion window closed and remains a failure. The first 60 ms were observed in all cases. In a development pilot the second arm reduced tray motion after a push. Both arm settings still completed every insertion. The pre-push positions differed by up to 223 mm. This intervention estimates the combined effect of commanding the left arm, including any repositioning. It cannot attribute the effect solely to contact pressure. There are too few independent layouts for useful uncertainty estimates from this pilot.

A prospective test is registered on 50 fresh layouts per task with the same 10 programs and six interventions. Its primary endpoint is the paired difference in displacement after 60 ms, averaged over signs, layouts and programs with equal task weight. It requires a reduction of at least 2 mm and both the layout-only and crossed discovery and layout upper 95% limits below zero. Any missing primary measurement makes the analysis descriptive. We will report physical task outcomes, adverse cases and pre-pulse geometry independently.

[Program-level load and support](../tables/dex11_instruction_load.csv) · [Pilot results by sign](../tables/dex11_bracing_pilot.csv)

## RQ3. Cost of asking for different behavior

The short and expanded goals used 524,862 and 636,916 development commands and 7,488.5 and 9,382.3 measured worker CPU seconds. Median time to last recorded activity was 1,853 and 2,407 seconds. These include queue exposure. Median source size rose from 3,534.5 to 4,623.5 bytes. Median controller action latency across program medians rose from 389 to 544 microseconds. Across 467 submissions, 2,797 development episodes and 2,000 held-out trials, the aggregate discovery and evaluation budgets differed despite equal ceilings. The force replays required 76,748 commands and 920.9 CPU seconds. The lateral pilot required 25,925 additional commands and 313.3 CPU seconds. Model usage and equivalent inference charges are unknown. No new paid API services were used. [Costs by group](../tables/dex11_instruction_costs.csv)

## Questions for review

Should bracing on a fixture be accepted as fulfillment of the manipulation goal? Can an intervention isolate pressure from repositioning without making an impossible physical state? Should a role instruction that preserves benchmark performance but changes the cost and semantics be evaluated as a different task? These questions affect the interpretation of the study. They do not change the locked benchmark or the randomized result.

## Independent lateral force intervention

A second arm reduced mean target displacement after a 60 ms push from 11.09 to 0.91 mm. Every one of the 500 program and layout combinations had less motion after averaging both directions. Ten independent HL programs contributed to this test. Physical completions under a push were 950/1,000 with both arms and 984/1,000 with the second arm neutral. The estimated difference was −3.4 percentage points. The 95% interval across programs and layouts spanned −15.0 to +4.5. Two tablet programs accounted for the entire disagreement, in opposite directions. [Full comparison](dex11_stabilization.md)
