# The second arm steadied the target without a clear gain in task completion

## January 2 correction to secondary endpoints

A separate review found that the original response table placed arm means over all available episodes beside differences that require both arm settings and both push directions. For the 500 ms window the denominators differ because all 66 early exits were failures. The [aligned comparison](../tables/dex11_brace_denominators.csv) gives the two means and the difference on identical observations. It keeps the marginal means and their episode counts separately. The 60 ms primary comparison and task completion have complete coverage. Neither estimate changes.

| Displacement in mm | Complete layout and program pairs | Average over complete pairs | Average over the two task means |
|---|---:|---:|---:|
| At 60 ms | 500/500 | −10.19 | −10.19 |
| At 500 ms | 434/500 | −22.66 | −20.25 |
| Peak through 500 ms | 434/500 | −24.54 | −22.49 |

Differences subtract the neutral setting from the intact one. The two later rows condition on reaching the end of the window. The tablet retains 184 pairs and the tray retains 250. Neither weighting recovers missing outcomes. The original six-program sensitivity check at 60 ms weights five tablet programs and one tray program equally. Its estimated change is −6.30 mm. Giving each task half of the weight gives −10.19 mm, with a single tray program. The intervention also changes the tray position before the force. Passive support and object repositioning remain alternatives to active feedback.


January 2, 2027 UTC · Heuristic Learning · RQ1 and RQ2 · Preregistered physical intervention

A second arm reduced mean target displacement after a 60 ms push from 11.09 to 0.91 mm. Every one of the 500 program and layout combinations had less motion after averaging both directions. Ten independent HL programs contributed to this test.

Physical completions under a push were 950/1,000 with both arms and 984/1,000 with the second arm neutral. The estimated difference was −3.4 percentage points. The 95% interval across programs and layouts spanned −15.0 to +4.5. Two tablet programs accounted for the entire disagreement, in opposite directions.

![Paired displacement and completion differences for each of ten independent programs](../figures/dex11_brace_comparison.png)

## What does the second hand contribute?

In the [earlier instruction study](dex11_instruction.md), an explicit request changed what the second hand did. Force reconstruction showed frequent downward pressure, with no evidence that the hand carried the full load without surface support. We asked whether actions of the second arm nevertheless reduce the motion caused by an external force. We registered a reduction of at least 2 mm with both upper 95% confidence bounds below zero as a meaningful effect.

We kept every one of the five independent role-instructed programs per task, including programs that had failed stricter role checks. We drew 50 fresh layouts per task shared across programs. From reset we either kept both arms active or replaced all left commands by a legal fixed neutral target. The right arm retained its ordinary state feedback. For each arm condition we ran an unpushed control and two opposite horizontal pushes calibrated to twice the weight of the tablet or tray. We applied each force for three control ticks at an event time fixed from earlier data for that program. The intervention is a custom stress test under privileged state. The original evaluation remains closed.

For each program, layout, arm condition and force direction we computed the distance from the object's position in the matched unpushed run. We averaged the two force signs, took active minus neutral, then averaged programs and layouts within task and weighted the two tasks equally. All 3,000 trajectories reproduced the paired starts and required action prefixes. We checked 30 physics steps per pulse, including the zero-force controls. No execution errors or missing 60 ms responses occurred.

| Target | Both arms, mm | Neutral left, mm | Difference, mm | Crossed 95% interval |
|---|---:|---:|---:|---:|
| Tablet | 0.90 | 5.25 | −4.35 | −5.03 to −3.83 |
| Tray | 0.92 | 16.94 | −16.02 | −16.59 to −15.25 |
| Equal task mean | 0.91 | 11.09 | −10.19 | −10.64 to −9.72 |

The registered primary test passed. Resampling layouts with programs fixed gave a tighter interval of −10.23 to −10.14 mm. The main interval independently resampled programs and layouts within task, retaining paired observations in 20,000 draws. Removing one discovery at a time gave reductions from 10.02 to 10.37 mm. The mean reductions were 12.49 and 7.88 mm in the negative and positive directions. These results apply to the two fixed tasks and the sampled programs. Five discoveries per task give limited information about the population of possible programs.

## When less motion fails to help

| Target and intervention | Both arms | Neutral left |
|---|---:|---:|
| Tablet, no push | 250/250 | 250/250 |
| Tablet, negative direction | 200/250 | 234/250 |
| Tablet, positive direction | 250/250 | 250/250 |
| Tray, no push | 250/250 | 250/250 |
| Tray, both push directions | 500/500 | 500/500 |

The official and task-event counts agreed throughout. All 66 failed episodes ended 7 to 11 commands after push onset. They lack a 500 ms measurement. The later displacement summaries describe the available windows only. The role check is distinct. Among pushed trials the intact programs had 400/500 tablet and 300/500 assembly role passes. Neutralizing the left arm removed that role in every trial.

One tablet program lost all 50 negative-direction trials with both hands active and passed all 50 with the neutral hand. Another passed all 50 with both hands and lost 16 with the neutral hand. Each of the other eight programs had the same task outcome with either arm setting. Treating programs as fixed gives an interval from −4.0 to −2.7 points for the overall change in physical completion. This narrower estimate cannot capture differences between discoveries. Completion is secondary and the crossed interval includes both benefit and harm.

## What remains unidentified?

The left hand touched the target at force onset in every intact run and never did with the neutral arm. Mean target position before the pulse differed between arm settings by 0.41 mm on tablet and 107.28 mm on assembly. The six programs identified in advance by a pilot difference of at most 1 mm showed a mean reduction of 6.30 mm. Five were tablet programs. Their composition and a single pilot layout limit this sensitivity check.

The second arm could reposition the object before the push. Less motion establishes a mechanical effect of the policy from reset. It does not identify active correction, lifting or learning. A separately registered replay replaces the pushed commands with those from the unpushed episode while retaining the same force. The low-level servo remains active. The next failure audit will compare the timing and identity of tablet contacts. For scientific review, should stabilization count as a useful bimanual role in its own right when completion is unchanged?

## Resources

The 3,000 runs used 1,296,125 commands. Simulation and audit used 17,974.81 CPU seconds and 18,322 allocated core seconds in 51 allocations. This excludes the prior discovery and timing study and the separate replay study. No GPU or new paid API use. Model reasoning costs remain unknown.

[Primary figure data](../tables/dex11_brace_primary.csv) · [Displacements and intervals](../tables/dex11_brace_response.csv) · [Outcomes and missing windows](../tables/dex11_brace_outcomes.csv) · [Individual program estimates](../tables/dex11_brace_by_program.csv) · [Resource use](../tables/dex11_brace_cost.csv)

## Tablet failure audit

All 66 tablet failures after a push began with a correct press of 1. The same fingertip lost contact and pressed 1 again. Reconstructing the emitted keys and the nonpositive-distance contacts independently gave identical event sequences for all 1,500 tablet trials. [Contact sequences](dex11_key_errors.md)

## Does a new command matter?

The second arm reduced movement after a push by 10.24 mm with live commands and 10.27 mm when replaying commands recorded without a push. The difference was 0.030 mm at 60 ms. [Replay controls](dex11_command_replay.md)
