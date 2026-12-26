# Power BI Build Guide — 01 Retail Sales & Profitability Analysis

## 1. Data & Theme Setup
1. Open Power BI Desktop -> **View -> Themes -> Browse for themes** -> select `tajamul_executive_theme.json`.
2. Load `outputs/analysis_ready.csv` as table `analysis_ready`.
3. Create a Date table or use `analysis_ready[date]` (Month-Year hierarchy).
4. Paste the DAX measures from `powerbi/measures.dax` into a `_Measures` table.

## 2. Header Bar (Top)
- Add a dark navy rectangle (`#0B1F3A`) spanning the top (`1280 x 85 px`).
- Left: Insert `tajamul_avatar_circle.png` + Title **"Retail Sales & Profitability Analysis"** + Subtitle **"Executive Power BI Report | 2025 Full Year"**.
- Right: Add a rounded badge linking to `https://www.youtube.com/@TajamulCodes` with text **"Made by Tajamul Khan | YouTube: @TajamulCodes"**.

## 3. Slicers & Visuals
- **Slicer Bar:** `category`, `discount`, `date` (Month).
- **KPI Row (4 Cards):** `Net Sales`, `Contribution Margin %`, `Return Rate %`, `30% Discount Margin %`.
- **Middle Left:** Area Chart — Monthly Net Sales Trend (`date` Month vs `Net Sales`).
- **Middle Right:** Clustered Bar / Combo — `category` vs `Net Sales` & `Contribution Margin %`.
- **Bottom Left:** Line & Clustered Column — `discount` vs `Net Sales` (bars) & `Contribution Margin %` (line).
- **Bottom Right:** Executive Insight Card highlighting the 7.33% margin collapse at 30% discount.
