# Ag Data Stories

Short videos that explain U.S. agricultural statistics, with the data behind each one: readable in the browser, downloadable as CSV, and sourced to the original USDA reports.

Produced for UF/IFAS Extension.

## Episodes

| # | Topic | Hook | Geographies |
|---|---|---|---|
| 01 | [Farm size, 1990–2025](01-farm-size/) | Fewer middle farms. More million-dollar farms. | [US](01-farm-size/us/) · [Arkansas](01-farm-size/states/ar/) · [California](01-farm-size/states/ca/) · [Florida](01-farm-size/states/fl/) · [Georgia](01-farm-size/states/ga/) · [Illinois](01-farm-size/states/il/) · [Iowa](01-farm-size/states/ia/) · [Kentucky](01-farm-size/states/ky/) · [Louisiana](01-farm-size/states/la/) · [Minnesota](01-farm-size/states/mn/) · [Nebraska](01-farm-size/states/ne/) · [North Carolina](01-farm-size/states/nc/) · [all 50 states, 2022](01-farm-size/states/50-states/) · [Southeast region](01-farm-size/regions/southeast/) · [states](01-farm-size/states/) |
| 02 | [Who farms: age, women and new producers, 1978–2022](02-who-farms/) | Farmers keep getting older. But nearly 1 in 3 is new. | [US](02-who-farms/us/) |
| 10 | [Cattle: beef and dairy herds by state](10-cattle/) | Florida has about half the cattle of 1975. | [Arkansas](10-cattle/states/ar/) · [Florida](10-cattle/states/fl/) · [Georgia](10-cattle/states/ga/) · [Illinois](10-cattle/states/il/) · [Iowa](10-cattle/states/ia/) · [Kansas](10-cattle/states/ks/) · [Kentucky](10-cattle/states/ky/) · [Minnesota](10-cattle/states/mn/) · [Nebraska](10-cattle/states/ne/) · [North Carolina](10-cattle/states/nc/) · [Southeast region](10-cattle/regions/southeast/) |
| 11 | [Florida citrus, 1901–2027](11-citrus/) | From 244 million boxes of oranges to about 12 million. | [Florida](11-citrus/states/fl/) |
| 12 | [California wine grapes, 2015–2026](12-wine-grapes/) | 47,229 acres of vines pulled in one year. | [California](12-wine-grapes/states/ca/) |
| 13 | [Cottage cheese, 1975–2025](13-cottage-cheese/) | Lowest on record in 2022. Then up 37% in three years. | [US](13-cottage-cheese/us/) |
| 14 | [Heavier cattle, pricey beef, 1964–2026](14-cattle-weights/) | Cattle are heavier than ever. Why isn't beef cheaper? | [US](14-cattle-weights/us/) |
| 15 | [El Niño and strawberries, 1950–2026](15-el-nino-strawberries/) | A very strong El Niño is here. Why are strawberry growers worried? | [Florida](15-el-nino-strawberries/florida/) |
| H1 | [Christmas tree farms by state, 2017–2022](h01-christmas-trees/) | 14.5 million trees cut. Over half from 2 states. | [all 50 states](h01-christmas-trees/states/50-states/) |

## How each story is organized

```
NN-topic/
├── README.md        summary, key numbers, caveats, geography index
├── us/              United States
│   ├── DATA.md      all tables, readable on GitHub without downloading
│   └── data/        the same numbers as CSV files (Excel, R, Python)
└── states/
    ├── README.md    which states are available
    └── fl/, ga/, …  one folder per state (lowercase postal code), same layout as us/
```

New stories and geographies start from the files in [`templates/`](templates/).

## Using the data

- Numbers come from USDA National Agricultural Statistics Service (NASS) and other public USDA sources, listed in each DATA.md.
- Each DATA.md starts with **Read first** notes: series breaks, estimates and units. Please read them before reusing the numbers.
- USDA data are U.S. government works in the public domain. These compilations (structure, harmonization, notes) are shared under [CC BY 4.0](LICENSE). See [CITATION.cff](CITATION.cff) for how to cite, and please cite USDA NASS as the original source.

## Corrections

Found an error or a newer release? Open an issue with the story, geography, table, row, and a link to the source.
