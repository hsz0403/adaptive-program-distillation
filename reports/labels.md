# Does matching teacher labels to histories improve transfer?

[Advisor briefing](../STATUS.md) · [Source and target summaries](../tables/finger.csv) · **Source development and exploratory held-out comparison**

## Question and hypothesis

If the student learns the teacher’s device-specific information, correct labels should beat both no labels and an equally sized permutation. Reward on the source alone could overlook lost information.

## Design, controls and sample

A robust inverse dynamics estimator supplied the labels. Classical identification (SI) uses that estimator directly. We partitioned 16 training, eight validation and eight fidelity devices before constructing prefixes of 1, 3, 5 and 10 episodes. Each episode supplied the first 96 of 1,000 steps. We compared matched labels, whole-device permutations at matching history lengths, label-free normalization and a generic motion-statistics family.

Three randomized search batches each produced six candidates per family, 72 in total. Four proposals and two revisions per family were scored on six fresh spin starts per validation device. Only source reward selected the winner. The following differences use 48 new exchange pairs with 16 starts per device and 5,000 paired bootstrap draws, separately for each fit.

## Target reward and teacher fidelity

| Fit | Student to teacher mean absolute error | Matched minus unlabeled [95% interval] | Matched minus shuffled [95% interval] |
|---|---:|---:|---:|
| 1 | 0.0753 | +0.0107 [0.0005, 0.0210] | −0.0015 [−0.0075, 0.0039] |
| 2 | 0.0693 | +0.0085 [0.0014, 0.0154] | −0.0019 [−0.0108, 0.0069] |
| 3 | 0.0727 | +0.0084 [−0.0014, 0.0187] | −0.0016 [−0.0085, 0.0051] |

The teacher’s absolute gain error was 0.00159, compared with 0.07803 for a constant 0.85. These are descriptive fidelity averages over eight devices. Confidence intervals in the table quantify target-device uncertainty conditional on a fit.

## Interpretation, failures and costs

No matched fit beat the shuffled condition on average. The small gains over the unlabeled heuristic never reached 0.05. A strong structural prior and selection on source reward could suppress a label advantage. The three batches share the same devices and teacher. They do not represent three independent teachers.

Source collection and fitting used 13.90 and 65.68 event CPU seconds respectively. Evaluation is shared with the [Finger study](finger.md). Paid API and cloud charges were $0. No external strong teacher was used.

## Next experiment and review question

Compare source-reward selection with a fidelity constraint using the same candidate budget. Should fidelity be a hard eligibility rule or a second outcome reported alongside source utility?
