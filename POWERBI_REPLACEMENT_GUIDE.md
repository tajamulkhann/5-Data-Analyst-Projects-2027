# Power BI Replacement Pack — 5 Data Analyst Projects (2027)
**Made by Tajamul Khan** | **YouTube:** [@TajamulCodes](https://www.youtube.com/@TajamulCodes)

## What's Inside This Pack
This drop-in pack replaces the static `dashboard.html` files in your repository with executive **Power BI** dashboards:
- `tajamul_executive_theme.json` — One-click Power BI custom theme (`View -> Themes -> Browse for themes`).
- `tajamul_avatar_circle.png` — Transparent circular profile icon for the top-left header bar.
- Inside each of the 5 project folders:
  - `outputs/powerbi_dashboard_preview.png` — High-resolution Power BI dashboard snapshot for GitHub READMEs & YouTube thumbnails.
  - `powerbi/measures.dax` — Exact DAX measures wired to each project's `outputs/analysis_ready.csv`.
  - `powerbi/POWERBI_BUILD_GUIDE.md` — Layout, slicer, and visual instructions to save the live `.pbix` in Power BI Desktop.

## How to Replace `dashboard.html` in Your Repo
1. Unzip this pack into the root of `5-Data-Analyst-Projects-2027` so each folder merges cleanly.
2. Delete `outputs/dashboard.html` in each project folder (optional, if you want Power BI only).
3. In each project's `README.md`, embed the Power BI dashboard preview:
   ```markdown
   ## Power BI Executive Dashboard
   ![Power BI Dashboard](outputs/powerbi_dashboard_preview.png)
   ```
4. Open Power BI Desktop, import `tajamul_executive_theme.json`, connect `outputs/analysis_ready.csv`, paste `powerbi/measures.dax`, and save your `.pbix` into each project's `powerbi/` folder.
