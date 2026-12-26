# Power BI Build Guide — 02 Customer Segmentation (RFM) Analysis

## 1. Data & Theme Setup
1. Import `tajamul_executive_theme.json`.
2. Load `outputs/analysis_ready.csv` (customer-level RFM) and `outputs/detail.csv` (inactivity threshold sensitivity).
3. Add DAX measures from `powerbi/measures.dax`.

## 2. Header Bar (Top)
- Dark navy header (`#0B1F3A`) with `tajamul_avatar_circle.png` on the left, title **"Customer Segmentation (RFM) Analysis"**, and right-side creator badge **"Made by Tajamul Khan | YouTube: @TajamulCodes"** linked to `https://www.youtube.com/@TajamulCodes`.

## 3. Slicers & Visuals
- **Slicer Bar:** `segment`, `inactivity_threshold_days`.
- **KPI Row (4 Cards):** `Total Customers` (1,293), `At-Risk High Value Customers` (179), `At-Risk Historical Spend` ($138.3K), `Top 20% Revenue Share` (36.73%).
- **Middle Left:** Clustered Horizontal Bar — `segment` vs `Total Revenue` & `Total Customers`.
- **Middle Right:** Donut Chart — Customer Mix Share by `segment` + Recency callout (`Champions: 18d` vs `At-Risk: 124d`).
- **Bottom Left:** Clustered Column — `inactivity_threshold_days` (60 / 90 / 120) vs `at_risk_customers` & `historical_spend`.
- **Bottom Right:** Key Recommendation Callout Card.
