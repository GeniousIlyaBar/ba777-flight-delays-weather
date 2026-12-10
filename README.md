# 2025 Weather-Related U.S. Flight Delays and Cancellations

![BigQuery](https://img.shields.io/badge/Google%20BigQuery-SQL-4285F4?logo=googlebigquery&logoColor=white)
![Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?logo=googlecolab&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-Dashboard-E97627?logo=tableau&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-Front%20end-000000?logo=vercel&logoColor=white)

Final project for **BA777 Business Analytics Toolbox**, Boston University Questrom School of Business (Fall 2026), Team B05.

**[Live demo: Delay Check](https://b05-delay-check.vercel.app)** · **[Tableau dashboard](https://public.tableau.com/app/profile/danyang.qin/viz/2025USFlightDisruptions-TravelersandAirlines-TeamB05/OverviewDashboard)** · **[Notebook](notebook/B05-Weather-Related-US-Flight-Delays-and-Cancellations.ipynb)**

We looked at how weather affects U.S. domestic flight delays and cancellations in 2025. We joined every BTS on-time performance record for 2025 with daily NOAA weather at the departure airport in BigQuery, then answered nine exploratory questions in SQL for two audiences: travelers choosing flights, and airlines planning around weather.

## Key findings

- Of **7,001,547** U.S. domestic flights in 2025, **76.34%** arrived on time.
- Weather was the recorded reason for **61.6%** of cancellations.
- The cancellation rate rose from **1.36%** on days with no snow at the departure airport to **48.32%** on days with 6+ inches of snow.
- Late aircraft caused the largest share of reported delay minutes (**39.2%**).
- Flights scheduled to leave at 7 PM were delayed far more often than 5 AM flights (**32.58% vs. 8.85%**).

## Links

- **Interactive front end (Delay Check):** https://b05-delay-check.vercel.app
- **Tableau dashboard (Tableau Public):** https://public.tableau.com/app/profile/danyang.qin/viz/2025USFlightDisruptions-TravelersandAirlines-TeamB05/OverviewDashboard

## Repository contents

| Path | What it is |
|---|---|
| [`notebook/B05-Weather-Related-US-Flight-Delays-and-Cancellations.ipynb`](notebook/B05-Weather-Related-US-Flight-Delays-and-Cancellations.ipynb) | Final report notebook (Google Colab + BigQuery SQL) |
| [`images/`](images/) | ERD and dashboard screenshots |
| [`dashboard/Tableau_Dashboard.pdf`](dashboard/Tableau_Dashboard.pdf) | Static export of the two-page Tableau dashboard |
| [`frontend/index.html`](frontend/index.html) | Source of the Delay Check web page (deployed on Vercel) |
| [`frontend/Frontend_Prompts.md`](frontend/Frontend_Prompts.md) | Prompts used to build the front end with AI |

## Dashboard

Two pages, one for each stakeholder group.

| For travelers | For airlines |
|---|---|
| ![For travelers](images/dashboard-travelers.png) | ![For airlines](images/dashboard-airlines.png) |

## Data model

![ERD](images/ERD.jpg)

## Data

| Dataset | Source | Size |
|---|---|---|
| Reporting Carrier On-Time Performance, Jan–Dec 2025 | [U.S. Bureau of Transportation Statistics](https://transtats.bts.gov/PREZIP/) | 7.0M rows, 3.17 GB |
| GHCN-Daily, all stations, 2025 | [NOAA NCEI](https://www.ncei.noaa.gov/pub/data/ghcn/daily/by_year/2025.csv.gz) | 36.4M rows, 1.31 GB |
| ISD Station History | [NOAA NCEI](https://www.ncei.noaa.gov/pub/data/noaa/isd-history.csv) | 29,661 rows |

Raw data is not stored in this repo because of its size. Each flight is linked to the weather at its departure airport on the day it flew (IATA → ICAO → WBAN station → GHCN station ID + date).

## Tools

Google BigQuery (SQL), Google Colab (Python), Tableau, Claude (front end), Vercel.

## Project structure

```
.
├── notebook/    final report notebook (.ipynb)
├── dashboard/   Tableau dashboard export (PDF)
├── frontend/    Delay Check web page + AI prompts
└── images/      ERD and dashboard screenshots
```

## How to run

Open the notebook in Google Colab. It authenticates with `google.colab.auth` and queries BigQuery, so you need a Google Cloud project with the raw files loaded into BigQuery tables (see sections 3–5 of the notebook).

## Contributors (Team B05)

- Ilya
- Juan
- Lucy
- Rafi
- Steven Nguyen

## AI use

AI tools were used for notebook structure, SQL help, proofreading, and to build the front end. Details are in section 11 of the notebook, and the front-end prompts are in [`frontend/Frontend_Prompts.md`](frontend/Frontend_Prompts.md).
