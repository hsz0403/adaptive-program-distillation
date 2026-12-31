# Separating a motor skill from the ability to calibrate it

## Where did tongs controllers fail?

The motor may dominate the score of an adaptive program. We predicted that failures in the earlier from-scratch controllers would occur before the final lift. X02 is an exploratory diagnosis on 12 new starts per condition. D4 is the historical motor. We compared it with the same motor deprived of two thumb readings during approach, with common finger command errors sampled uniformly within ±0.15 radians and with the corresponding bounded, parameter-aware correction. We also reran the five historical adaptive policies at reset and their five fixed counterparts on nominal physics. No new policy was selected on these starts.

| Condition | Trials | Sustained grasp | Third pinch | Lift | Success |
|---|---:|---:|---:|---:|---:|
| D4 nominal | 12 | 12 | 12 | 12 | 12 |
| D4 thumb readings masked | 12 | 12 | 2 | 12 | 2 |
| D4 shifted | 12 | 5 | 0 | 5 | 0 |
| D4 with known correction | 12 | 12 | 9 | 12 | 9 |
| Historical adaptive at reset, nominal | 60 | 36 | 12 | 44 | 10 |
| Historical robust, nominal | 60 | 35 | 11 | 46 | 9 |

All arms made contact with multiple digits on every trial. Sustained grasp means at least two digits in contact with the object lifted by at least 2 cm for 25 consecutive steps. Lift counts reaching the height threshold at any time. Success requires three qualifying hinge closures followed by 30 consecutive steps at least 10 cm above the table. The component events can overlap and need not be nested. An object can be raised without completing the manipulation.

Masking after 65 actions reduced success by .833, paired 95% interval [.583, 1.000]. Correcting the shifted commands recovered .750 [.500, 1.000]. Intervals use 10,000 percentile bootstrap samples of the 12 paired starts and are exploratory. Small samples and boundary rates make this uncertainty estimate optimistic. The historical groups share starts. Sixty trials correspond to five distinct programs. The historical controllers had unequal search costs.

The first masked failure we inspected crossed the first pinch threshold at action 166 and the second at 184. Its unmasked counterpart crossed at 142, 164 and 183. Both lifted the object. This motivated an independent test of whether the timing needs to depend on current contact. It also suggests evaluating a learned module around the same motor before attributing score differences to the quality of its estimates.

X02 consumed 168 trials, 136,144 actions and 403.6 worker CPU seconds. No GPU or paid API was used. [Milestones](../tables/x24_milestones.csv) · [Screening intervals](../tables/x24_screen.csv)

## Discovery comparison and review

Dedicated empty-context sessions receive either the task alone, the task and an immutable motor, or the task and a newly discovered nominal controller frozen by a different session. A separate robust control receives the development variations and no persistent state. Each has five minutes and two CPU cores for the first comparison. Two-stage discovery spends two such budgets. Historical motor discovery is charged separately. All attempts count, including missing submissions. The next question is how much of a modular advantage survives after conditioning on the same motor and matching observations. A second question is how often a fresh nominal discovery achieves enough competence for any of the adaptation mechanisms to matter.

## X04 · Does a generic vertical motion suffice?

We replaced only the vertical command trajectory, leaving the frozen motor and the rest of the action intact. This tests the possibility that masking simply produced a bad trajectory and that a single well-timed movement could work as well as feedback. We paired 64 new nominal starts into 32 independent blocks. Each pair exchanged the trajectories recorded on its two starts. The fixed trajectory was the pointwise median from the 12 earlier nominal development starts. Every arm used the same starts. The replay of a start's own trace had to reproduce the exact outcome and milestone times.

| Arm | Successes | Feedback advantage [95%] | Third pinch | Sustained grasp |
|---|---:|---:|---:|---:|
| Live D4 | 63/64 | Reference | 64 | 63 |
| Own trace replay | 63/64 | .000 [.000, .000] | 64 | 63 |
| Exchange between starts | 29/64 | .531 [.359, .703] | 32 | 47 |
| Fixed development median | 28/64 | .547 [.438, .656] | 38 | 51 |
| Mask thumb readings | 24/64 | .609 [.484, .734] | 24 | 64 |

All replay checks passed. A generic trajectory retained less than half of the original success rate. Masking again allowed 64 lifts but lost 40 third pinches. Exchange damaged both sustained grasp and pinch completion. The paired pointwise intervals use 10,000 bootstrap resamples of 32 whole pairs. This development experiment conditions on a single motor and does not distinguish table height from object position or contact forces. It measures dependence on feedback within a trial. There is no persistent state.

The 396 rollouts include 12 construction runs, 64 donor recordings and 320 comparisons. They cost 178,245 actions, 577.5 worker CPU seconds and 70.0 seconds of elapsed simulation work with 12 cores. No GPU or additional paid API was used. [Paired contrasts](../tables/x24_timing.csv)

The next falsification should hold table height constant while changing lateral placement and then reverse those roles. Which part of the motor needs to be inherited to keep the calibration comparison interpretable?

## X05 · Which part of the current start matters?

![D4 success with feedback or exchanged height trajectories](../figures/x24_height.png)

One explanation for the failure of exchanged trajectories is a mismatch in table height. Another is that the contact response depends on where the tongs sit on the table. We independently sampled two heights and two horizontal positions per block from the nominal randomization. We then crossed them to form four starts. The experiment used 32 fresh blocks, the same frozen D4 motor, and a predeclared contrast between borrowing motion across positions at the same height and borrowing it across heights at the same position.

| Vertical commands | Success | Three pinches | Lift |
|---|---:|---:|---:|
| Live feedback | 122/128 | 124 | 125 |
| Own replay | 122/128 | 124 | 125 |
| Different horizontal position only | 122/128 | 125 | 123 |
| Different height only | 53/128 | 64 | 93 |
| Different position and height | 46/128 | 57 | 94 |

The paired advantage of matching height over matching position was **.539 [.406, .672]**. Twenty-five blocks favored matching height, seven tied and none favored matching position. The interval uses 10,000 resamples of complete four-start blocks. The comparison cleared the predeclared development threshold of .10 with the interval above zero. The feedback advantage over exchanging position alone was .000 [−.047, .039]. This narrow comparison does not establish invariance to all possible placements.

Every own-replay check passed. The 640 trajectories used 280,795 actions and 803.3 worker CPU seconds in 69.3 seconds elapsed on 16 CPU cores, with no GPU or paid API. [Aggregate table](../tables/x24_factorial.csv)

Table height changes at each ordinary benchmark reset. A device-specific memory cannot predict a fresh independent height. This makes current-start sensing a plausible bottleneck for newly synthesized motors. The result is specific to one controller and the nominal placement range. A stronger mechanistic test would restore only the height-dependent alignment and test whether success returns while keeping the donor's timing intact. That intervention would use privileged information solely for diagnosis.
