# US Electrician Pay Report — Open Dataset

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25202652-0655f4)](https://doi.org/10.5281/zenodo.25202652)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Latest Edition](https://img.shields.io/badge/Latest%20Edition-November%202026-0b0c19)](https://www.bestelectricianjobs.com/research/electrician-pay-report/2026-11)

Monthly open dataset measuring **hourly pay offered in live US electrician and electrical-trade job advertisements**, published by **[Best Electrician Jobs](https://www.bestelectricianjobs.com)** — the job board built exclusively for electricians, low-voltage technicians, and electrical contractors.

- **Interactive Report & Methodology (Primary Source):** [bestelectricianjobs.com/research/electrician-pay-report](https://www.bestelectricianjobs.com/research/electrician-pay-report)
- **Permanent Academic Archive (Zenodo Concept DOI):** [10.5281/zenodo.25202652](https://doi.org/10.5281/zenodo.25202652)
- **Kaggle Mirror:** [kaggle.com/datasets/bestelectricianjobs/electrician-pay-report](https://www.kaggle.com/datasets/bestelectricianjobs/electrician-pay-report)
- **Hugging Face Dataset:** [BestElectricianJobs/electrician-pay-report](https://huggingface.co/datasets/BestElectricianJobs/electrician-pay-report)
- **Press & Custom Data Cuts:** [media@bestelectricianjobs.com](mailto:media@bestelectricianjobs.com) (journalists can request 48-hour advance access on the report page)

![Median hourly pay in US electrician job ads by state, November 2026](latest/charts/state-pay-map.png)

---

## Monthly Editions

Each monthly edition is permanently frozen when published. Use `latest/` for the newest release or `editions/YYYY-MM/` for a specific historical month.

| Edition | Full Interactive Report | US Electrician Median | Journeyman Median | Ads Analyzed | Zenodo Version DOI | Data Folder |
|---|---|---:|---:|---:|---|---|
| **November 2026** | [Read November 2026 Report](https://www.bestelectricianjobs.com/research/electrician-pay-report/2026-11) | **$37.50/hr** | **$40.22/hr** | 8,586 (1,636 on ladder) | [10.5281/zenodo.25202653](https://doi.org/10.5281/zenodo.25202653) | [`editions/2026-11/`](editions/2026-11/) |

*New editions publish on the 1st of every month. December 2026 (with the first month-over-month changes) publishes January 1, 2027.*

---

## Latest Snapshot: November 2026

### Pay by Career Level

![Electrician pay by career level, November 2026](latest/charts/pay-by-level.png)

| Level | Median Hourly | Middle Half (P25–P75) | Ads | Employers |
|---|---:|---:|---:|---:|
| **Master** | $44.00 | $39.10–$52.00 | 41 | 33 |
| **Foreman** | $42.50 | $37.00–$49.50 | 101 | 68 |
| **Journeyman** | $40.22 | $35.00–$47.50 | 390 | 169 |
| **Electrician, no level named** | $35.71 | $31.16–$41.57 | 975 | 490 |
| **Apprentice** | $24.00 | $20.50–$29.00 | 129 | 82 |

### Highest & Lowest Paying States (23 Ranked States, 20+ Ads)

| Highest Paying States | Median | State Report | | Lowest Paying States | Median | State Report |
|---|---:|---|---|---|---|---|
| 1. **Minnesota** | $45.17/hr | [View Minnesota](https://www.bestelectricianjobs.com/research/electrician-pay-report/states/minnesota) | | 23. **Florida** | $30.00/hr | [View Florida](https://www.bestelectricianjobs.com/research/electrician-pay-report/states/florida) |
| 2. **Washington** | $45.00/hr | [View Washington](https://www.bestelectricianjobs.com/research/electrician-pay-report/states/washington) | | 22. **North Carolina** | $32.50/hr | [View North Carolina](https://www.bestelectricianjobs.com/research/electrician-pay-report/states/north-carolina) |
| 3. **California** | $44.39/hr | [View California](https://www.bestelectricianjobs.com/research/electrician-pay-report/states/california) | | 21. **Virginia** | $32.50/hr | [View Virginia](https://www.bestelectricianjobs.com/research/electrician-pay-report/states/virginia) |
| 4. **Oregon** | $44.15/hr | [View Oregon](https://www.bestelectricianjobs.com/research/electrician-pay-report/states/oregon) | | 20. **Louisiana** | $33.00/hr | [View Louisiana](https://www.bestelectricianjobs.com/research/electrician-pay-report/states/louisiana) |
| 5. **Massachusetts** | $43.25/hr | [View Massachusetts](https://www.bestelectricianjobs.com/research/electrician-pay-report/states/massachusetts) | | 19. **Tennessee** | $33.00/hr | [View Tennessee](https://www.bestelectricianjobs.com/research/electrician-pay-report/states/tennessee) |

### Top-Paying Electrical Specialties

| Specialty | Median Hourly | Middle Half (P25–P75) | Ads |
|---|---:|---:|---:|
| **Data center electrician** | $49.67 | $40.38–$56.00 | 39 |
| **Controls and automation** | $40.66 | $35.64–$46.13 | 168 |
| **Industrial and maintenance** | $37.18 | $32.50–$41.50 | 322 |
| **Fire alarm** | $35.00 | $29.00–$38.50 | 217 |
| **Security systems** | $34.50 | $29.50–$40.00 | 156 |
| **Residential and service** | $34.00 | $31.00–$37.50 | 197 |

---

## Files & Data Dictionary

Every edition folder (`latest/` and `editions/YYYY-MM/`) contains the exact same 7 tabular CSVs plus 4 high-resolution 2x PNG charts under `charts/`:

| File | Rows (Nov 2026) | Description |
|---|---:|---|
| [`levels.csv`](latest/levels.csv) | 5 | Hourly pay summary by career rung (Apprentice, Electrician no level named, Journeyman, Foreman, Master). |
| [`states.csv`](latest/states.csv) | 183 | Hourly pay by US state and career rung (includes in_state_ranking flag for states with 20+ electrician ads). |
| [`pay_shown_by_state.csv`](latest/pay_shown_by_state.csv) | 30 | Share of distinct electrical-trade job ads disclosing pay (hourly or salary), nationally and for states with 100+ ads. |
| [`trades.csv`](latest/trades.csv) | 11 | Hourly pay by electrical trade specialty (all levels included, minimum 10 ads from 5+ employers). |
| [`per_diem_and_travel.csv`](latest/per_diem_and_travel.csv) | 12 | Share of distinct trade job ads offering per diem or describing away-from-home travel, by trade. |
| [`requirements.csv`](latest/requirements.csv) | 13 | Share of electrician job ads (journeyman and no-level-named) mentioning key licenses, certifications, and skills. |
| [`job_ads.csv`](latest/job_ads.csv) | 1,636 | Row-level dataset of every verified job ad on the hourly pay ladder (title, employer, city, state, level, min/max/midpoint, pay source, date posted, URL). |

### Quickstart (Python / pandas)

```python
import pandas as pd

base = "https://raw.githubusercontent.com/854Labs/electrician-pay-data/main/latest"
states = pd.read_csv(f"{base}/states.csv")
levels = pd.read_csv(f"{base}/levels.csv")
job_ads = pd.read_csv(f"{base}/job_ads.csv")

print(levels[["level", "median_hourly", "p25_hourly", "p75_hourly", "posts"]])
```

---

## Scope & Good to Know

- All pay figures are base hourly rates offered in live job ads before overtime, per diem, bonuses, and benefits.
- **Largely non-union market:** Union status is not recorded on job ads. Read the figures as largely non-union pay, not IBEW scale.
- Each employer counts at most 3 times per career level per state, and non-electrical trades are excluded from the electrician pay ladder.

## Methodology & Scope

- **What this measures:** Hourly wages **offered in live job advertisements** on [Best Electrician Jobs](https://www.bestelectricianjobs.com) (before overtime, per diem, bonuses, or benefits) — not worker take-home earnings.
- **How it differs from BLS OEWS:** The Bureau of Labor Statistics reports an annual all-electrician median ($30.38/hr, May 2025, SOC 47-2111) that blends apprentices with journeymen and surveys all current workers on a 12–18 month lag. This dataset separates career rungs and measures current hiring offers every month.
- **Strict filtering:** Office, management, and non-electrical trades (machinists, mechanics, plumbers, linemen, etc.) are excluded from the electrician pay ladder. Duplicate copies (same company, title, and range) count once. Each employer counts at most **3 times per level per state** (newest first).
- **Minimum bars:** Figures require >= 10 ads from >= 5 employers; state rankings require >= 20 electrician ads; state pay-disclosure shares require >= 100 ads.
- Full methodology and pay-source checks: [bestelectricianjobs.com/research/electrician-pay-report/2026-11#methodology](https://www.bestelectricianjobs.com/research/electrician-pay-report/2026-11#methodology)

---

## Explore Live Jobs & Pay Guides on Best Electrician Jobs

Looking for live electrician openings with transparent pay, or hiring licensed electricians?

- **Job Board:** [Browse all electrician jobs](https://www.bestelectricianjobs.com/jobs) · [Journeyman electrician jobs](https://www.bestelectricianjobs.com/jobs/skill/journeyman-electrician-jobs) · [Apprentice electrician jobs](https://www.bestelectricianjobs.com/jobs/skill/electrical-apprentice-jobs) · [Data center electrician jobs](https://www.bestelectricianjobs.com/jobs/skill/data-center-jobs) · [Traveling electrician jobs with per diem](https://www.bestelectricianjobs.com/per-diem)
- **Salary Guides:** [Electrician pay by role](https://www.bestelectricianjobs.com/salary) · [Journeyman electrician salary](https://www.bestelectricianjobs.com/salary/journeyman-electrician) · [Data center technician & electrician salary](https://www.bestelectricianjobs.com/salary/data-center-technician) · [Industrial electrician salary](https://www.bestelectricianjobs.com/salary/industrial-electrician)
- **For Electrical Contractors:** [How to hire journeyman electricians](https://www.bestelectricianjobs.com/hire-journeyman-electricians) · [Post an electrician job](https://www.bestelectricianjobs.com/post-a-job)

---

## License & Citation

This dataset and all charts are released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**. Free to use, remix, and republish with credit and a link to Best Electrician Jobs.

**Suggested citation (latest series):**
> Gordon, Will (2026). *Electrician Pay Report* [Data set]. Best Electrician Jobs. https://www.bestelectricianjobs.com/research/electrician-pay-report · https://doi.org/10.5281/zenodo.25202652

**Suggested citation (November 2026 edition):**
> Gordon, Will (2026). *Electrician Pay Report: November 2026* [Data set]. Best Electrician Jobs. https://www.bestelectricianjobs.com/research/electrician-pay-report/2026-11 · https://doi.org/10.5281/zenodo.25202653
