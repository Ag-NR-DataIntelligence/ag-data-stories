# Who farms: age, women and new producers, U.S. 1978–2022

Average age, age groups, women and new and beginning producers in the United States, from the Census of Agriculture (USDA NASS). This is the data behind the "Who farms" video (episode 02).

**Read first**

- **Who is counted changed twice.** Until 1997 the Census collected details on **one operator per farm** (the principal operator). From 2002 it counted **up to 3 operators** per farm. From 2017 it asks about **up to 4 producers** per farm, defined as people involved in making decisions for the farm. Numbers from different eras are not directly comparable.
- **Average age:** 1978–2012 is the *principal operator* (one per farm). 2017 and 2022 are *all producers*. The 2012 all-operator average (56.3) is derived from the 2017 Highlights ("57.5 years, up 1.2 years from 2012"), not printed directly.
- **Women:** the jump from 14% (principal operators, 2012) or 30% (all operators, 2012) to 36% (all producers, 2017) is mostly the new questions, not a sudden wave of new women farmers. NASS: "The revised questions … led to more people identifying as producers."
- **New and beginning producers** = 10 years or less farming on any farm (2017 and 2022). Earlier Censuses asked about years on the *present* farm, a different question (shown in Table 4 for reference only).
- **Age groups 2017–2022** are published in millions, rounded to two decimals; percent changes are NASS's own (from unrounded counts).
- Latest data: 2022 Census. Next Census: 2027 (results expected 2029).

## Contents

1. [Average age](#1-average-age)
2. [Producers by age group](#2-producers-by-age-group)
3. [Women](#3-women)
4. [New and beginning producers](#4-new-and-beginning-producers)
5. [Checks](#5-checks)
6. [Sources](#sources)

## 1. Average age

| Year | Average age | Who |
|---|---:|---|
| 1978 | 50.3 | principal operator |
| 1982 | 50.5 | principal operator |
| 1987 | 52.0 | principal operator |
| 1992 | 53.3 | principal operator |
| 1997 | 54.3 | principal operator (2012 Census Table 1 also shows 54.0 in a second 1997 column) |
| 2002 | 55.3 | principal operator |
| 2007 | 57.1 | principal operator |
| 2012 | 58.3 | principal operator |
| 2012 | 56.3 | all operators (derived, see Read first) |
| 2017 | 57.5 | all producers |
| 2022 | 58.1 | all producers |

CSV: [`average_age.csv`](data/average_age.csv)

## 2. Producers by age group

All producers, millions (as published).

| Year | Under 35 | 35–64 | 65 and over | Total |
|---|---:|---:|---:|---:|
| 2017 | 0.29 | 1.96 | 1.15 | 3.40 |
| 2022 | 0.30 | 1.78 | 1.29 | 3.37 |
| Change (NASS) | +3.9% | −9.0% | +12.1% | −0.8% |
| Share 2022 | 9% | 53% | 38% | 100% |

Principal operators by age, for reference (one per farm): 65 and over were 26.2% in 2002, 29.7% in 2007 and 33.2% in 2012. Full 2007 and 2012 age detail: [`principal_operators_by_age.csv`](data/principal_operators_by_age.csv).

CSV: [`producers_by_age_group.csv`](data/producers_by_age_group.csv)

## 3. Women

| Year | Measure | Women | Total | Share |
|---|---|---:|---:|---:|
| 2002 | principal operators | 237,819 | 2,128,982 | 11.2% |
| 2007 | principal operators | 306,209 | 2,204,792 | 13.9% |
| 2012 | principal operators | 288,264 | 2,109,303 | 13.7% |
| 2007 | all operators (up to 3) | 985,192 | 3,281,534 | 30.0% |
| 2012 | all operators (up to 3) | 969,672 | 3,180,074 | 30.5% |
| 2017 | all producers (up to 4) | 1,227,461 | 3,399,834 | 36.1% |
| 2022 | all producers (up to 4) | 1,224,726 | 3,374,044 | 36.3% |

Shares are computed here (women ÷ total). Farms with at least one female producer: 1,139,675 (2017), 1,110,546 (2022), 58% of farms in 2022.

CSV: [`women.csv`](data/women.csv)

## 4. New and beginning producers

10 years or less farming on any farm.

| Year | Beginning producers | All producers | Share | Average age | Male | Female |
|---|---:|---:|---:|---:|---:|---:|
| 2017 | 908,274 | 3,399,834 | 26.7% (NASS: 27%) | 46.3 | 538,610 | 369,664 |
| 2022 | 1,011,715 | 3,374,044 | 30.0% (NASS: 30%) | 47.1 | 601,750 | 409,965 |

Age detail of beginning producers is in the CSV. For reference, principal operators on their *present* farm under 10 years: 583,286 (2007), 469,098 (2012).

CSV: [`new_and_beginning_producers.csv`](data/new_and_beginning_producers.csv)

## 5. Checks

Run in code before the video was made:

- 2007 and 2012 principal operators by age sum to the published total, which equals the number of farms (one principal operator per farm); so do the years-on-present-farm classes. 2002 age classes sum to 2,128,982 farms.
- 2017 and 2022 beginning producers by age and by sex sum to the published totals (908,274; 1,011,715).
- 2017 and 2022 age groups (millions) sum to the total producers within rounding.
- 2022 age shares 9 + 53 + 38 = 100. 58.1 − 57.5 = 0.6 years, as published.

## Notes

- 2022 Table 70 values were read from the PDF text and matched by order; the sums above confirm the mapping.
- 1997: the 2012 Census Table 1 prints two 1997 columns (adjusted and not adjusted for coverage). The video uses 54.3, the value in the 2012 Census Highlights chart.

## Sources

- USDA NASS, 2022 Census of Agriculture Highlights: Farm Producers: https://www.nass.usda.gov/Publications/Highlights/2024/Census22_HL_FarmProducers_FINAL.pdf
- USDA NASS, 2022 Census of Agriculture Highlights: Female Producers: https://www.nass.usda.gov/Publications/Highlights/2024/Census22_HL_FemaleProducers.pdf
- USDA NASS, 2022 Census of Agriculture, Volume 1, U.S. Table 70, New and Beginning Producers: https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/st99_1_070_070.pdf
- USDA NASS, 2017 Census of Agriculture Highlights: Farm Producers: https://www.nass.usda.gov/Publications/Highlights/2019/2017Census_Farm_Producers.pdf
- USDA NASS, 2012 Census of Agriculture Highlights: Farm Demographics: https://www.nass.usda.gov/Publications/Highlights/2014/Farm_Demographics/index.php (PDF copy: https://agcensus.library.cornell.edu/wp-content/uploads/Highlights_Farm_Demographics.pdf)
- USDA NASS, 2012 Census of Agriculture, U.S. Table 1 (Historical Highlights) and Table 62 (Selected Principal Operator Characteristics): https://www.nass.usda.gov/AgCensus/archive/files/2012-United-States-st99_1_001_001.pdf , https://www.nass.usda.gov/AgCensus/archive/files/2012-United-States-st99_1_062_062.pdf
- USDA NASS, 2007 Census of Agriculture, Demographics: Farmer Age and Women Farmers fact sheets: https://agcensus.library.cornell.edu/wp-content/uploads/2007-Demographics-farmer_age.pdf , https://agcensus.library.cornell.edu/wp-content/uploads/2007-Demographics-demographics.pdf
