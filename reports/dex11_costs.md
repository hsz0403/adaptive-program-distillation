# Discovery and execution costs

## Does competence require long deployment inference?

The deployed programs act without model calls. These are simulated, privileged state tasks with no direct comparison to models operating on images. We measure elapsed discovery, CPU and control time separately.

Across the 9 first frozen discoveries, agents submitted 205 batches covering 127 distinct source artifacts within tasks, 1,095 development episodes and 495,923 control steps. The workers recorded 5,435.4 CPU seconds. Time between request and worker start summed to 7,491.8 seconds, including scheduling and startup. Times sum across agents. The median observed interval through selection or last worker return was 35.5 minutes. These endpoints omit unrecorded reasoning outside the window.

The 28 verified evaluation batches shown in this release used 1,622,323 controls and 15,609.7 measured CPU seconds, including policy execution. No GPU or separately paid API service. Model inference usage and prices are unknown.

The controller-only median action times by task range from 63.8 to 657.8 microseconds. The largest task-level 95th percentile was 1404.9 microseconds. The control period is 20,000 microseconds. Actor latency excludes interprocess communication and physics. It does not bound worst-case latency.

The [discovery table](../tables/dex11_discovery_runs.csv) reports each independent first attempt. Distinct sources are counted by content. Normalized syntax trees ignore numerical constants. Neither count measures conceptual novelty. Candidate evaluation includes runs that failed physically. A simulator or execution error is separate from a missed goal. The table excludes unsubmitted drafts, incomplete sessions, engineering follow-ups and offline validation. Queue and setup time can absorb a substantial part of an agent's elapsed budget.

The [evaluation table](../tables/dex11_evaluations.csv) sums CPU and elapsed episode time by condition. It excludes queueing, later audits and analysis. A worker CPU second is a resource measure, not a monetary price. No performance-matched alternative or known model bill is available for a break-even estimate. We will compare paired candidate checkpoints and quantify how much discovery was spent after the first viable submission. Should future budgets separate solver time from waiting for a simulation slot?
