# Ag Data Stories

Short videos that explain U.S. agricultural statistics, with the data behind each one: readable in the browser, downloadable as CSV, and sourced to the original USDA reports.

Produced for UF/IFAS Extension.

## Episodes

| # | Topic | Hook | Data | Video |
|---|---|---|---|---|
| 01 | [Farm size, 1990–2025](01-farm-size/) | Fewer middle farms. More million-dollar farms. | [DATA.md](01-farm-size/DATA.md) · [CSV](01-farm-size/data/) | *coming soon* |

## How each episode folder is organized

```
NN-topic/
├── README.md   short summary, key numbers, caveats, video links
├── DATA.md     all tables, readable on GitHub without downloading
├── data/       the same numbers as CSV files (Excel, R, Python)
└── video/      voiceover script and published description
```

New episodes start from the files in [`templates/`](templates/).

## Using the data

- Numbers come from USDA National Agricultural Statistics Service (NASS) and other public USDA sources, listed in each episode's DATA.md.
- Each DATA.md starts with **Read first** notes: series breaks, estimates and units. Please read them before reusing the numbers.
- USDA data are U.S. government works in the public domain. These compilations (structure, harmonization, notes) are shared under [CC BY 4.0](LICENSE). See [CITATION.cff](CITATION.cff) for how to cite, and please cite USDA NASS as the original source.

## Corrections

Found an error or a newer release? Open an issue with the table, the row, and a link to the source.
