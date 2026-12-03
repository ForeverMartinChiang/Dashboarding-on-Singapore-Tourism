# Singapore Tourism: Regional Growth and Recovery Dashboard

**Live dashboard:** https://forevermartinchiang.github.io/Dashboarding-on-Singapore-Tourism/

A workshop dashboard built with AI assistance (ChatGPT) on monthly international visitor arrivals to Singapore. It answers one question: *where should near-term marketing focus to recover visitor volume while diversifying growth across regional markets?*

## What it shows

- **KPIs** for the selected period: year-over-year growth, recovery against the matched 2019 period, and the combined share of five regional markets
- **Long-run trend** of total arrivals from 2008, with the pandemic period shaded
- **Regional trends** for Southeast Asia, the Americas, Europe, Oceania and Africa
- **Growth vs share:** regions with positive year-over-year growth and a share gain against 2019 are flagged as growth opportunities
- Reporting-month and comparison-window controls, KPI data download, and print / save to PDF

## Data and checks

- Source: monthly seasonally adjusted international visitor arrivals by place of residence (CSV), January 2008 – May 2026, 22 series.
- The dashboard uses the total series and five regional aggregates (1,326 observations).
- Checks: no missing, negative or non-integer values, no duplicate market–month keys, and every series covers all 221 months. No values were imputed or removed.
- Comparisons use matched periods. For example, Jan–May 2026 is compared with Jan–May 2025 and Jan–May 2019, never with a full year.

## Notes

- A single self-contained `index.html`. Charts and calculations run in the browser.
- Workshop analysis; not an official Singapore Tourism Board publication.
