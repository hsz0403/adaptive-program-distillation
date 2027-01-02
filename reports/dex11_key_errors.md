# Why a steadier tablet can still reject an entry

January 2, 2027 UTC · Heuristic Learning · RQ2 · Retrospective event reconstruction

All 66 tablet failures after a push began with a correct press of 1. The same fingertip lost contact and pressed 1 again. Reconstructing the emitted keys and the nonpositive-distance contacts independently gave identical event sequences for all 1,500 tablet trials.

One program repeated the digit in 50/50 trials with both arms active under a negative-direction push. Another repeated it in 16/50 with the second arm neutral. The gap in the first program always lasted two sampled ticks. No other program failed.

![Number of absent contact samples between the first and second press, by failing program](../figures/dex11_repeat_keys.png)

## Which event ended the episode?

The [second-arm study](dex11_stabilization.md) measured less tablet movement under a push with the second hand active. Completion differed across controllers. An error could reflect a press of an adjacent button, a gap followed by a second press of the correct button, a simultaneous press, a timeout or a mismatch between physical contact and the benchmark's event counter. We examined all five tablet programs, both arm settings, both force directions and unpushed controls on all 50 layouts. These are the same starts as the original study.

We reconstructed the contact sequence of the four eligible fingertips and the ten keys at 50 Hz. The benchmark registers a new event when a key becomes active after being inactive. We separately decoded contacts at nonpositive separation. Both decodings agreed about the keys, onset samples and fingers on all trials. The 1,434 successful episodes began with the requested sequence. All 66 failures produced two distinct presses of the first key. There were no simultaneous key onsets in these failures. The second event was physically present under both definitions. We kept the official outcomes.

| Negative horizontal push | Repeats with both arms | Repeats with neutral left | Gap in failed trials | Median displacement at failure |
|---|---:|---:|---:|---:|
| E106 | 50/50 | 0/50 | 2 samples | 1.18 mm |
| E115 | 0/50 | 16/50 | 2 to 6 samples | 19.50 mm |
| Other three programs | 0/150 | 0/150 | No repeat | Unavailable |

The first observed recurrence followed a gap of at least two samples. The control tick lasts 20 ms. Exact separation duration between ticks is unknown. All 66 failures ended 7 to 11 actions after pulse onset. We evaluated displacement against the paired unpushed trajectory in the same arm condition at that time. The two displacement medians condition on failure and different controllers. They do not estimate how much motion is safe.

Wilson 95% intervals across layouts are 92.9 to 100% for 50/50 and 20.8 to 45.8% for 16/50. These intervals describe the selected cells. The 66 failures come from two programs and cannot be treated as independent discoveries. Every failed trial had a detectable right-command difference from its paired control one tick after the force started. No left-command difference above the same numerical tolerance preceded failure. A servo can still react while its high-level command is unchanged.

## Does impact timing matter?

These two conditions were identified from the earlier results. The recurrences explain how the benchmark registered each failure. Their cause requires a separate intervention. A fresh study shifts the force by 40 or 120 ms in either direction and retains the original timing and unpushed control. The preregistered comparison contrasts the repeat rate at the original timing with the average rate at both 120 ms offsets for E106 with both arms. We will also report all five programs. Should recovery be studied with an independently specified retry protocol in addition to the native task, which terminates on the first incorrect entry?

## Resources and audit

This retrospective contact check used existing trajectories only. A naming conflict in the first audit stopped it before the data were read. The separately versioned correction kept the same inputs and rules. Both attempts together cost 8.80 CPU seconds and 21 allocated core seconds. No new simulation, GPU or paid API call. Earlier generation costs remain separate and model usage is unknown.

[All 30 conditions](../tables/dex11_repeat_keys.csv) · [Gap counts](../tables/dex11_repeat_gaps.csv) · [Audit cost](../tables/dex11_repeat_cost.csv) · [Original intervention](dex11_stabilization.md)
