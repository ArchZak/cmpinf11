# The CheeseBurghers: Best Neighborhood in Pittsburgh

This repository contains our CMPINF 0011 final project, which uses public WPRDC and Allegheny County data to score all 90 Pittsburgh neighborhoods on crime, 311 complaints, and rent, and combines the scores to name the "best" neighborhood.

## Team

- **Team name:** The CheeseBurghers
- **Canvas group number:** Final Project Group 13

| Member | Email | Individual notebook | Sub-metric |
|---|---|---|---|
| Mohammad Mustafa Arghand | moa419@pitt.edu | `mustafa_311_analysis2.ipynb` | 311 complaints (infrastructure) |
| Aarash (GitHub: ArchZak) | aaz48@pitt.edu | `aarash_rent_analysis.ipynb` | Rent |
| Justin Le | jul282@pitt.edu | `justin_crime_analysis.ipynb` | Crime |

## Our idea of "best"

We defined a good neighborhood as a quiet, affordable, well-maintained one. Each member scored all 90 neighborhoods from 0 (worst) to 1 (best) on one sub-metric, and in `final.ipynb` we average the three scores with equal weights to rank the neighborhoods. We also re-ran the ranking with different weights to see whether the winner changes. Our best neighborhood is **Esplen**, and it won under every weighting we tried.

## Where to start

Open **`final.ipynb`**. It is the combined report with the Introduction, The Metric, The Best Neighborhood, and a conclusion from each team member. The individual notebooks show each member's work.

## Datasets

1. **Pittsburgh 311 Data** (WPRDC, City of Pittsburgh): requests such as potholes and maintenance, with the neighborhood where each was reported. We kept requests from March 1, 2025 to March 10, 2026. https://data.wprdc.org/dataset/pittsburgh-311-data
2. **Monthly Criminal Activity** (WPRDC, City of Pittsburgh Bureau of Police): police incident reports by neighborhood. We counted unique report numbers from March 1, 2025 to March 10, 2026. https://data.wprdc.org/dataset/monthly-criminal-activity-dashboard
3. **Median Household Gross Rent** (Allegheny County Community Indicators, American Community Survey): median monthly gross rent by ZIP code. The site has several 5-year periods, and we used 2020-2024 because it is the most recent. The original download is [`indicator_data_download_20261130.csv`](indicator_data_download_20261130.csv). https://pittsburgh.thehcn.net/indicators/index/view?indicatorId=6361&localeTypeId=3
4. **City of Pittsburgh PLI Permits** (WPRDC): each permit record lists a neighborhood and a ZIP code, which we used to map ZIP codes in the rent data to neighborhoods. The data we used is saved in [`pittsburgh_permit_locations.csv`](pittsburgh_permit_locations.csv). https://data.wprdc.org/dataset/pli-permits/resource/f4d1177a-f597-4c32-8cbf-7885f56253f6

## Files

| File | What it is |
|---|---|
| `final.ipynb` | Combined report and presentation notebook |
| `mustafa_311_analysis2.ipynb` | Mustafa's 311 analysis |
| `justin_crime_analysis.ipynb` | Justin's crime analysis |
| `aarash_rent_analysis.ipynb` | Aarash's rent analysis |
| `311_small.csv` | Trimmed 311 data (neighborhood, complaint type, date) |
| `crime_small.csv` | Trimmed police incident data (report number, date, neighborhood, crime type) |
| `indicator_data_download_20261130.csv` | Rent data downloaded from the Allegheny County Community Indicators site |
| `pittsburgh_permit_locations.csv` | Permit records (neighborhood, ZIP code, parcel number) used to match ZIP codes to neighborhoods |
| `neighborhood_zip_lookup.csv` | Main ZIP code for each neighborhood, with the share of its parcels in that ZIP code |
| `311_scores.csv` | 0-1 score per neighborhood for 311 complaints |
| `crime_scores.csv` | 0-1 score per neighborhood for crime, with incident counts |
| `rent_scores.csv` | 0-1 score per neighborhood for rent, with ZIP code and median rent |

## Known limitations

- Scores use raw counts, not rates per resident, so small neighborhoods tend to look better.
- Busy areas such as Downtown and the South Side get reports from visitors as well as residents.
- Rent is measured by ZIP code, not neighborhood, so neighborhoods that share a ZIP code share a rent score and many tie.
- Some neighborhoods are split across ZIP codes, so we used the ZIP code that covers most of their parcels.

## How to run

Clone the repository, keep all the CSV files in the same folder as the notebooks, and run each notebook from top to bottom in Jupyter (Kernel > Restart Kernel and Run All Cells). Run the three individual notebooks first if you want to regenerate the score files, then run `final.ipynb`.
