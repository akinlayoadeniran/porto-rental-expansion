# Data dictionary (first version)

One row per listing. Examples are illustrative. Column names still need checking against the downloaded file.

| Column | Type | Source | Description | Unit / values | Missing rule | Example |
|---|---|---|---|---|---|---|
| id | Text | Listings file | Listing identifier | Unique | Drop row | 12345 |
| latitude | Decimal | Listings file | North-south position | Degrees | Drop row | 41.15 |
| longitude | Decimal | Listings file | East-west position | Degrees | Drop row | -8.61 |
| parish | Category | Derived from map | Parish of the listing | 15 parishes | Check by hand | Bonfim |
| eligibility | Category | City rules | Can new units register? | Eligible / restricted | Verify before ranking | Eligible |
| remaining_places | Integer | City portal | Places left under cap | Count | Mark unknown, not zero | 40 |
| room_type | Category | Listings file | Kind of rental | e.g. Entire home/apt | Exclude if missing | Entire home/apt |
| bedrooms | Integer | Listings file | Number of bedrooms | 0–2 analysed | Exclude if missing | 1 |
| price | Decimal | Listings file | Asking nightly price | Euros | Exclude from price analysis | 85.00 |
| number_of_reviews_ltm | Integer | Listings file | Reviews in last 12 months | Count | Mark unknown | 24 |
| calculated_host_listings_count | Integer | Listings file | Host's number of listings | Count | Mark unknown | 6 |
| estimated_occupancy_l365d | Integer | Listings file | Modelled booked nights, last year | Nights, 0–365 | Exclude from revenue estimate | 150 |

**Comparable:** entire apartments with 0–2 bedrooms. **Active:** reviewed at least once in the last 12 months.

## Data quality notes
- Remove duplicate listing IDs, keeping one.
- Convert price text to numbers, and derive `parish` from coordinates.
- Zero means none; missing means unknown.
- The data is one snapshot; prices may be missing and reviews are not bookings.
- Last updated: 31 December 2026.
