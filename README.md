# Compile Once, Adapt Many?
### Testing What Robot Programs Transfer Without Model Calls

**[Start with the advisor briefing](STATUS.md)** · [Experiment index](EXPERIMENTS.md) · [Results](RESULTS.md) · [Costs](COSTS.md)

Can a robot learn something about a particular device while doing one job, then use it on a different job without another model call?

In a held-out simulation, calibration improved the source task by **0.1044** over a cold start. Swapping in another device’s memory reduced that advantage to **0.0093**. On the target task, correct memory and swapped memory performed similarly. The experiment separates the benefit of a better default from the benefit of remembering a particular device.

![Target reward and paired differences with 95% intervals](figures/transfer.png)

The left panel compares the first student with each control. Positive differences favor the student. On the right, both approaches have the same total simulated interaction time.

This dashboard shares aggregate evidence from simulation. The main teacher used classical system identification. A strong external model and physical hardware remain untested.

[Findings](FINDINGS.md) · [Research log](RESEARCH_LOG.md) · [Roadmap](ROADMAP.md)
