# Can finger noise reverse a feedback advantage?

January 2, 2027 · Heuristic Learning · RQ2 · Exploratory pilot

A tablet pilot found 8/8 strict passes with exact finger angles and 8/8 under either sign of constant 0.25 milliradian bias. With 0.25 milliradian frame noise the same controller passed 0/8. A fixed schedule passed 6/8 under every finger condition. A change in press timing alone is a poor proxy for failure.

![Tablet pilot strict outcomes and decision changes](../figures/dex11_precision_pilot.png)

## Why run fresh physics?

Our [recorded-path diagnostic](dex11_joint.md) found frequent changes in event timing. A small shift could be harmless. Here the measured finger angle changes throughout closed-loop execution, including any calculations outside timing. The two frozen engineering variants share a motor. One responds to the current finger reading and the other uses a previously selected calendar while retaining ordinary motion feedback.

Four new native layouts each had exact tablet measurements and a persistent tablet pose error. For each pair we tested exact right index angles, two signed constant errors and two levels of independent Gaussian frame noise. Standard normal draws were shared across levels, methods and tablet conditions within layout. All other sensors were unchanged. We verified inputs, replayed actions and retained all 80 trials. Strict success requires the native score, clean entry, continuous left support and a sampled depth screen of at most 5 mm. It cannot certify continuous collision geometry.

| Finger condition | Live native | Live strict | Fixed native | Fixed strict | Live timing changed |
| --- | ---: | ---: | ---: | ---: | ---: |
| Exact | 8 | 8 | 7 | 6 | 0 |
| Positive bias, 0.25 mrad | 8 | 8 | 7 | 6 | 7 |
| Negative bias, 0.25 mrad | 8 | 8 | 7 | 6 | 8 |
| Frame noise, 0.25 mrad | 0 | 0 | 7 | 6 | 8 |
| Frame noise, 0.50 mrad | 0 | 0 | 7 | 6 | 8 |

Every cell has eight observations. Four independent layouts contributed two trials each per condition. A larger test was locked before we read these pilot success counts. Within a single tablet condition a 95% Wilson interval for 4/4 is 51% to 100%, and for 0/4 it is 0% to 49%. The paired design and tiny sample make these outcomes useful for diagnosing a mechanism. Their magnitude needs replication.

## What failed?

The first live decision came early in all eight trials at each noise level. At the lower level none completed three timing events. At the higher level all eight did, yet none succeeded. Constant errors changed at least one decision on 15 of 16 paths without costing a single strict pass. This pattern suggests premature reactions could matter more than a small lag. A single noisy joint input can affect other geometry too. Neither the simulated white noise nor the static offset establishes hardware tolerance.

## Replication and scientific question

A change in timing under the smaller noise dose opened a registered 64-layout replication. The gate used no success scores. Its primary endpoint is the paired erosion of the live advantage over the fixed calendar under tablet bias. The decision requires at least 15 percentage points of erosion and a positive lower paired bootstrap limit. A separate development experiment asks whether conditioning the signal can reject premature reactions without delaying useful ones. How far should we trust feedback gains observed only on exact simulator proprioception?

The closed-loop pilot used 31,664 commands, 542.43 CPU seconds and 557 allocated core seconds including verification. No GPU allocation or additional paid model calls. Discovery costs are separate. Inference usage remains unknown.

[All conditions](../tables/dex11_precision_cells.csv) · [Pooled counts](../tables/dex11_precision_summary.csv) · [Costs](../tables/dex11_precision_costs.csv)
