# Electrician Pay Report: November 2026 (Dataset)

- **Publisher:** Best Electrician Jobs (https://www.bestelectricianjobs.com)
- **Author:** Will Gordon (media@bestelectricianjobs.com)
- **Edition:** November 2026 (2026-11)
- **Coverage window:** November 1, 2026 – November 29, 2026 (published 2026-11-29)
- **Canonical report URL:** https://www.bestelectricianjobs.com/research/electrician-pay-report/2026-11
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Overview

Monthly open dataset measuring hourly wages offered in live electrician and electrical-trade job advertisements across the United States. Unlike annual employment surveys (such as BLS OEWS), this dataset measures current hiring offers separated by career level (apprentice, electrician with no level named, journeyman, foreman, master), state, and electrical specialty.

### Key November 2026 Figures

- **Universe:** 8,586 distinct electrical-trade job ads from 2,131 employers (51.15% disclosed pay).
- **Verified hourly electrician pay ladder:** 1,636 ads from 669 employers.
- **US Electrician median (journeyman + no level named):** $37.50/hr (IQR: $32.50–$43.00; n = 1,365 ads, 606 employers).
- **Journeyman median:** $40.22/hr (IQR: $35.00–$47.50; n = 390 ads, 169 employers).
- **State leaders (23 ranked states with 20+ ads):** Minnesota highest at $45.17/hr; Florida lowest at $30.00/hr.
- **Highest-paying specialty:** Data center electrician at $49.67/hr median (n = 39 ads).

## Files Included

| File | Rows | Description |
|---|---:|---|
| `levels.csv` | 5 | Hourly pay summary by career rung (Apprentice, Electrician no level named, Journeyman, Foreman, Master). |
| `states.csv` | 183 | Hourly pay by US state and career rung (includes in_state_ranking flag for states with 20+ electrician ads). |
| `pay_shown_by_state.csv` | 30 | Share of distinct electrical-trade job ads disclosing pay (hourly or salary), nationally and for states with 100+ ads. |
| `trades.csv` | 11 | Hourly pay by electrical trade specialty (all levels included, minimum 10 ads from 5+ employers). |
| `per_diem_and_travel.csv` | 12 | Share of distinct trade job ads offering per diem or describing away-from-home travel, by trade. |
| `requirements.csv` | 13 | Share of electrician job ads (journeyman and no-level-named) mentioning key licenses, certifications, and skills. |
| `job_ads.csv` | 1,636 | Row-level dataset of every verified job ad on the hourly pay ladder (title, employer, city, state, level, hourly min/max/midpoint, pay source, date posted, canonical URL). |

High-resolution publication charts (2x PNG, CC BY 4.0) are also included in `charts/`:
- `charts/state-pay-map.png`
- `charts/pay-by-level.png`
- `charts/pay-by-trade.png`
- `charts/pay-transparency-map.png`

## Data Dictionary

### `levels.csv`
Columns: `level`, `posts`, `employers`, `p25_hourly`, `median_hourly`, `p75_hourly`

### `states.csv`
Columns: `state`, `state_name`, `level`, `posts`, `employers`, `p25_hourly`, `median_hourly`, `p75_hourly`, `in_state_ranking`

### `pay_shown_by_state.csv`
Columns: `state`, `state_name`, `ads`, `ads_showing_pay`, `share_pct`

### `trades.csv`
Columns: `trade`, `posts`, `employers`, `p25_hourly`, `median_hourly`, `p75_hourly`

### `per_diem_and_travel.csv`
Columns: `trade`, `ads`, `ads_offering_per_diem`, `per_diem_pct`, `ads_with_description`, `ads_mentioning_travel`, `travel_pct`

### `requirements.csv`
Columns: `requirement`, `electrician_ads_mentioning`, `electrician_ads_with_description`, `share_pct`

### `job_ads.csv`
Columns: `title`, `employer`, `city`, `state`, `level`, `pay_min_hourly`, `pay_max_hourly`, `pay_midpoint_hourly`, `pay_from`, `date_posted`, `url`


## Methodology Summary

1. **Inclusion window:** Every job live on Best Electrician Jobs at any point between November 1 and November 29, 2026. Office and management titles (manager, estimator, engineer, superintendent, sales, dispatcher, etc.) are excluded.
2. **Pay extraction:** Hourly USD pay from either the employer pay field or the job description when it passes job-card plausibility checks (<= $90/hr and not equal to a per diem or bonus amount). Each post counts at the midpoint of its range. Rates under $15/hr or over $120/hr, and ranges where max > 2x min, are excluded.
3. **Deduplication & employer cap:** Duplicate copies (same company, title, and range) count once. Each employer counts at most 3 times per level per state (newest first) so no single large contractor sets a state median.
4. **Minimum thresholds:** Figures publish only with >= 10 ads from >= 5 employers; state rankings require >= 20 electrician ads; state pay-disclosure shares require >= 100 ads.
5. **What this data does not measure:** Posted offers before overtime, per diem, bonuses, or benefits — not actual worker take-home earnings.
6. **Union status:** Union status is not recorded for each ad. Read these figures as largely non-union pay, not IBEW scale. IBEW contractors usually hire through the union hall rather than job boards, and fewer than 1% of the 1,636 hourly ads mention the IBEW. A small number of union jobs are included.

## Citation

> Gordon, Will (2026). *Electrician Pay Report: November 2026* [Data set]. Best Electrician Jobs. https://doi.org/10.5281/zenodo.25202653

## Contact

For custom state, metro, or specialty cuts, media inquiries, or methodology questions: **media@bestelectricianjobs.com**
