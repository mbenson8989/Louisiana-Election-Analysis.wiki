# Louisiana U.S. Senate Election Analysis — Home

> **Louisiana U.S. Senate races.** 2022 = U.S. Senate (Kennedy's seat), Nov 8, 2022 open ("jungle") election. 2026 = U.S. Senate (the Cassidy seat), Nov 3, 2026 general. **All 2026 figures are UNOFFICIAL.**


> **2026 closed party primaries:** 2026 was the first year Louisiana used closed party primaries for this U.S. Senate seat (Dem and Rep primaries May 16, 2026; party runoffs June 27, 2026). Incumbent Bill Cassidy finished third in the Republican primary; the Nov 3, 2026 general was a two-candidate race, "Jamie" Davis (DEM) vs Julia Letlow (REP). The 2022 race was a single open ballot with 13 candidates, 5 of them Democrats. This structural change matters for every 2022→2026 comparison below.

## What this is
A parish-by-parish reverse-factoring of the Louisiana **U.S. Senate** races of 2022 and 2026 (unofficial) across all 64 parishes. For each parish we compare the Democratic share of **ballots cast** with the Democratic share of **registered voters**, then ask how much of the 2022→2026 change in Democratic vote share is explained by the change in Democratic registration share, and what is left over (the residual).

**New: [Resources](Resources)** — graphics of the ten parishes with the largest anomalous Democratic surge, and a short Guarantee Clause explainer.

## Headline numbers (statewide)
| | 2022 U.S. Senate | 2026 U.S. Senate (UNOFFICIAL) |
|---|---|---|
| Democratic votes | 481,065 (5 Dem candidates combined) | 720,516 (Davis) |
| Total votes in the race | 1,383,290 | 1,466,982 |
| Ballots cast | 1,410,466 | 1,493,171 |
| Registered voters | 3,018,815 | 2,975,700 |
| Registered Democrats | 1,192,802 | 1,059,731 |
| Dem share of ballots cast | 34.1068% | 48.2541% |
| Dem registration share | 39.5123% | 35.6128% |
| Gap (vote share − reg share) | -5.4054 pp | 12.6413 pp |

Change in Dem registration share: **-3.8994 pp**. Expected change from that decline (Locked formula slope 0.9959): **-3.8834 pp**. Observed change in Dem vote share: **14.1473 pp**. Statewide residual: **18.0307 pp**.

Every parish lost Democratic registration share (0 of 64 gained) and every parish gained Democratic vote share (0 of 64 lost). Parish residuals range from 10.6822 to 24.0393 pp.

**Caveat:** much of the positive residual is likely structural. In 2022, 5 Democrats split the Democratic vote and 8 non-Democrats also drew votes on one open ballot. In 2026 the general had only two candidates after closed party primaries. The residual measures the change. It does not identify the cause.

## Integrity checks
* **Over-ballot check:** 0 parishes where votes in the race exceed ballots cast, and 0 where ballots cast exceed registered voters, in either year. See [Reverse-Math](Reverse-Math).
* **Two independent recompute passes:** 1,755 cells compared (65 rows × 27 columns), **0 mismatches** at 10 decimal places.

## Pages (reading order)
1. [Home](Home)
2. [Reverse-Math](Reverse-Math): definitions, full 64-parish table, over-ballot check, verification
3. [Locked-Louisiana-Formula](Locked-Louisiana-Formula): statewide fitted equation
4. [Floor-and-Ceiling](Floor-and-Ceiling): floor and ceiling parishes
5. [Graphs](Graphs)
6. [Resources](Resources): ten-parish anomalous-surge graphics and the Guarantee Clause

## Related
* Cedar County audit (Nebraska): https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit

## Data source
Louisiana Secretary of State only: voterportal.sos.la.gov election-results data files (race results by parish, the CSV export, and race-level voter statistics), plus electionstatistics.sos.la.gov monthly registration reports used as a cross-check. Raw files are kept untouched, with source URLs, download times and SHA-256 hashes in `raw/MANIFEST.jsonl`.
