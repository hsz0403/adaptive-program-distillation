# Can a frozen robot program keep learning?

Started December 31, 2026 at 04:58:18 UTC. Review at 16:58:18 UTC. Stop by January 1, 2027 at 04:58:18 UTC. Manuscript target January 8. This is a new campaign. Historical evaluation cohorts remain closed.

## First findings
 
**Update.** [Crossed height and placement](modular_adaptation.md) localized most of the replay effect to table-height mismatch. Same-height donors succeeded on 122/128 starts versus 53/128 with only height changed.

Across 64 new tongs starts, feedback succeeded 63 times. An exact own-start replay reproduced all milestones. Exchanging vertical motion between starts left 29 successes. Masking two readings still allowed 64 lifts but only 24 third pinches. The distinction between motor failures and calibration failures matters before interpreting any persistent state. On Spin, five robust controllers averaged .871 under clean offsets compared with .920 for informed correction and .030 for the unmodified motor. This is a difficult baseline for a claim of useful persistence.

| Investigation | Evidence and next decision |
|---|---|
| [Motor competence and modules](modular_adaptation.md) | X02, X04 and X05 complete. Separate independent motor and adaptation discovery underway. |
| [Continued updating](continual_adaptation.md) | X01 complete. Screen recoverability and compare with freezing after one support. |
| [Startup value](startup_memory.md) | Prospective windows specified. Independent replication pending. |
| [Discovery scaling](hl_scaling.md) | Initial five-minute sessions and one-minute checkpoints complete. Longer independent trajectories pending. |
| [Cross-task transfer](transfer_followup.md) | Original stopping decisions preserved. No new qualifying evidence yet. |
| [Economics](economic_analysis.md) | Initial worker costs measured. Model inference cost unknown. |
| [Prior work](literature_review.md) | Closest conflicts and baselines reviewed. |
| [Scientific review](scientific_review.md) | Mechanism, failure analysis and open decisions. |

## Evidence boundary

All current evidence on this page is exploratory development evidence. Independent fresh starts, groups of paired starts and independent discoveries answer different questions. Repeated episodes from one program do not demonstrate repeated discovery. Deployed programs receive observations and a step index. A bounded list of at most 128 numbers can persist across support episodes. A readout cannot write back. No outcome bit, score, hidden parameter or model call enters the policy. The simulator uses separate mount and network namespaces for development. Empty-context solvers share a host account and their editor confinement depends partly on instructions. This limits any absolute claim of isolation.

The primary alternative explanations are strong within-episode feedback, a single identification step and harmful memory mismatches. The upcoming tests will preserve failures, lock comparisons before opening independent data and distinguish inherited motor costs from incremental adaptation. No new cross-task or economic benefit has been established.

## Pilot milestone

[All ten initial discoveries](../tables/x24_discovery.csv) are sealed. [Paired pilot readouts](../tables/x24_pilot.csv) show strong cold performance for inherited modules and no continued updating in the first three new adaptive Spin programs. [Noisy calibration](continual_adaptation.md) can reduce estimation error while lowering reward. Further independent discoveries and a prospective startup test follow.
