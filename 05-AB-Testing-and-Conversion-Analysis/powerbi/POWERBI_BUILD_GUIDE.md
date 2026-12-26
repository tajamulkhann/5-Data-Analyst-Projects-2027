# Power BI Build Guide — 05 A/B Testing & Conversion Analysis

## 1. Data & Theme Setup
1. Import `tajamul_executive_theme.json`.
2. Load `outputs/analysis_ready.csv` and `outputs/detail.csv` (95% CI bounds).
3. Add DAX measures from `powerbi/measures.dax`.

## 2. Header Bar (Top)
- Dark navy header (`#0B1F3A`) with `tajamul_avatar_circle.png`, title **"A/B Testing & Conversion Analysis"**, and creator badge **"Made by Tajamul Khan | YouTube: @TajamulCodes"** (`https://www.youtube.com/@TajamulCodes`).

## 3. Slicers & Visuals
- **Slicer Bar:** `variant`.
- **KPI Row (4 Cards):** `Absolute Lift (pp)` (+1.90 pp), `95% Confidence Interval` (+0.73 to +3.07 pp), `Two-Sided p-value` (0.0015), `SRM Check p-value` (0.8695).
- **Middle Left:** Horizontal Bar — `variant` (Control 11.27% vs Treatment 13.16%).
- **Middle Right:** Error Bar / Forest Plot — Treatment Lift (+1.90 pp) with 95% CI (+0.73 to +3.07 pp) and a vertical reference line at 0.00 pp.
- **Bottom Left:** 100% Stacked Bar — Traffic Split & SRM Health (50.0% Control vs 50.1% Treatment).
- **Bottom Right:** Rollout Decision Callout Card.
