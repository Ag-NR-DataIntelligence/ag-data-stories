# 01 · Farm size · States

One folder per state, named by its lowercase two-letter postal code, with the same layout as [`../us/`](../us/):

```
states/
├── fl/
│   ├── DATA.md
│   └── data/*.csv
├── ga/
└── ...
```

## Available

| State | Data | Video |
|---|---|---|
| [All 50 states](50-states/) (2022 Census: avg size, farms by acreage) | [DATA.md](50-states/DATA.md) · [CSV](50-states/data/) | *coming soon* |
| [Arkansas](ar/) (1945–2022, Census by acreage) | [DATA.md](ar/DATA.md) · [CSV](ar/data/) | *coming soon* |
| [California](ca/) (1945–2022, Census by acreage) | [DATA.md](ca/DATA.md) · [CSV](ca/data/) | *coming soon* |
| [Florida](fl/) (1945–2022, Census by acreage) | [DATA.md](fl/DATA.md) · [CSV](fl/data/) | *coming soon* |
| [Georgia](ga/) (1945–2022, Census by acreage) | [DATA.md](ga/DATA.md) · [CSV](ga/data/) | *coming soon* |
| [Iowa](ia/) (1945–2022, Census by acreage) | [DATA.md](ia/DATA.md) · [CSV](ia/data/) | *coming soon* |
| [Illinois](il/) (1945–2022, Census by acreage) | [DATA.md](il/DATA.md) · [CSV](il/data/) | *coming soon* |
| [Kentucky](ky/) (1945–2022, Census by acreage) | [DATA.md](ky/DATA.md) · [CSV](ky/data/) | *coming soon* |
| [Louisiana](la/) (1945–2022, Census by acreage) | [DATA.md](la/DATA.md) · [CSV](la/data/) | *coming soon* |
| [Minnesota](mn/) (1945–2022, Census by acreage, farms by legal status) | [DATA.md](mn/DATA.md) · [CSV](mn/data/) | *coming soon* |
| [Nebraska](ne/) (1945–2022, Census by acreage, irrigated land) | [DATA.md](ne/DATA.md) · [CSV](ne/data/) | *coming soon* |
| [North Carolina](nc/) (1945–2022, Census by acreage) | [DATA.md](nc/DATA.md) · [CSV](nc/data/) | *coming soon* |

## Notes for state data

- NASS publishes annual farm counts by sales class for each state in *Farms and Land in Farms*, and the Census of Agriculture has state tables for acreage and sales class.
- State estimates are often rounded (for example, to the nearest 100 farms) and some small classes are combined or withheld (D) to protect confidentiality. Keep those markers as published.
- Use the same column names as the U.S. CSVs so files can be stacked across states.
