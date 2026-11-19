# Locked-Louisiana-Formula — Louisiana U.S. Senate

> **Louisiana U.S. Senate races.** 2022 = U.S. Senate (Kennedy's seat), Nov 8, 2022 open ("jungle") election. 2026 = U.S. Senate (the Cassidy seat), Nov 3, 2026 general. **All 2026 figures are UNOFFICIAL.**


## The statewide fitted equation (locked)

**Dem vote share (%) = -12.0501 + 0.9959 × Dem registration share (%)**

Full precision: a = -12.0501013477, b = 0.9958938861, R² = 0.6942 (0.6942212084).

* **Method:** ordinary least squares, unweighted, one observation per parish (n = 64), fitted on the **2022 U.S. Senate** baseline (Dem share of ballots cast regressed on Dem registration share as of the election). The fit uses 2022 only, so the 2026 (unofficial) outcome being tested has no influence on it.
* **Use:** expected change in Dem vote share for a parish = b × (change in Dem registration share 2022→2026). Residual = observed change − expected change.
* **Interpretation:** b ≈ 1, so in 2022 each point of Dem registration share was worth about one point of Dem vote share. The intercept (≈ −12 pp) is the typical shortfall of Dem vote share below Dem registration share in the 2022 open election.

**Statewide application:** Δ Dem reg share = -3.8994 pp → expected change -3.8834 pp; observed 14.1473 pp; residual **18.0307 pp**.

## Diagnostic fits (for reference; not locked)
| Fit | a | b | R² |
|---|---|---|---|
| 2026 cross-section (unofficial): VS26 = a + b·RS26 | 2.5379 | 1.0946 | 0.8012 |
| Change model: ΔVS = a + b·ΔRS | 16.5071 | 0.6788 | 0.1514 |
| Pooled 2022+2026 (n=128) | 1.6614 | 0.8708 | 0.4356 |

The change model's large intercept (+16.51 pp) and low R² show that most of the 2022→2026 movement is a statewide shift unrelated to registration change. That fits the move from a 13-candidate open ballot (2022) to a two-candidate general after the first closed party primaries (2026).

> **2026 closed party primaries:** 2026 was the first year Louisiana used closed party primaries for this U.S. Senate seat (Dem and Rep primaries May 16, 2026; party runoffs June 27, 2026). Incumbent Bill Cassidy finished third in the Republican primary; the Nov 3, 2026 general was a two-candidate race, "Jamie" Davis (DEM) vs Julia Letlow (REP). The 2022 race was a single open ballot with 13 candidates, 5 of them Democrats. This structural change matters for every 2022→2026 comparison below.

Related: [Cedar County audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
