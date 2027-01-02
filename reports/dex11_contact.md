# Which changes survive a physical audit?

January 2, 2027 · RQ2 · Two prespecified engineering studies in bimanual manipulation.

Two changes to a frozen tablet controller increased audited completion from 29/160 to 118/160 under pose errors. The paired gain was 55.6 percentage points (95% interval 47.5 to 63.1). All 160 revised runs passed the official test, but 42 failed continuous left-hand support. On a custom Hanoi test, the same program passed all 156 legal manipulation checks with mass changes alone or sensor bias alone. With both changes together it passed 151/156. The 3.2-point drop fell short of the registered ten-point threshold.

These are engineering follow-ups to previously discovered Heuristic Learning programs. The intervals cover new starts conditional on one controller family per task. No deployment-time code revision or persistent learning occurred.

## Can a frozen program compensate for a noisy estimate of key contact?

The [earlier tablet study](dex11_tablet.md) left a design question. A controller planning presses from the apparent key surface could stop short or repeatedly press a key. We investigated whether measured finger motion supplies a useful cue and whether a longer stroke is needed to elicit that cue. A coding agent made the changes offline. The deployed program retained measured robot state and noisy tablet observations, without pressure sensors, privileged contact flags or model calls.

![Separate tablet completion under persistent bias and temporal noise, with official and physical counts](../figures/dex11_contact.png)

The development gate selected the combination after 24 of 27 qualified trajectories, compared with 12 of 27 for the smoothed baseline. We then froze all four combinations with the same pose smoothing and evaluated them on 80 new matched starts. Each had a clean run, persistent pose errors of 1 mm and 1 degree, and fresh errors of the same magnitude at each control step. Robot measurements remained exact. We counted all 960 runs. A physical pass required native success, ordered key contacts, continuous left support and no sampled contact deeper than 5 mm.

| Offline revision | Clean physical /80 | Persistent bias /80 | Stepwise noise /80 | Perturbed official /160 | Perturbed physical /160 |
|---|---:|---:|---:|---:|---:|
| Smoothed baseline | 80 | 4 | 25 | 52 | 29 |
| Longer stroke | 80 | 15 | 21 | 74 | 36 |
| Finger response | 80 | 38 | 43 | 108 | 81 |
| Both | 80 | 62 | 56 | 160 | 118 |

The primary analysis averaged each start's two perturbed runs and resampled 80 whole starts 10,000 times. The combination improved 66, harmed two and tied on 12. It cleared the prespecified 30-point improvement threshold with a positive lower limit and no observed clean decline. Observed clean performance is a finite sample. Decision replay on the first five starts of all twelve cells agreed with a separate reconstruction in all 60 trials.

The exploratory interaction was +18.75 points (pointwise 95% interval 6.25 to 31.25). Greater stroke depth alone gained 4.4 points with an interval crossing zero. The combined change gained 23.1 points over finger response alone. The data support the combination, yet inertial finger motion or a predictable stroke calendar could explain the timing benefit. The next experiment compares the live decision with a development-selected clock and release times borrowed from another episode. The left-hand failure remains unresolved.

[Conditions and Wilson intervals](../tables/dex11_contact_tablet.csv) · [Paired contrasts](../tables/dex11_contact_contrasts.csv) · [Where official passes were lost](../tables/dex11_contact_interactions.csv)

## Do two individually tolerated shifts interact in Hanoi?

This is a custom extension of the [three-disk manipulation study](dex11_hanoi.md). We kept the earlier clearance revision and every unfinished legal disk arrangement. Each arrangement received six fresh translated scenes and one board rotation in each two-degree band spanning −6 to +6 degrees. The 26 arrangements are fixed. All five arms on each layout shared initial positions. Each test retained native control, action bounds, task horizon and termination. An independent stream generated disk mass factors between 0.75 and 1.25 under the installed mass convention with unchanged inertia. The persistent observation intervention applied 1 mm and 1 degree to the base and disks. The noise comparator redrew errors every step. We verified body masses, observation packets, initial geometry and table margins.

| Custom condition | Native /156 | Legal and coordinated /156 | Shortest supported route /156 |
|---|---:|---:|---:|
| Clean | 156 | 156 | 156 |
| Disk masses | 156 | 156 | 156 |
| Persistent bias | 156 | 156 | 156 |
| Both | 152 | 151 | 151 |
| Stepwise noise | 156 | 156 | 156 |

We required native completion, a legal sequence of movements with post clearance, a seated goal and bilateral hand contact during at least 95% of each free crossing. We also checked other disk motion, support and contact depth. Four of the five strict failures exceeded the 5 mm contact screen, including one native success. Two trajectories had a disk touch the table. Failure labels can overlap.

The primary difference between both shifts and clean was −3.21 points (95% interval −5.77 to −0.64). We resampled the six matched starts within each arrangement 10,000 times. This descriptive interval mixes the angular bands. It does not quantify variation across new puzzle families or discoveries. Other single shifts produced no observed strict failure. We do not infer universal robustness from those zeros.

After inspecting failures we identified a subgroup requiring at least five moves with smallest disk mass above 1.18 times nominal. All five failures were among those 17 starts. This observation motivated an already locked study that changes the smallest disk mass separately. The subgroup was defined after evaluation and cannot establish causation.

[By arrangement and condition](../tables/dex11_puzzle_joint.csv) · [Paired estimates](../tables/dex11_puzzle_pairs.csv) · [Exploratory failure groups](../tables/dex11_puzzle_factors.csv)

## Verification, costs and open questions

A separate analysis checked terminal traces and contact depth, reconstructed tablet role scores and verified successful puzzle paths against a second legal-move graph. A new set of 20,000 paired resamples recovered the same point estimates. The tablet interval was 47.5 to 63.8 points. The puzzle interval was unchanged at the displayed precision. This is a computational check on the same data. Each study had one primary contrast. Other intervals are pointwise.

Tablet engineering used 58,346 development commands in 165 trials beyond the inherited motor and filtering studies. The 960 test trials used 445,082 commands, 5,890.14 CPU seconds and 39.38 more for scoring. The 780 puzzle trials used 660,751 commands, 10,644.17 CPU seconds and 64.19 more for scoring. An additional check of the same 1,740 trials used 25.52 CPU seconds. Inherited exploration, queue time and unobserved model costs are separate. No GPU or separately billed model use in these experiments. [Reanalysis](../tables/dex11_contact_checks.csv) · [Compute](../tables/dex11_contact_costs.csv)

For scientific review, should a benchmark pass without continuous support be reported as partial bimanual competence? Can a fixed timing control explain the finger result, and is the apparent mass interaction concentrated in a particular movement or in accumulated manipulation risk?
