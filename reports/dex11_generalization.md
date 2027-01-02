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

## Do physical and measurement shifts amplify one another?

We crossed a physical shift with an observation error because a controller robust to each change alone might still fail when they coincide. We committed the two fixed engineering versions, then generated 48 independent scenes per task and repeated each across six conditions. The tablet controller here uses its stand. It is a different study from [handheld entry](dex11_tablet.md). The tongs program is the fixed revision from the [density study](dex11_density.md).

At double tool density the revised tongs program passed 44/48 clean starts, 48/48 at 1 mm and 1° persistent pose error and 40/48 at 3 mm and 3°. The stand-based tablet revision passed 48, 48 and 45 of 48 rotated scenes, respectively. At standard density and standard orientation, all three sensing conditions gave 48/48 for each controller. The physical witnesses produced the same counts. A witness checks lift and jaw contact for tongs, or clean entry while on the stand for tablet. It does not measure a handheld unlock.

The stress column is 1 for double tongs density or an 8° vertical-axis rotation of the tablet and stand, balanced across signs. Error is a fixed per-pose bias in mm and degrees with the same directions across levels. Robot and table observations remain exact. The main interaction is the joint score minus each single-shift score plus the score with neither shift. We looked for at least 15 points of excess loss at 1 mm and 1°. Neither controller showed it. For the tongs the estimate was **+8.3 points** with a Bonferroni-adjusted 97.5% interval of [0, 18.8]. All four clean failures became successes. The tablet estimate and interval were zero at a ceiling. These results give little evidence for treating small bias as protective. The two-sided exact sign test for four wins and no losses gives 0.125.

At 3 mm and 3°, a secondary analysis, the tongs interaction was −8.3 points [−20.8, 4.2] with seven losses and three wins against density alone. The tablet estimate was −6.3 [−14.6, 0]. We used 10,000 paired resamples of scenes, stratified by rotation sign for tablet, and descriptive 95% intervals for secondary outcomes. The table includes Wilson limits on raw rates. Saturation makes a paired percentile interval too narrow to exclude small population effects. Only the two primary interaction tests form the adjusted family.

A useful follow-up would test whether the heavy tool is close to a contact transition on a fresh development cohort. Would a change in grip geometry account for the nonmonotonic response? These custom tests concern two particular policies. No persistent learning or task transfer took place.

The 576 combined stress evaluations used 155,927 commands and 1,780.5 worker CPU seconds. Model usage and costs are unavailable. No additional paid API was used.

[Six conditions per task](../tables/dex11_compound.csv) · [Paired effects](../tables/dex11_compound_pairs.csv)

## Do harder hand roles change sensitivity to pose error?

We compared three engineering revisions with their inherited programs at 1 mm and 1° per observed object or target pose. Each line uses the same 100 new starts and error directions across its two programs. Other measurements, including table pose, remain exact. Errors persist during a trial or are redrawn independently each tick. The endpoint here is official success. Physical role audits above or in the task reports apply to their specified conditions only.

| Revision | Sustained error, parent → revision | Independent noise, parent → revision |
|---|---:|---:|
| Holding the tablet | 14 → 16 | 22 → 37 |
| Carrying the mouse | 100 → 100 | 100 → 99 |
| Watering with shallower contact | 100 → 100 | 100 → 100 |

Tablet entry remained fragile. The revision gained 30 cases and lost 15 with fresh noise, a 15-point change [2, 28]. With sustained error the difference was two points [−6, 10]. The comparison changes the controller and the contact arrangement together. It cannot isolate the causal effect of holding a tablet. Separate pose correction experiments used a different controller. We used 10,000 paired resamples of starts with descriptive 95% intervals across six secondary contrasts, without multiplicity adjustment. Saturated outcomes can underestimate uncertainty. One program pair per task cannot establish an effect of engineering in general.

[Paired sensing results](../tables/dex11_engineering_sensing.csv) · [Cell counts and Wilson intervals](../tables/dex11_followup.csv)

## What happens when the task description specifies both hands?

On independent program banks at 1 mm and 1° of error, E35, the short tablet goal, retained 51/100 under persistent bias and 100/100 under temporal noise. E36, the full goal, retained 22 and **zero**. Both had 100 nominal successes. On assembly, E38 (short) retained 100 and 99, while E37 (full) retained 76 and 100. These are four specific programs with distinct search histories. The differences cannot be attributed to wording alone. A new investigation should isolate which observations and switching decisions matter in the tablet collapse. See the [cell estimates](../tables/dex11_followup.csv) for Wilson intervals.

In 64 matched starts the mouse carry program scored 63 nominal clicks, 37 with a lighter body and only 3 with a heavier body. The sliding parent scored 64 at each mass. The revised watering program passed 40/40 starts under each of four measurement errors. With accurate sensing and a real −10° turn of the sprayer, it failed all 20 starts. See [matched tests and limitations](dex11_robustness.md).

## Real rotation and angular sensor error

Two watering programs each scored 192/288. One failed every time the sprayer was turned −10°. The other failed every time the sensor added +10°. A single average concealed both failure boundaries. These settings use a privileged numeric pose stream. [Full grid and timing](dex11_watering.md)

## Sensor averaging and a faster motor

All 360 bucket trials delivered the carton. Averaging readings cut the peak overlap by about 0.34 mm under changing noise. That difference moved many deliveries across a 5 mm screen and none across a 6 mm screen. [Measurement error and depth](dex11_bucket.md)

The faster glasses controller used 42.6% fewer commands per qualifying nominal delivery [41.4%, 43.2%]. Under official dynamics changes it lost nine qualifying deliveries per hundred. All trials still passed official scoring. [Contact and time comparisons](dex11_glasses.md)

## Sensitivity across three independent discoveries per task

Fixed pose errors cost 212 successes across the 33 controllers. Tablet entry accounted for 209 of those losses. Framewise noise cost 148 successes, including 136 on the tablet. [Matched estimates and concentration](dex11_replication.md)

## Geometry and contact response

At ±6° board rotation, combining two existing engineering revisions raised audited Hanoi completion from 0/312 to 299/312. The combined controller passed all 96 seven-move trials. All 12 official failures came from a single four-move layout. [Paired test](dex11_hanoi.md)

Changing only thumb–table contact compliance took one watering program from 32/32 to 0/32. A second controller stayed at 32/32. The first lost substantial tool height before it changed its commands. [Physical limitations](dex11_watering.md)
