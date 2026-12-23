# Foodborne Zoonoses across EU explorer

Interactive Shiny dashboard showing **salmonellosis** and **campylobacteriosis** cases
in EU/EEA countries next to **temperature** and **precipitation** (ERA5), 2014–2023.

**Live app:** _add your Connect Cloud link here_

Final project for *Presentation of Environmental Data* (PED), Czech University of Life Sciences Prague.

## What it does

- **Map:** country colour = yearly mean temperature or precipitation; circles = cases.
- **Dropdowns:** weather variable, disease, and circle size
  (cases vs country's own average, rate per 100,000, absolute cases).
- **Year slider** with play button to animate across years.
- **Click a country** to see line plots of cases, temperature and precipitation by year,
  plus a table of yearly values with CSV download.

## Data

| Data | Source | Years |
|---|---|---|
| Salmonellosis cases | ECDC Annual Epidemiological Reports 2018 and 2023, Table 1 (TESSy) | 2014–2023 |
| Campylobacteriosis cases | ECDC Annual Epidemiological Reports 2018 and 2022, Table 1 (TESSy) | 2014–2022 |
| Temperature, precipitation | ERA5 reanalysis via the [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) | 2014–2023 |
| Country borders | Eurostat GISCO via `giscoR` | – |

Case values were extracted from the report PDFs because the ECDC Surveillance Atlas
export was not working. For every year, the sum of countries matches the EU/EEA total
printed in the report.

## Repository structure

```
foodborne-zoonoses-eu/
├── app.R                          # the Shiny app
├── manifest.json                  # R package list for Posit Connect Cloud
├── data/
│   ├── ecdc_cases_2014_2023.csv   # cases + rates by disease, country, year
│   └── era5_country_yearly.rds    # cached yearly ERA5 climate per country
├── scripts/
│   └── scrape_ecdc_tables.R       # extracts case tables from the ECDC report PDFs
└── README.md
```

## Run locally

```r
# from the repository folder
shiny::runApp()
```

If `data/era5_country_yearly.rds` is missing, the app downloads ERA5 data on first
launch (about 5–15 minutes) and saves it there.

## Limitations

- Yearly totals only; weekly or monthly data would need the ECDC Atlas.
- No campylobacteriosis data for 2023 (report not published).
- Climate is taken at one point per country, not area- or population-weighted.
- Some countries have no rate for some years (e.g. Italy, Spain) because national
  coverage was incomplete.
