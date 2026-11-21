# Locked-Louisiana-Formula — Louisiana U.S. Senate

> **Louisiana U.S. Senate races.** 2022 = U.S. Senate (Kennedy's seat), Nov 8, 2022 open ("jungle") election. 2026 = U.S. Senate (the Cassidy seat), Nov 3, 2026 general. **All 2026 figures are UNOFFICIAL.**


## The statewide fitted equation (locked)

**Dem vote share (%) = -12.0501 + 0.9959 × Dem registration share (%)**

Full precision: a = -12.0501013477, b = 0.9958938861, R² = 0.6942 (0.6942212084).

* **Method:** ordinary least squares, unweighted, one observation per parish (n = 64), fitted on the **2022 U.S. Senate** baseline (Dem share of ballots cast regressed on Dem registration share as of the election). The fit uses 2022 only, so the 2026 (unofficial) outcome being tested has no influence on it.
* **Use:** expected change in Dem vote share for a parish = b × (change in Dem registration share 2022→2026). Residual = observed change − expected change.
* **Interpretation:** b ≈ 1, so in 2022 each point of Dem registration share was worth about one point of Dem vote share. The intercept (≈ −12 pp) is the typical shortfall of Dem vote share below Dem registration share in the 2022 open election.

**Statewide application:** Δ Dem reg share = -3.8994 pp → expected change -3.8834 pp; observed 14.1473 pp; residual **18.0307 pp**.

## Share (surplus) form: S = m × (D/100) + b

The same fit written in the surplus form used on the other state pages:

* **S** = surplus = Dem share of ballots cast − Dem registration share, in percentage points (the parish gap G)
* **D** = Dem registration share, in percent (0–100 scale), not a headcount
* The fit is ordinary least squares across all 64 parishes, each parish weighted equally.

**Locked 2022 baseline, share form: S = -0.4106 × (D/100) + (-12.0501)**

* Multiplier m = -0.4106, offset b = -12.0501 pp. Full precision: m = -0.4106113850, b = -12.0501013477.
* Average absolute residual 5.4683 pp, residual SD 7.2161 pp, largest absolute residual 28.1299 pp. Share-form R² = 0.0000.
* This is the locked equation above, rewritten exactly: G = VS − RS, so m = (b<sub>VS</sub> − 1) × 100 and the offset is unchanged. Converting the published coefficients gives m = -0.4106, b = -12.0501. A fresh refit of S on D from the verified table gives the same values, and its 64 parish residuals match the vertical distances to the dashed line on [Graphs](Graphs) chart 1 to within 1e-9 pp.
* Why the R² values differ: the vote-share form has R² 0.6942 because vote share tracks registration share. The surplus barely depends on D (m ≈ −0.41 per 100 points of D), so its R² is near zero. The parish spread of S is mostly unrelated to D.

| Fit (S = m × (D/100) + b) | n | m | b | Avg abs residual | Residual SD | R² |
|---|---|---|---|---|---|---|
| **2022 (locked baseline)** | 64 | -0.4106 | -12.0501 | 5.4683 | 7.2161 | 0.0000 |
| 2026\* (unofficial) | 64 | 9.4578 | 2.5379 | 4.8741 | 6.1889 | 0.0292 |
| Pooled 2022 + 2026\* | 128 | -12.9155 | 1.6614 | 9.4840 | 11.2164 | 0.0167 |

\* 2026 = UNOFFICIAL. The 2026 line is the 2026 cross-section diagnostic below, rewritten in share form. These fit residuals are not the 2022→2026 residuals on [Reverse-Math](Reverse-Math), [Floor-and-Ceiling](Floor-and-Ceiling) and Graphs chart 2, which measure observed change minus expected change.

## Diagnostic fits (for reference; not locked)
| Fit | a | b | R² |
|---|---|---|---|
| 2026 cross-section (unofficial): VS26 = a + b·RS26 | 2.5379 | 1.0946 | 0.8012 |
| Change model: ΔVS = a + b·ΔRS | 16.5071 | 0.6788 | 0.1514 |
| Pooled 2022+2026 (n=128) | 1.6614 | 0.8708 | 0.4356 |

The change model's large intercept (+16.51 pp) and low R² show that most of the 2022→2026 movement is a statewide shift unrelated to registration change. That fits the move from a 13-candidate open ballot (2022) to a two-candidate general after the first closed party primaries (2026).

> **2026 closed party primaries:** 2026 was the first year Louisiana used closed party primaries for this U.S. Senate seat (Dem and Rep primaries May 16, 2026; party runoffs June 27, 2026). Incumbent Bill Cassidy finished third in the Republican primary; the Nov 3, 2026 general was a two-candidate race, "Jamie" Davis (DEM) vs Julia Letlow (REP). The 2022 race was a single open ballot with 13 candidates, 5 of them Democrats. This structural change matters for every 2022→2026 comparison below.

Related: [Cedar County audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
