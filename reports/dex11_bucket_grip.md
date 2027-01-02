# Why did tightening the grasp fail?

January 2, 2027 · RQ2 and RQ3 · Development evidence

Increasing grip pressure on a 25% heavier simulated carton reduced late contact depth. The hand then exceeded the same 5 mm limit earlier. Reducing pressure at the first fingertip moved the early peak to another finger in all 18 final development trials. All 18 final attempts passed the official bucket task and physical delivery check. Zero passed the added hand contact screen at either 50 or 500 Hz. No revision advanced to independent testing.

![Carton displacement by mass and hand overlap before and after lifting](../figures/dex11_bucket_grip.png)

## What changed before the first contact with the bucket?

The [earlier independent intervention](dex11_contact_sampling.md) saw 45 of 48 hand overlaps above 5 mm after an isolated 25% increase in carton mass, versus none at nominal mass. Every case delivered its carton. If the heavier object moved inside the grasp, observing the motion or tightening the grasp might prevent problems during placement. A competing explanation was a badly timed release.

On six new matched layouts, the mean carton coordinate along the hand's local vertical axis was 142.0 mm at nominal mass and 167.8 mm at higher mass at motion phase 235, around command 173. The hand still touched every carton and none had reached the bucket. This measurement uses the object origin in the rotating hand frame. It can reflect rotation, compliance and slip. It does not measure pure vertical sliding. The gap precedes placement and cannot be explained by release timing alone.

## What did the engineering search find?

We tested 20 distinct programs including the inherited controller, in five rounds of six, five, four, four and three new layouts. Each round paired all revisions with 0.75, 1 and 1.25 times nominal carton mass on each layout. Bucket and handle variations stayed matched within layout. The intervention changes mass only for the carton, keeping inertia fixed. These are custom stresses. No implementation received hidden mass, contact data, evaluator state or test feedback.

| Development round | Changes tested | Attempts | Official and delivery witness | Also within 5 mm at 50 Hz |
|---|---|---:|---:|---:|
| 1 | Timing, grip, height and transit | 90 | 90 | 53 |
| 2 | Lift speed, initial closure and reach | 90 | 73 | 52 |
| 3 | Measured slip, fixed displacement, height and bounded closure | 48 | 48 | 24 |
| 4 | Three intermediate grip pressures | 36 | 36 | 3 |
| 5 | Redistribute pressure between fingers | 18 | 18 | 0 |

Rows are search records with repeated layouts. The later rounds pursued a difficult failure and used new layouts. These totals do not estimate a decline in generalization. [All 60 revision and mass cells](../tables/dex11_bucket_search.csv) include per-cell Wilson 95% intervals. A zero on three layouts still allows an upper limit of 56.1%. We make no inferential comparison across the searched revisions.

Two slower lifts on the same heavy layout reached the horizon without loading the bucket. Both stayed under the overlap limit. An aggressive grip also produced 15 invalid commands outside a thumb joint bound. Re-executing the program reproduced all 15 violations. All remain failures. No action was silently clipped.

## Did the late correction help?

For four paired heavy layouts in round three the median late peak was 13.62 mm under measured displacement compensation and 5.03 mm with stronger bounded closure. Their median early peaks were 4.17 and 5.41 mm. Early means before action 160. The final two revisions relieved the index finger either briefly or throughout the grasp. The ring finger then had the largest early overlap in all 18 trials across the three masses. A full-rate replay preserved all 26 contact-screen failures examined. This subset was deliberately chosen to check the mechanism. It cannot estimate the rate of missed peaks across the search.

This was a supervised search on one inherited Heuristic Learning (HL) motor. The contact threshold measures a numerical property of simulated geometry. Neither a hardware safety claim nor evidence for persistent adaptation follows. The last round required three passes at every mass and a maximum depth below 4.95 mm to progress. Neither candidate qualified. The evidence argues against this particular grip adjustment. A different load distribution, contact model or grasp might still work.

## Cost and review

The bucket search used 145,247 simulation commands across 282 attempted trials and 13,750 more commands to verify 26 saved action sequences. Total use was 158,997 of 160,000 commands, 1,468.08 CPU seconds and 1,550 allocated core seconds across 29 workers. Costs include failures and verification. Original discovery is separate. Model usage and its monetary equivalent are unknown. No new paid services or GPU allocation.

Should this diagnostic prioritize peak overlap, its duration or measured contact force? A useful next test would compare a different grasp with the same actuator and observation budgets, using an independent contact model before interpreting a 0.2 mm change. The present search is closed.

[Motion by phase](../tables/dex11_bucket_slippage.csv) · [Physics replay](../tables/dex11_bucket_contact.csv) · [Compute](../tables/dex11_bucket_usage.csv)
