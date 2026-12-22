# Southeast Cattle: Five States, 1971–2026 (regional comparison)

January 1 cattle inventory for the five Southeast states in the series — Florida, Georgia, North Carolina, Arkansas and Kentucky — from USDA NASS, 1971–1975 and 1980–2026, in thousand head. This folder reuses the checked state data; see each state's DATA.md for sources, revisions and notes.

**Read first**

- **January 1 inventory**, thousand head. Beef and milk cows are cows that have calved.
- **1976–1979 are missing** for every state (the NASS final-estimates bulletin for those years is not online). Charts draw a dashed gap.
- **North Carolina's beef/milk split ends in 2024** (NASS publishes "(NA)" from January 2025). Five-state beef and milk totals therefore stop in 2024; the all-cattle total runs to 2026.
- 1971–2018 are final estimates; later years are revised figures from the next January report; **2026 is preliminary**.
- 1975 was the peak of the national cattle cycle, so "since 1975" changes start from a peak.
- The five states are the ones made for this series (top Southeast states by farm cash receipts at planning time).

## Key numbers

| | 1971 | 1975 | 2024 | 2026 | Change |
|---|---:|---:|---:|---:|---|
| All cattle and calves, five states | 9,716 | 12,950 | 6,780 | 6,620 | −49% 1975→2026 |
| Beef cows, five states | 4,178 | 5,681 | 3,420 | (NA) | −40% 1975→2024 (U.S. −38%) |
| Milk cows, five states | 939 | 864 | 270 | (NA) | −71% 1971→2024 |

| State | All cattle 1975 → 2026 | Beef cows 1975 → latest (index, 1975 = 100) | Milk cows 1971 → 2024 |
|---|---|---|---|
| [Florida](../../states/fl/) | 2,950 → 1,580 (−46%) | 1,468 → 872 in 2026 (59) | 193 → 98 (−49%) |
| [Georgia](../../states/ga/) | 2,420 → 970 (−60%) | 1,060 → 441 in 2026 (42) | 147 → 88 (−40%) |
| [North Carolina](../../states/nc/) | 1,150 → 690 (−40%) | 465 → 352 in 2024 (76) | 169 → 38 (−78%) |
| [Arkansas](../../states/ar/) | 2,680 → 1,560 (−42%) | 1,259 → 848 in 2026 (67) | 97 → 3 (−97%) |
| [Kentucky](../../states/ky/) | 3,750 → 1,820 (−51%) | 1,429 → 862 in 2026 (60) | 333 → 43 (−87%) |

- Florida and Georgia held 69% of the five states' milk cows in 2024 (186,000 of 270,000); in 1971 Kentucky had the most (333,000).
- U.S. beef cows: 45,712,000 (1975) → 28,223,000 (2024), −38% (NASS). U.S. herd on Jan 1, 2026: 86.2 million cattle and calves.
- Georgia's milk cows rose from a 2009 low of 74,000 to 89,000 in 2026.

Files: [`data/southeast_cattle_5states_jan1.csv`](data/southeast_cattle_5states_jan1.csv) (state values and totals), [`data/beef_cow_index_1975_100.csv`](data/beef_cow_index_1975_100.csv).

Checks (in code): totals are sums of the state columns; beef/milk totals left blank where any state is not published.

## Sources

Same as the state folders: USDA NASS *Cattle – Final Estimates* (1970–75 through 2014–18), January *Cattle* reports (2020–2026), NASS *Florida Cattle Facts* (2024), and the 2022 Census of Agriculture. State context sources are listed in each state's DATA.md.

Part of [Ag Data Stories](../../../README.md) · [10 Cattle](../../README.md). Underlying USDA data are public domain; this compilation is shared under CC BY 4.0.
