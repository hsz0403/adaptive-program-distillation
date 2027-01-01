# Task geometry can reveal randomized dynamics

## Question and hypothesis

Does the official randomization expose a visible proxy for hidden physics? A fresh reset gives geometry and dynamics generators the same seed. If both transform the same uniform draw, visible table height can linearly predict a mass or joint friction value. This could make apparent robustness easier. Whether a program uses that cue is a separate question.

![Relationship between height and physics under shared and independent seeds](../figures/dex11_rng.png)

## Measurements

For each of the eleven tasks we ran 48 matched development scenes under nominal, native randomized and independently seeded randomized physics. We measured the model arrays directly on the evaluator side. We inspected variation in body mass and inertia, joint stiffness, friction loss, damping and surface friction, and report one strongly associated field per task. The choice of field was exploratory. No hidden parameter was included in controller observations.

For the displayed fields the native Pearson correlation was **1.000** in every task. With independent streams, correlations ranged from **−0.18 to 0.25** after rounding. The maximum change in initial generalized positions and table height between native and independent streams was zero. Every displayed physical field changed across all 48 paired resets. This is a property of these reset procedures. It is not evidence that controllers infer or exploit the parameter. A confidence interval on agent performance cannot be obtained from a reset audit. Correlations are descriptive and field-selected.

### An exception that clarified the mechanism

The initial repeated-reset audit of the bucket gave a friction correlation near 0.29. The task multiplies the previous handle friction on every randomized reset. When we instantiated a fresh simulator per scene, as in the policy evaluation, the correlation became 1.000. We keep the initial finding as a warning about persistent simulator state. Other tasks used repeated resets for this audit. The comparison describes explicit seeded resets on this version of the simulator.

## Interpretation and follow-up

The native benchmark remains primary. A separate matched evaluation changes only the dynamics random stream. The same frozen program receives measured geometry in both settings. A loss under independent randomization could also reflect finite differences in the realized dynamics sample. Replicate across independent draws before attributing changes to reliance on a proxy.

The displayed reset measurements used 48.7 CPU seconds including the replacement bucket series and excluding the superseded series. No accelerator or paid inference was used for the audit. Should physical robustness claims require both stream conventions? Would independent sensors preserve the same coupling outside a simulator?

[Aggregate correlations](../tables/dex11_rng.csv) · [Main protocol](dex11_protocol.md)

## Follow-up with independent physics streams

Every original program now has 100 matched executions with dynamics drawn independently of the geometry seed. All eleven had exactly matching initial measurements and 100 distinct measured physics configurations each. The largest absolute sample correlation between table height and any varying measured physical parameter was 0.280 across the 11 tasks. This statistic is exploratory because we inspected multiple fields. We assessed independence through the sampling design.

Ten policies kept 100/100 under both conventions. Tongs had 99/100 under native randomization and 98/100 under independent draws, the latter with a 95% Wilson interval of 93.0% to 99.4%. Two starts became worse and one improved. The paired difference was −1 percentage point, with a 95% bootstrap interval of −4 to +2 points across 10,000 resamples. All three failures dropped the tool after two closures. Seeing few losses under the alternative streams weakens the explanation that the shared draw was necessary for these scores. Changed dynamics also change which draws happen to be difficult. These data cannot establish equivalence or absence of cue use.

Independent-stream executions used 569,883 control steps and 6,855.9 CPU seconds. The earlier native comparisons are in the [first evaluation table](../tables/dex11_evaluations.csv). No extra paid inference or accelerator. [Independent-stream measurements](../tables/dex11_independent_physics.csv) · [Custom density follow-up](dex11_density.md)
