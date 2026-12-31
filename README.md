# Porto Short-Term Rental Expansion

Capstone project (Module 7) by Adeniran Akinlayo Moses. **Status:** planning.

## Problem statement
A small rental manager (assumed profile) needs to choose which Porto parish to add 1–3 apartments in during 2027, and what starting nightly price to set.

## Dataset
- **Sources:** Inside Airbnb (19 September 2026 snapshot, CC BY 4.0), Porto City Council rules, official parish boundaries.
- **Scope:** Entire apartments with 0–2 bedrooms in Porto municipality.
- **Collection date:** Not yet collected.
- **Details:** [Data dictionary](docs/data_dictionary.md) and [source plan](docs/source_plan.md).

## Setup
Tested package install on Python 3.12. On Mac:

```bash
git clone https://github.com/akinlayoadeniran/porto-rental-expansion.git
cd porto-rental-expansion
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Project structure
```
porto-rental-expansion/
├─ data/{raw, processed, external}
├─ notebooks/
├─ src/
├─ reports/{figures, bi_exports}
├─ docs/
├─ requirements.txt
└─ README.md
```
`data/raw` holds original files and is never edited. Cleaned data goes in `data/processed`, reusable code in `src`, and final charts in `reports/figures`.

## Key findings
Pending analysis.

## How to run
The notebooks are planned and not yet written. Run them in this order:

1. `01_data_collection.ipynb`
2. `02_cleaning.ipynb`
3. `03_eda.ipynb`
4. `04_deeper_analysis.ipynb`
5. `05_insights_recommendations.ipynb`
6. `06_final_charts.ipynb`

## BI dashboard
Planned. Working file in `reports/bi_exports/`, PDF export in `reports/figures/`.

## Limitations
Reviews and estimated occupancy are not actual bookings, and profit is not measured.
