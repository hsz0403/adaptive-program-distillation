# What survives program distillation?

[Advisor briefing](STATUS.md) · [Initial results](RESULTS.md) · [Scientific review](FINDINGS.md)

**Revised 30 December 2026 · Draft deadline 8 January 2027**

The original Finger evaluation is closed. Its weak target sensitivity and failed screens remain part of the record. Evaluate new programs on independent simulated devices. No paid inference or cloud rental is authorized.

| Window | Work and decision |
|---|---|
| First 24 hours | Screen DexJoCo 1 v1.1 on MuJoCo. Start with tongs and mouse, check four alternative tasks. Distinguish replay, recovery with known calibration and performance on new starts. Stop the initial investigation within one day. |
| 30–31 December | Re-score existing pools under six fixed rules. Repeat on fresh pools with identical budgets within each comparison. Freeze before independent evaluation. |
| 30 December–1 January | Run a source-only Codex pilot. Separate direct numerical judgments, an authored estimator and independent program writers with no labels, aligned, shuffled or corrupted labels. Record unavailable usage as unknown. |
| 1–3 January | Estimate same-device minus random-device reward as the primary endpoint. Include nearest, middle and farthest devices, population mean, reset, tuned fixed and classical identification. Report losses as well as gains. |
| 4–6 January | Assess novelty against program extraction, system identification, latent adaptation and policy transfer. Revisit cost at comparable quality. Allocate larger studies only if the target has credible recoverable loss. |
| 7–8 January | Audit experiments, uncertainty and resource ledgers. Assemble a private manuscript with complete ablations, including failed screens. |

## Questions for review

- Does the correct state improve on a population estimate, or does an incompatible state merely cause damage?
- Can a source reward tie hide information loss? Compare fidelity alone, simple and complexity-penalized mixtures, a fidelity constraint and a Pareto rule with reward alone.
- Is at least 0.05 normalized target reward recoverable? A replay effect alone cannot justify an autonomous policy claim.
