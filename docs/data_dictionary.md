# HanapLU – Draft Data Dictionary (Week 01)

## Tier 1: Abt-Buy Entity Matching Benchmark Dataset

- **Source:** Database Group, University of Leipzig / DeepMatcher Repository
- **License:** Creative Commons Attribution (CC BY)
- **Size:** `tableA.csv` (1,081 items), `tableB.csv` (1,092 items), 9,575 pairs (1,028 positive pairs in the DeepMatcher split; 1,097 gold entity matches in the original Leipzig mapping)

| Attribute | Data Type | Description | Quality / Missingness Notes |
| :--- | :--- | :--- | :--- |
| `id` | Integer | Unique identifier per catalog table | Primary key; 0% missing expected |
| `name` | String | Short product title/label | Core text matching field; inconsistent capitalization and model formatting |
| `description` | String | Extended item attributes | Frequently sparse/null in `tableB.csv`; requires null-safe handling in Week 2 |
| `price` | String/Float | Listed retail price | High missingness in `tableB.csv`; excluded from lost-and-found text modeling |
| `label` | Binary (0/1) | Ground-truth match indicator (pair files only) | Imbalanced (~10.7% positive matches vs. ~89.3% non-matches in the DeepMatcher split) |

## Tier 2: Campus Spatiotemporal Validation Suite (Planned, Synthetic, Zero PII)

| Attribute | Data Type | Description |
| :--- | :--- | :--- |
| `report_id` | String | Unique report ID (`LOST-001`, `FOUND-001`) |
| `report_type` | Categorical | `Lost` or `Found` |
| `category` | Categorical | `Electronics`, `Drinkware`, `Academic`, `Accessories`, `Personal` |
| `campus_zone` | Categorical | Standardized campus zone (`CCS Building`, `Main Building`, `Library`, `Canteen`, `Gymnasium`, `Quadrangle`) |
| `event_timestamp` | ISO-8601 Datetime | Reported date and time |
| `title` | String | Short item headline |
| `description` | String | Free-text item description |
| `ground_truth_pair_id` | String (Nullable) | Known matching pair ID for offline evaluation |
