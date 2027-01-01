# Prospective evaluation protocol

## Study population and comparison

DexJoCo v1.1.0 at revision b051b5d9 with MuJoCo 3.4.0. Headless, privileged state observations, official stochastic resets, native action limits and horizons. Absolute commands have the same arm layout as the robot observation. Both arms must supply valid quaternions. Report native success separately from physical audit outcomes. Episode termination alone never counts as success.

Track A measures controlled discovery from scratch. First-pass budgets are 3,600 elapsed seconds and up to 80,000 action commands per session, including iteration. Separate solver contexts see only task materials, nominal geometry and their development trajectories. Contact diagnostics are available after development rollouts. Native stopping times can be visible. Official scores are withheld. Context separation is procedural on a shared filesystem. Track B permits inherited engineering with explicit ancestry and separate costs. Neither track permits demonstrations, neural policies or runtime model calls.

## Primary endpoint and exclusions

Freeze each development-selected artifact and dependencies before drawing fresh blind starts. Primary outcome is the fraction of native successes on 100 independent nominal starts per main policy. Include all discovery failures in the attempt denominator. Invalid actions and controller crashes count as failures. Infrastructure failures require a documented identical rerun. Do not replace difficult starts or select among policies by blind results. Report two-sided 95% Wilson intervals per controller and paired start bootstrap intervals for matched comparisons. Show individual discoveries, avoiding inference about agent variability from a single discovery. Treat secondary contrasts as exploratory. Report coverage at one verified completion and at 10%, 50%, 80%, 90% and 95% native reliability, with missing tasks explicit.

## Stress tests and review

Retain native dynamics randomization and separately audit independent physical randomization at matched geometry. Compare modest pose errors, feedback interventions and displacement recovery where physically valid. Audit object motion, contacts, both hands and task sequence using evaluator-only traces. A high nominal score alone establishes neither feedback dependence nor adaptation. Reserve adaptation for capable controllers with recoverable degradation. Track elapsed time, CPU, interactions, policy size and latency. Unavailable inference bills remain unknown.
