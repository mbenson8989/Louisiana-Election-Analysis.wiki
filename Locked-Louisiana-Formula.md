# Locked Louisiana Formula

> **\*2026 figures are unofficial.** U.S. Senate races: 2022 = U.S. Senate (Kennedy's seat), Nov 8, 2022 open election; 2026\* = U.S. Senate (the Cassidy seat), Nov 3, 2026 general. Votes are votes for the Democratic candidate(s), not a count of registered Democrats who voted. Registration is the Louisiana Secretary of State race-level voter roll for each election (book closing). These pages measure a pattern; they make no claim about intent, fraud or cause.

> **2026 closed party primaries:** 2026 was the first year Louisiana used closed party primaries for this U.S. Senate seat (party primaries May 16, 2026; party runoffs June 27, 2026). Incumbent Bill Cassidy finished third in the Republican primary, and the Nov 3, 2026 general was a two-candidate race, "Jamie" Davis (DEM) vs Julia Letlow (REP). The 2022 race was a single open ballot with 13 candidates, 5 of them Democrats. This structural change matters for every 2022→2026 comparison on this page.

## The equation

- **V** (Democratic vote share) = Democratic U.S. Senate votes (all DEM candidates) ÷ total ballots cast in the parish × 100
- **R** (Democratic registration share) = Democratic registered voters ÷ total registered voters × 100 (SOS race-level voter roll)
- **G** = V − R
- **ΔG** = G(2026\*) − G(2022) = (V2026 − V2022) − (R2026 − R2022)
- **Residual step (registration-loss subtraction):** residual = (V2026 − V2022) − 0.9959 × (R2026 − R2022). The 0.9959 is the slope of the 2022 parish fit (see [Louisiana supplementary fits](#louisiana-supplementary-fits)). Because the slope is almost 1, the residual is almost the same as ΔG.
- **Gap in votes:** D2026 − D2022 × (RegDem2026 ÷ RegDem2022)

Louisiana uses total ballots cast as the denominator; Nebraska uses the race total. V uses the letter that Nebraska's page writes as S, so that S can stand for the surplus below.

## Louisiana's equation in final form

### Surplus Equation (Louisiana statewide constant)

**Surplus Equation: S = −0.4106 × (D/100) − 12.0501**

Where:
- S = Surplus, expressed in percentage points: Democratic share of ballots cast − Democratic registration share (the parish G)
- D = Democratic registration share, as a percent of total registration (0–100 scale), not a headcount of registered Democrats
- −0.4106 = Multiplier coefficient
- −12.0501 = Constant offset, in percentage points

Louisiana's multiplier and offset come from Louisiana data only: an ordinary least-squares fit of S on D/100 across all 64 parishes (each parish weighted equally), using the 2022 U.S. Senate baseline. Average absolute residual 5.4683 pp; residual SD 7.2161 pp; R² 0.0000. D is defined the same way as on the Nebraska, Kansas, South Dakota, Texas and South Carolina pages: the Democratic share of registration in percent.

### Parish-level ΔG

**ΔG = (V2026 − V2022) − (R2026 − R2022)**

Tensas Parish (the top ceiling parish) plugged in:

**ΔG = (60.0870\* − 39.8383) − (55.8927 − 59.6989) = 20.2487\* − (−3.8062) = +24.0549\***

(Shown to 4 decimals so the terms add up exactly; to 2 decimals, Tensas's ΔG is +24.05\*.)

V is the Democratic share of total ballots cast in the parish. R is the Democratic registration share of the SOS race-level voter roll for each election.

## Blank template

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic U.S. Senate votes (all DEM candidates) | ______ | ______ |
| 2 | Total ballots cast | ______ | ______ |
| 3 | V = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic registered voters (SOS race-level voter roll) | ______ | ______ |
| 5 | Total registered voters (SOS race-level voter roll) | ______ | ______ |
| 6 | R = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 | | ______ |
| 9 | Registration-share change = R 2026 − R 2022 | | ______ |
| 10 | Did Democratic registration fall? (line 4: 2026 < 2022) | | Yes / No |
| 11 | If yes: residual = (V2026 − V2022) − 0.9959 × line 9 | | ______ |
| 12 | Gap in votes = D2026 − D2022 × (line 4 2026 ÷ line 4 2022) | | ______ |

**All 64 Louisiana parishes lost registered Democrats** (line 4 is lower in 2026 than in 2022 in every parish), so every parish runs line 11. Louisiana has no non-loss parishes.

## Rules for using this formula

1. **If a parish lost Democratic registration, you must run the residual step (line 11).** In Louisiana that is all 64 parishes.
2. **The starting point is different in every state. Don't assume Nebraska's numbers carry over.** Louisiana's statewide G went from −5.41 (2022) to +12.64\* (2026\*). Compare parishes against Louisiana's own range, not against Nebraska's figures.
3. **Always pull out the ceiling and floor parishes.** Louisiana defines them as the five highest and five lowest residuals. Ceiling: Tensas (+24.04\*), Evangeline (+23.44\*), St. Bernard (+23.13\*), Franklin (+22.87\*), Red River (+22.71\*). Floor: Orleans (+10.68\*), West Feliciana (+13.04\*), East Feliciana (+14.41\*), Cameron (+14.56\*), Beauregard (+14.78\*). Every Louisiana residual is positive, so "floor" means the smallest gain, not a decline. See [Floor-and-Ceiling](Floor-and-Ceiling) and [Graphs](Graphs).

**Terms used in this wiki:**
- **Ceiling parishes**: the five highest residuals (Tensas, Evangeline, St. Bernard, Franklin, Red River).
- **Floor parishes**: the five lowest residuals (Orleans, West Feliciana, East Feliciana, Cameron, Beauregard).
- **Non-loss parishes**: none in Louisiana.

## Worked example: Louisiana statewide

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic U.S. Senate votes | 481,065 | 720,516* |
| 2 | Total ballots cast | 1,410,466 | 1,493,171* |
| 3 | V | 34.11 | 48.25* |
| 4 | Democratic registered | 1,192,802 | 1,059,731 |
| 5 | Total registered | 3,018,815 | 2,975,700 |
| 6 | R | 39.51 | 35.61 |
| 7 | G | −5.41 | +12.64* |
| 8 | ΔG | | +18.05* |
| 9 | Registration-share change | | −3.90 |
| 10 | Registration fell? | | Yes |
| 11 | Residual | | +18.03* |
| 12 | Gap in votes | | +293,119* |

## Louisiana supplementary fits

These fits don't appear on Nebraska's page. They are kept here for reference only and are not part of the locked equation above.

- **Vote-share form (2022, the source of the line 11 slope):** V = -12.0501 + 0.9959 × R, R² 0.6942 (OLS, n = 64). The surplus form above is the same fit rewritten: multiplier = (0.9959 − 1) × 100, offset unchanged. The R² is high here because V tracks R; in surplus form S barely moves with D, so its R² is near zero.

| Fit (S = m × (D/100) + b) | n | m | b | Avg abs residual | Residual SD | R² |
|---|---|---|---|---|---|---|
| 2022 (locked) | 64 | -0.4106 | -12.0501 | 5.4683 | 7.2161 | 0.0000 |
| 2026\* (unofficial) | 64 | 9.4578 | 2.5379 | 4.8741 | 6.1889 | 0.0292 |
| Pooled 2022 + 2026\* | 128 | -12.9155 | 1.6614 | 9.4840 | 11.2164 | 0.0167 |

---
**Related:** [Reverse-Math](Reverse-Math) · [Floor-and-Ceiling](Floor-and-Ceiling) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) · [Home](Home)
