# How often must a frozen program see the world?

Heuristic Learning · January 2, 2027 UTC · RQ2 and RQ3 · Prospective paired evaluation of all eleven tasks

At 10 Hz, frozen HL programs retained all 1,000 task events seen at 50 Hz and used 79.9% fewer external packets. Both schedules scored 1,100/1,100 officially. Adding the hand-role and 5 mm overlap checks reduced the 50 Hz count to 453. At 10 Hz only 400 passed. All 53 lost cases came from the mouse task.

![Official passes, physical events and minimum tested rates meeting the conditional retention bounds for all eleven tasks](../figures/dex11_frequency.png)

## What changed

The first controlled discovery for each task ran unchanged on 100 new native starts. We replayed each start with seven schedules for the external state. The state contains privileged object and fixture measurements. The robot retained its normal 50 Hz measurements, action bounds and task horizon. There was one mandatory external packet at reset. Between packets the program saw the last external values. No prediction or estimation was added. For periodic updates the phase after reset was random, coupled across rates within a layout. No evaluation outcome or contact label entered a policy.

We independently reconstructed every input stream, command bound, delivery count and paired comparison. All runs completed. Task events require official success plus the registered physical evidence for that task. Examples include a loaded hammer strike and sustained bottom seating after insertion. Additional screens require the prescribed hand roles and then at most 5 mm of sampled overlap involving the hand. These remain simulation diagnostics. The native Hanoi policy had 100 official successes at every rate and zero qualifying physical events. That row offers no estimate of retention for a physical solution.

| External rate | Official | Task event | Also required roles | Also overlap screen | Packets | Event change vs 50 Hz, points (95% interval) |
|---|---:|---:|---:|---:|---:|---:|
| Reset only | 420 | 313 | 313 | 151 | 1,100 | -62.5 (-63.8 to -61.1) |
| 0.5 Hz | 766 | 639 | 554 | 257 | 8,808 | -32.8 (-34.2 to -31.5) |
| 1 Hz | 896 | 702 | 602 | 308 | 15,820 | -27.1 (-28.5 to -25.6) |
| 2 Hz | 915 | 814 | 714 | 406 | 30,565 | -16.9 (-17.9 to -15.8) |
| 5 Hz | 1,066 | 966 | 766 | 400 | 60,610 | -3.1 (-3.9 to -2.3) |
| 10 Hz | 1,100 | 1,000 | 800 | 400 | 114,405 | 0 observed, no discordance |
| 50 Hz | 1,100 | 1,000 | 800 | 453 | 568,357 | Reference |

Each row has 1,100 trials. For the equal-task average we resampled paired layouts within task 10,000 times. A zero-width resampling interval without discordance cannot establish equivalence. For the additional overlap screen the 10 Hz change was −4.82 percentage points (95% interval −5.73 to −3.91). The mouse had 100 verified displacement and click events at each rate, yet only 53 met the depth screen at 50 Hz and none at 10 Hz.

## Minimum tested budgets

For each endpoint, count the full-rate passes that still pass with fewer packets. Divide by the number of full-rate passes on exactly those layouts. New successes do not offset losses. We report both the point estimate and the smallest tested schedule whose one-sided exact lower confidence bound reaches the target, with error probability 0.05 divided by six schedules per task and endpoint. This protects the within-row choice. It does not guarantee simultaneous coverage across the benchmark. Preserving 100 out of 100 gives a lower bound of 95.33%.

| Task event | 90% lower-bound threshold | 95% lower-bound threshold |
|---|---:|---:|
| Water plant | 5 Hz | 5 Hz |
| Fold glasses | 1 Hz | 5 Hz |
| Click mouse | 0.5 Hz | 1 Hz |
| Pinch tongs | 0.5 Hz | 0.5 Hz |
| Pick bucket | Reset only | Reset only |
| Hammer nail | 10 Hz | 10 Hz |
| Microwave | Reset only | Reset only |
| Unlock tablet | 1 Hz | 1 Hz |
| Hanoi | Unavailable | Unavailable |
| Assembly | 5 Hz | 5 Hz |
| Photograph | 2 Hz | 2 Hz |

Bucket and microwave preserved every verified event with only initial external alignment. They still received live proprioception. Assembly moved from 0/100 at 2 Hz to 100/100 at 5 Hz. The hammer was the only loss at 5 Hz. Its counts went from 56 at 1 Hz down to 30 at 2 Hz and up to 66 at 5 Hz. More frequent samples can therefore give poorer results in the observed sweep. A registered analysis examines the age of a reading at a decision and the effect of random sampling phase. No threshold is a theoretical minimum or evidence about all independent discoveries. In particular, the design cannot resolve intermediate rates.

## Efficiency at matched outcomes

At 10 Hz the controllers used 114,405 packets versus 568,357 at 50 Hz. The same comparison took 567,560 versus 568,357 commands. The packet reduction does not imply a comparable CPU or dollar saving. At the verified-event level the hammer averaged 30 packets and 146.66 commands per completion at 10 Hz versus 146 packets and 146 commands at 50 Hz. At the measured means, 10 Hz costs less if an external packet costs more than 0.00569 command units. This illustration assumes identical unit charges and ignores development costs. The stricter overlap endpoint for the hammer has no reference passes.

We report observed packet and command costs per success under independent retries. A repeated failure on a fixed device violates this assumption. Pareto membership is descriptive on these starts. It does not guarantee that a chosen rate is optimal on new starts. The full sweep used 7,700 rollouts, 4,909,052 commands and 799,665 external packets. The sweep and independent accounting used 52,426.843 CPU seconds and 53,399 allocated core seconds. No GPU allocation or new API charge. Model usage and inherited discovery cost are separate.

## Open questions

Does the mouse result persist when checking all physics steps? Does the hammer result reflect sampling during a specific motion? The best test of generality is to run the same interventions on independently developed motors. The main sweep cannot distinguish an information requirement of the task from a dependency introduced by one program.

[Per-task counts, Wilson intervals and retention](../tables/dex11_frequency.csv) · [Point and confidence thresholds](../tables/dex11_retention.csv) · [Paired effects](../tables/dex11_frequency_summary.csv) · [Measured packets and timing](../tables/dex11_packet_cost.csv) · [Cost per success and trade-offs](../tables/dex11_packet_trade.csv) · [Compute](../tables/dex11_frequency_compute.csv)

## Random phase and planning

At 2 Hz the hammer program produced 25 verified strikes in 25 starts when the latest reading was less than five steps old at planning. It produced 5 in 75 otherwise. The difference was 93.3 percentage points (95% interval 77.8 to 97.1). [Timing analysis](dex11_phase.md)

## Mouse contact at 500 Hz

One frozen mouse program completed all 100 paired trials at both 50 Hz and 10 Hz. Checking every physics step, 52 full-rate trajectories and zero sparse trajectories stayed within 5 mm of simulated hand contact penetration. [Independent replay](dex11_depth_clock.md)
