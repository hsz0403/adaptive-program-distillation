# Can fresh calibration replace persistent memory?

January 2, 2027 · RQ2 and RQ3 · Prospective paired study of a classical calibration routine on four frozen Heuristic Learning programs.

On 64 fresh devices across four tasks, a single table touch per episode improved completion with the required hand roles by 18.8 percentage points over the strongest fixed controls and 30.1 points over the same motion without its measurement. Mouse accounted for 39 of 48 extra completions over fixed controls. All 64 calibrated mouse runs exceeded 5 mm of sampled overlap. With the depth screen the pooled advantage fell to 5.9 points.

![Four task comparison of role-qualified outcomes and stricter overlap counts](../figures/dex11_touch.png)

## A shared error with a fresh scene for each task

We sampled 64 devices. Each device had an unknown vertical translation drawn uniformly between −10 and +10 mm. Its table, fixture and object pose measurements shared that error in all four tasks. Robot proprioception remained exact. A device contributed one independent new scene per task and seven paired conditions per scene. Selection of the four task programs, adjustments and analysis preceded the test. This artificial error models common sensor misregistration. It does not describe the measured distribution of a real camera.

One touch estimates the true surface from finger flexion and the hand's known geometry. The program estimates the shift from the disagreement with the measured surface and corrects subsequent height inputs. The measurement has no access to privileged contact labels. We used the same probe motion without its measurement as a sham, and with exact subsequent inputs to diagnose probe disruption. We verified matching probe commands and robot states for all three arms. Separate controls start immediately using raw data, a midpoint estimate based on admissible heights, a development-selected fixed adjustment, or exact heights.

The test counts official passes with a task-specific physical witness. Mouse and watering require the intended manipulation. Photography and Hanoi additionally require the relevant hand roles. Hanoi accepts verified cooperative transport. The depth screen separately excludes runs with more than 5 mm of sampled overlap anywhere, including self-contact. Neither witness certifies real-world performance.

| Task | Raw | Midpoint | Adjusted | Sham | Active | Exact after touch | Exact at start | Active mean error |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Mouse | 22 | 25 | 20 | 22 | 64 | 61 | 63 | 0.228 mm |
| Hanoi | 46 | 47 | 55 | 48 | 64 | 64 | 64 | 0.221 mm |
| Photograph | 45 | 47 | 64 | 45 | 64 | 64 | 64 | 0.210 mm |
| Watering | 64 | 64 | 64 | 64 | 64 | 64 | 64 | 0.210 mm |

Each entry counts successes out of 64, with a marginal 95% Wilson interval of 94.3% to 100% for 64/64. Devices are independent. Methods, tasks on the same device and successive actions are paired. Mean error is absolute. No program failed to execute.

## How much of the gain survives a stricter standard?

We resampled whole devices 20,000 times and weighted tasks equally. The fixed comparison takes the largest population success rate per task among raw, midpoint and adjusted variants. We recomputed the maximum within every resample. This comparison is sensitive to ties. It cannot choose a different program for each scene. We required observed gains over ten points and lower bounds above zero for both primary contrasts. Central 97.5% intervals protect the two-test family at 95% by Bonferroni.

| Active minus comparator | Official, points | With hand roles, points | Also depth screened, points |
|---|---:|---:|---:|
| Best fixed | +11.3 [8.2, 13.3] | **+18.8 [14.1, 23.0]** | +5.9 [2.7, 9.4] |
| Sham | +14.1 [10.9, 17.2] | **+30.1 [22.7, 37.9]** | +17.2 [12.1, 22.3] |

Both prespecified role comparisons passed. The other intervals are descriptive 95% intervals. Active had no losses on the role endpoint. The best fixed adjustment already attained 64/64 in photography and watering. In Hanoi the fixed adjustment passed 64/64 officially but only 55/64 with the hand checks. In mouse, 64/64 calibrated runs passed the task checks while 0/64 passed the additional depth screen. Even exact starting heights had 0/64 depth-screened mouse completions. The largest active overlap was 12.39 mm. A finger or hand can overlap itself without breaking the simulator's task metric. Prior [integration failures and selection](dex11_adaptation.md) remain in the development record.

## Stop decision and next test

Fresh calibration achieved 64/64 role-qualified completions on each task. No task met the registered condition for testing whether persistent memory improves success. Avoiding repeat probes is a separate efficiency question. The rule required at least 80% role-qualified success with exact starting heights and ten points or more of residual room above both fresh calibration and the strongest fixed controller. A point estimate at ceiling does not establish exact equality. The touch is a researcher-designed within-episode estimator. These four motors give no estimate of how often an independent agent discovers it.

The 1,792 evaluations used 1,086,917 commands and 11,870.5 simulation CPU seconds. Each active or sham probe took 239 commands (4.78 simulated seconds) inside the native horizon. Development used 95,520 commands in the earlier study. Neither allocated CPU time nor model access is economically free. In Hanoi mean duration was 611.84 commands with calibration and 370.91 with the best fixed alternative. Across new layouts under the same sensor error, can reuse save time at comparable task quality after charging for the first probe? A stale estimate may also cause harm. That question needs a separate design.

[Task rates and costs](../tables/dex11_touch_rates.csv) · [Paired differences, wins and losses](../tables/dex11_touch_difference.csv) · [Pooled contrasts](../tables/dex11_touch_pooled.csv) · [Memory stopping rule](../tables/dex11_touch_gate.csv)
