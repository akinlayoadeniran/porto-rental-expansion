# Porto Short-Term Rental Expansion

## Project overview
This project helps a small rental manager decide where in Porto to add 1–3 apartments in 2027. It compares registration rules, demand, asking prices and competition between parishes. The expected result is a preferred area, a backup and a starting price range.

## Problem statement
Which parish should the manager expand into, and what nightly price should they start with? This matters because some parishes restrict new registrations, and a poor choice costs money.

## Dataset
The data comes from [Inside Airbnb](https://insideairbnb.com/get-the-data/), Porto, `listings.csv.gz`, 19 September 2026 snapshot (CC BY 4.0), collected on 31 December 2026. The original has 15,551 rows and 90 columns. Important fields are price, location, room type, bedrooms, reviews and estimated occupancy. 11,190 listings are in Porto municipality.

The included file `data/raw/listings_no_personal_data.csv.gz` keeps all rows and 23 columns. Host details, free text, links and licence numbers were removed for privacy; kept values are unchanged. To get the original, open the link above, find Porto and download `listings.csv.gz`. Do not commit the original.

**Limitations:** It is one snapshot, 9.1% of prices are missing, prices are asking prices quoted for different dates and stay lengths, occupancy is modelled, and several central parishes are grouped together.

## Target audience or user
The main user is a small short-term rental manager (an assumed profile). Property investors could also use the result.

## Key analysis questions
1. Which parishes allow new registrations?
2. Where is demand strongest, using recent reviews?
3. What do comparable apartments ask per night?
4. Where is competition from multi-listing hosts lowest?
5. Does the parish ranking hold under different occupancy assumptions?

## Planned deliverables
I will produce a cleaned dataset, analysis notebooks, charts, a Power BI dashboard, a one-page recommendation and a short presentation.

## Current progress
The repository structure, data dictionary, source plan, data download and first EDA are complete. Data cleaning, parish assignment, regulation checks, demand analysis and the dashboard are still missing.

## Key findings so far
- 11,190 of the 15,551 listings are in Porto, and 8,706 of those are entire homes with 0–2 bedrooms.
- Among these, Aldoar, Foz do Douro e Nevogilde has the highest median asking price and Paranhos the lowest.
- Asking prices do not show bookings, so no area is recommended yet.

## Known blockers or risks
The main blocker is splitting the grouped central parishes, which needs parish boundaries that match the regulation. Rules and caps may change, and profit cannot be measured without cost data.

## Next steps
1. Download the 2011 parish boundaries (CAOP) and assign each listing to a parish.
2. Record restricted parishes and caps from the city's current rules.
3. Write `02_cleaning.ipynb` to clean prices and filter comparable listings.

## How to run
Using Python 3.12:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Open `notebooks/01_eda.ipynb` and choose Run All Cells.
