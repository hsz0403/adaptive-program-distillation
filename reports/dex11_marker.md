# Which point on the camera must reach the goal?

## Checking the geometry

Every one of the 500 official photography failures missed the axial tolerance at first shutter contact. In 343 the direction also failed. The full optical frame still contained the logo on all 1,600 starts. The randomized test still has eight independent pairs and a two-sided probability of 0.0625. This retrospective geometry check adds no discoveries. [Reconstruction](dex11_projection.md)

January 2, 2027 UTC · Heuristic Learning · RQ1 · Closed randomized specification experiment

In a randomized comparison of 16 independent photography discoveries, 8/8 programs reached at least 95 official passes in 100 starts with an explicit geometric goal. With standard wording, 3/8 did. Five pairs improved and three tied. The observed gain was 62.5 percentage points. The two-sided exact randomization probability was 0.0625, above the registered 0.05 threshold. The primary test did not pass.

![Individual program results and the camera event breakdown](../figures/dex11_marker.png)

## Why this comparison?

A program can aim a camera at the logo and press the shutter yet miss the benchmark condition. Our [earlier camera study](dex11_photography.md) examined where the environment measures position. It motivated a new question. Does stating the relation between two geometric features improve discovery, holding the features themselves constant?

Each solver saw the installed two-hand task description, the same public camera and target geometry, measured robot and scene poses, and the same development interface. The additional sentence specified that the viewing marker should be inside the goal cylinder at capture. The association came from the evaluator. It did not specify a threshold or a control method. These are privileged state experiments. The camera is the manipulated object. No solver received image observations, previous programs, demonstrations, evaluator scores or held-out outcomes. Isolation was procedural on shared infrastructure.

Within eight successive pairs, we randomized which session received the additional goal. The explicit session came first in six pairs. The ceiling per session was one hour and 80,000 commands with early selection allowed. Each solver developed an independent policy, froze it and faced 100 new native starts. The starts were distinct across solvers. Randomization acts on **discoveries**. The 1,600 executions measure performance conditional on those programs.

## Native and physical evidence

| Metric | Standard | Explicit |
| --- | ---: | ---: |
| Programs reaching 95/100 official | 3/8 | 8/8 |
| Official successes | 300/800 | 800/800 |
| Right-hand shutter at first press | 800/800 | 800/800 |
| Left carry, held camera and right press | 800/800 | 796/800 |
| Full geometric frame at first press | 800/800 | 800/800 |
| Display crop at first press | 698/800 | 800/800 |
| Official plus clean capture and roles | 300/800 | 796/800 |
| Also within sampled 5 mm limit | 299/800 | 796/800 |

All 1,600 first shutter presses placed the whole logo inside the modeled optical frame. The narrower display crop contained it in 698/800 standard and 800/800 explicit trials. The official score changed more than optical framing. In every official failure the right hand did press the shutter. The first press came before the final step. The program then ran to the horizon. This timing variable partly reflects the task's termination rule. It cannot by itself establish a timing error. All 500 native failures arose from five programs. The complete logo fit in the display crop in 398 of those 500 cases. Four explicit-goal trials lacked the full hold evidence despite official success. Our stronger check requires both hands in their roles, a new right-hand shutter event at the end without an earlier press, projected fit within the first crop and no modeled hand obstruction at the final frame. The depth check is additional. These geometric checks cannot establish the quality of the saved image.

The median within-pair change in official rate was +100 points. Every selected program scored either 0 or 100 successes. Conditional 95% Wilson intervals for these extremes are 0 to 3.7% and 96.3 to 100%. The precision of these conditional rates does not extend to discovery.

## Why does the positive interval coexist with a failed test?

We required a mean gain of at least 30 points **and** a two-sided probability below 0.05. Of the 256 possible within-pair label assignments, 16 have an absolute mean difference as large as observed. Five nonzero pairs cannot meet the second requirement, even when all favor the same condition. Both registered 10,000-draw descriptive bootstrap intervals, with and without resampling executions inside each program, were +25 to +100 points. These resamples draw only from observed positive effects and ties. They do not generate a null distribution by exchanging labels.

An independent calculation shows the sensitivity of the upper endpoint to simulation error. With five improving pairs out of eight and three ties, the number of improvements in an empirical bootstrap of eight pairs follows a binomial distribution with probability 5/8. The exact central percentile interval of that distribution is +25 to +87.5 points. Its probability of eight improvements is 2.33%, close to the 2.5% tail. The original simulated limits and the exact check are both retained. Neither changes the randomization test. No extra pairs will be added to this study.

## Discovery and deployment resources

| Measure | Standard | Explicit |
| --- | ---: | ---: |
| Submissions / distinct versions summed across sessions | 170 / 106 | 200 / 107 |
| Discovery commands | 617,951 | 530,201 |
| Measured development CPU seconds | 7,788.88 | 7,087.12 |
| Median time to selection in seconds | 2,217 | 2,351 |
| Median selected source bytes | 4,122 | 4,584.5 |
| Median across programs of median / p95 action times, microseconds | 701 / 1,058 | 742 / 1,166 |

Development used 2,049 episodes, 1,148,152 commands and 14,876.00 measured CPU seconds. Independent tests used 998,351 commands and 13,258.29 CPU seconds. Verification and earlier goal diagnostics are additional. No extra paid model or GPU use. Inference tokens and costs remain unknown. Two development episode errors in the explicit arm were retained. All evaluation runs completed without infrastructure errors. Total deployment commands depend on time to completion. Different stopping behavior, queue delays and early selection prevent a claim of discovery efficiency from the lower command count alone.

## Scientific review

An information gap between the public goal and what the simulator scores could explain some apparent failures of Heuristic Learning. The evidence here is suggestive and specific to one geometry. A locked follow-up reconstructs the marker and body positions at first press on all archived executions and independently replays a fixed subset. No program is modified. For a future study, would blinded assessment of the captured image be a better co-primary endpoint than projection alone?

[Programs and Wilson intervals](../tables/dex11_marker_sessions.csv) · [Arm totals](../tables/dex11_marker_totals.csv) · [Paired effects](../tables/dex11_marker_effects.csv) · [Exact bootstrap distribution](../tables/dex11_marker_check.csv)

Additional identifies the explicit goal. Event counts the right-hand press. Held is the left grasp at first press. Roles at first also checks earlier carry. Role requires official success and the joint capture criteria. Stronger adds the depth screen. Early marks a shutter before the final step. Secondary effects are descriptive.
