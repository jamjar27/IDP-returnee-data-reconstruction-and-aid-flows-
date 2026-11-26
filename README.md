# Syria: reconstruction activity, aid flows and governance by governorate

Interactive governorate profiles for Syria, December 2024 – September 2026, supporting report sections:

- 1.3 Reconstruction activity and its geography
- 1.4 Aid flows and the impact of falling humanitarian budgets
- 1.5 Governance and administrative change affecting economic life

Open `index.html` in a browser, or view it through GitHub Pages. The page is fully self-contained and works offline.

## Contents

| Path | Description |
| --- | --- |
| `index.html` | Interactive map, governorate profiles, national context, data tables, definitions and sources |
| `data/syria_governorate_indicators.csv` | All indicators by governorate, with source in each column heading |
| `data/syria_scpr_monthly_price_series.csv` | SCPR housing index, all-items CPI and relative housing price change, monthly, Dec 2024 – Sep 2026 |
| `data/SCPR_governorate_housing_CPI_Dec2024-Sep2026.xlsx` | Workbook with source data, formulas, IDP returns and reconstruction signals |

## Data sources

1. SCPR (2026). *Rhetorical Recovery and Real GDP Stagnation in Syria*. Policy brief, 24 March 2026.
2. SCPR. *Monthly Bulletin for Consumer Price Index and Inflation in Syria*, December 2024 – September 2026. Prices in old SYP.
3. World Bank (2025). *Syria Physical Damage and Reconstruction Assessment 2011–2024*, via The Syria Report / Friedrich Naumann Foundation (2026).
4. UNHCR IDP and refugee returns dashboards, 21 May 2026, via EUAA COI Report – Syria: Security situation (July 2026).
5. REACH / UNHCR / Shelter-NFI Sector (2026). *Syria Nationwide Housing Damage Assessment*, via UK Home Office CPIN (June 2026).
6. GOAL (2026). *Multi-Sector Needs Assessment*, via UK Home Office CPIN (June 2026).
7. Government of Syria / WFP (2026). *Food Security Assessment 2025*, via UK Home Office CPIN (June 2026).
8. ACLED and SNHR, June – September 2026, via EUAA COI Query Q29-2026 (October 2026).
9. Humanitarian funding: OCHA, as cited by SCPR, UK Home Office CPIN and The Syria Report.

Full citations, definitions and coverage notes are in `index.html`.

## Notes

- *Relative housing price change* and *IDP returnees per USD 1bn of need* are the authors' calculations.
- All SYP values are old Syrian pounds (100 old = 1 new from January 2026).
- Map boundaries are approximate and do not imply endorsement.

## Third-party components

- [D3.js](https://d3js.org) v7.8.5 — ISC licence, © Mike Bostock (embedded in `index.html`).
- [topojson-client](https://github.com/topojson/topojson-client) v3.1.0 — ISC licence, © Michael Bostock (embedded).
- Governorate boundaries: Natural Earth (public domain), via the [datamaps](https://github.com/markmarkoh/datamaps) package (MIT licence).
