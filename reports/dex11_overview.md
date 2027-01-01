# How far can heuristic learning go in dexterous manipulation?

## 1 January 2027 · First frozen scores

Can an independent coding agent discover reliable contact-rich manipulation given object poses and a simulator? We expect that access to state can improve geometric alignment. Whether this translates to reliable tool use and two-hand coordination remains open. This campaign follows the completed adaptation study. It has a separate 24-hour window starting at 16:01:43 UTC.

### Simulator preflight

We tested whether randomized resets change the state, repeated starts reproduce the observed trajectory and an inactive hand can accidentally score. Each native task received two distinct randomized starts and one repeat. We held the initial robot configuration within the command bounds. All **11 of 11** tasks varied across starts and reproduced the recorded trace on the repeat. None of the 33 runs scored, including the 11 repeats. These are deterministic engineering checks. Two distinct starts per task cannot establish a small false-positive rate. No policy confidence interval is warranted here.

The checks took 38,700 controls and 289.0 measured CPU seconds. Measured per-worker rates ranged from 96.5 to 340.0 controls per second, excluding environment setup. These figures exclude discovery and policy messaging. The first loader failed before simulation because of an optional training dependency. Direct instantiation of the native task classes resolved it. No GPU or paid API was used. Inference costs are unknown.

### Discovery status

All 11 first-pass assignments have started. Nine development selections are frozen. Mouse and tongs are in development. Five of 11 tasks have verified nominal results. Each scored 100/100 on held-out starts and 100/100 under native dynamics randomization. The 95% Wilson interval for each proportion is 96.3% to 100%. Physical audits and independent discovery replications remain open.

The assembly policy uses one active hand. Its native score cannot establish coordinated two-hand manipulation. Exact object poses and limited reset variation could explain strong performance. Audit motion and contacts, complete the remaining blind evaluations, then challenge the same frozen policies with decoupled dynamics, pose errors and feedback interventions.

[First blind scores](dex11_capability_frontier.md) · [Task registry](dex11_task_registry.md) · [Protocol](dex11_protocol.md) · [Throughput](../tables/dex11_preflight.csv) · [Results matrix](../tables/dex11_main_results.csv)
