# Power BI Build Guide — 03 Customer Churn & Retention Analysis

## 1. Data & Theme Setup
1. Import `tajamul_executive_theme.json`.
2. Load `outputs/analysis_ready.csv` and `outputs/cohort_retention.csv`.
3. Add DAX measures from `powerbi/measures.dax`.

## 2. Header Bar (Top)
- Dark navy header (`#0B1F3A`) with `tajamul_avatar_circle.png`, title **"Customer Churn & Retention Analysis"**, and creator badge **"Made by Tajamul Khan | YouTube: @TajamulCodes"** (`https://www.youtube.com/@TajamulCodes`).

## 3. Slicers & Visuals
- **Slicer Bar:** `plan`, `cohort`.
- **KPI Row (4 Cards):** `Total Customers` (2,200), `Month 6 Retention %` (52.14%), `Month 6 Churn %` (47.86%), `Pro vs Basic Gap (pp)` (+18.3 pp).
- **Middle Left:** Matrix Heatmap — `cohort_retention.csv` (`cohort` on rows, `M0–M6` on columns, conditional background color scale).
- **Middle Right:** Clustered Column — `plan` (Pro 61.3% vs Basic 43.0%).
- **Bottom Left:** Line Chart — Retention Decay Curve (M0 to M6).
- **Bottom Right:** Key Recommendation Callout Card.
