# Data dictionary (first version)

One row per listing. Example values are illustrative. Column names still need checking against the downloaded file.

| Column | Type | Example | Source | Questions |
|---|---|---|---|---|
| id | Text | 12345 | Listings file | All |
| latitude, longitude | Decimal | 41.15, -8.61 | Listings file | 1 |
| parish | Category | Bonfim | Derived from coordinates and boundaries | 1–5 |
| eligibility | Category | Eligible | City regulation | 1, 5 |
| remaining_places | Integer | 40 | City map or portal | 1 |
| room_type | Category | Entire home/apt | Listings file | 2–5 |
| bedrooms | Integer | 1 | Listings file | 2–5 |
| price | Decimal (€) | 85.00 | Listings file | 3, 5 |
| number_of_reviews_ltm | Integer | 24 | Listings file | 2, 4 |
| calculated_host_listings_count | Integer | 6 | Listings file | 4 |
| estimated_occupancy_l365d | Integer (nights) | 150 | Listings file | 5 |

**Comparable:** entire apartments with 0–2 bedrooms. **Active:** reviewed at least once in the last 12 months.
