# Power BI Build Guide — 04 Supply Chain & Inventory Analysis

## 1. Data & Theme Setup
1. Import `tajamul_executive_theme.json`.
2. Load `outputs/analysis_ready.csv`.
3. Add DAX measures from `powerbi/measures.dax`.

## 2. Header Bar (Top)
- Dark navy header (`#0B1F3A`) with `tajamul_avatar_circle.png`, title **"Supply Chain & Inventory Analysis"**, and creator badge **"Made by Tajamul Khan | YouTube: @TajamulCodes"** (`https://www.youtube.com/@TajamulCodes`).

## 3. Slicers & Visuals
- **Slicer Bar:** `supplier`, Coverage Risk flag (`coverage_days < 7`).
- **KPI Row (4 Cards):** `Overall OTIF %` (24.54%), `Unit Fill Rate %` (96.93%), `Low Coverage Alerts (<7d)` (777), `P90 Late Days` (4.0 Days).
- **Middle Left:** Horizontal Bar — Supplier OTIF % (highlight Beacon 21.9% in coral red).
- **Middle Right:** Scorecard Table — `supplier`, `Total Orders`, `Overall OTIF %`, `Unit Fill Rate %`, `Mean Late Days`, `Median Coverage Days`.
- **Bottom Left:** Clustered Column — `Mean Late Days` vs `Median Coverage Days` by `supplier`.
- **Bottom Right:** Key Recommendation Callout Card.
