# When could calibration reuse pay?

[Advisor briefing](../STATUS.md) · [Cost ledger](../COSTS.md) · [Scenario grid](../tables/costs.csv) · **Modeled deployment**

## Question and hypothesis

Reusing an existing history could avoid target interactions. We would claim savings only if the student costs less and its one-sided 95% lower reward bound exceeds −0.02 against direct calibration.

## Design and controls

We used the same 48 in-distribution device pairs, 16 starts per device and matched execution times. We compared cold and tuned fixed controls, classical identification, three teacher-label conditions, generic features and five direct target episodes. Both calibration tasks take 20 simulated seconds per episode. Existing source histories incur handling and extraction costs. Dedicated histories include five additional simulations.

With $D$ devices, $N$ attempts each, build cost $F$, per-device calibration cost $A$, per-attempt cost $S$, failure loss $L$ and success probability $p$, the expected cost per success is

$$C=\\frac{F+D A+D N(S+(1-p)L)}{D N p}.$$

The success indicator is episode mean reward at least 0.20. Continuous reward remains the quality endpoint. Build costs include rejected candidates and selection. Shared controller design and evaluation are excluded. We modeled 1, 10 and 100 devices with 1, 10, 100 or 1,000 attempts each, a warm process, $0.05 per CPU hour and failure penalties of zero or $0.001. Paired intervals resample device groups 5,000 times and hold build cost fixed.

## Estimates at 100 devices and 100 attempts

Values are hypothetical microdollars per success, with no extra failure penalty.

| Method | Existing logs [95% interval] | Dedicated collection [95% interval] |
|---|---:|---:|
| Student | 0.537 [0.489, 0.593] | 0.562 [0.512, 0.620] |
| Classical identification | 0.415 [0.379, 0.455] | 0.437 [0.400, 0.480] |
| Direct target calibration | 0.443 [0.405, 0.485] | 0.443 [0.405, 0.485] |

![Cost sensitivity by reuse count](../figures/cost.png)

## Interpretation, costs and limits

The primary student lost 0.0240 reward against direct calibration. Its one-sided 95% lower bound was −0.0346. It failed noninferiority. We found no student break-even against direct calibration at the modeled device counts. The measured build proxy was 21.46 CPU seconds for this student versus 0.89 for direct calibration. Research evaluation used 1,407.61 event CPU seconds, shared with the main study. Actual incremental API and cloud charges were $0. Labor, storage, physical resets and provider pricing remain unknown. No inference-service or per-device model-rewrite cost was measured.

## Next experiment and review question

Collect service-level latency and reset costs on a specified deployment platform. Is the 0.20 threshold operationally meaningful, or should economic evaluation require a minimum sustained interval at the target?
