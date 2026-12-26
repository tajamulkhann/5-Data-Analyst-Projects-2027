# AB Testing and Conversion Analysis

Does a checkout change improve user conversion?

## Overview

A product team must decide whether evidence supports shipping a checkout treatment. This advanced portfolio case study contains an original dataset, executable Python and SQL, a notebook with saved outputs and an offline dashboard. It is designed for learning, portfolio development and interview practice.

**Data status:** Synthetic. **Observation period:** Fictional 2025. **Author:** Tajamul Khan.

## Problem statement

- **Business question:** Does a checkout change improve user conversion?
- **Task:** Estimate conversion lift, uncertainty and allocation balance at user level.
- **Skills demonstrated:** Hypothesis tests · confidence intervals · SRM.
- **Decision supported:** Prioritize an investigation or controlled test using reproducible evidence.

## STAR case study

### Situation
A product team must decide whether evidence supports shipping a checkout treatment.

### Task
Estimate conversion lift, uncertainty and allocation balance at user level.

### Action
Check sample ratio mismatch, calculate an unpooled 95% lift interval and a pooled two-proportion test with a predeclared decision rule. The workflow includes source profiling, explicit metric definitions, Python calculations, SQL checks and a documented handoff.

### Result
The executed analysis produced Absolute lift (pp): 1.8967; 95% CI lower (pp): 0.7254; 95% CI upper (pp): 3.0679; Two-sided p-value: 0.0015; Allocation SRM p-value: 0.8695. The notebook also exports a group-level summary and an SQL reconciliation. These are measured analytical outputs from synthetic data; no operational improvement has been demonstrated.

## Dataset

- **Availability:** Included at [`data/raw.csv`](data/raw.csv).
- **Source:** Original simulation in [`generate_data.py`](generate_data.py), seed `202608`.
- **Dictionary and grain:** [`data/README.md`](data/README.md).
- **License:** Included synthetic data is CC0-1.0; code is MIT licensed.
- No external data download, credentials or personal records are required.
- Simulated relationships are teaching assumptions, not facts about an industry.

## KPI definitions and analytical decisions

One row per randomly assigned user, one binary conversion during a fixed window. Absolute lift is treatment minus control; percentage points differ from relative percent lift. Decision rule: lower 95% bound >0 and SRM p≥0.01; commercial guardrails are still required.

Check sample ratio mismatch, calculate an unpooled 95% lift interval and a pooled two-proportion test with a predeclared decision rule.

## Project workflow

1. Read the source and inspect its grain, missing values and duplicates.
2. Validate the data contract and handle fields according to their business meaning.
3. Calculate the defined metrics and segment-level summaries.
4. Run SQLite aggregation and reconcile shared measures against Python.
5. Generate the chart, CSV exports and standalone HTML dashboard.
6. Interpret the evidence, document limits and propose a next validation step.

## Verified results

The notebook was executed against the included dataset with an isolated in-process IPython session. Tables, printed checks and chart outputs remain embedded in the notebook.

| Metric | Executed value |
|---|---:|
| Absolute lift (pp) | 1.8967 |
| 95% CI lower (pp) | 0.7254 |
| 95% CI upper (pp) | 3.0679 |
| Two-sided p-value | 0.0015 |
| Allocation SRM p-value | 0.8695 |

These values describe this synthetic dataset and dependency environment. They are a reproducibility record, not a production benchmark or a causal effect unless explicitly defined in the randomized experiment.

![Analysis overview](outputs/overview.png)

## Evidence-based recommendation

Estimated absolute lift is 1.897 percentage points (95% CI 0.725 to 3.068). Review commercial guardrails before rollout.

![Supporting analysis](outputs/detail.png)

The notebook contains the supporting breakdown in `outputs/detail.csv`. This recommendation is an investigation or validation step, not a claim of achieved impact.

## Dashboard and output files

![Power BI Executive Dashboard](outputs/powerbi_dashboard_preview.png)

Download or clone the project and open [`outputs/dashboard.html`](outputs/dashboard.html) in a browser for the upgraded interactive Power BI-style dashboard (with live slicers, KPI cards, and charts). For Power BI Desktop, use [`powerbi/measures.dax`](powerbi/measures.dax), [`powerbi/POWERBI_BUILD_GUIDE.md`](powerbi/POWERBI_BUILD_GUIDE.md), and the shared theme [`../tajamul_executive_theme.json`](../tajamul_executive_theme.json).

| File | Purpose |
|---|---|
| [`analysis.ipynb`](analysis.ipynb) | Narrative analysis with executed code, tables and chart |
| [`analysis.py`](analysis.py) | Script companion with the same analysis code |
| [`analysis.sql`](analysis.sql) | SQLite aggregation over validated `facts` |
| [`outputs/metrics.json`](outputs/metrics.json) | Machine-readable verified KPIs |
| [`outputs/summary.csv`](outputs/summary.csv) | Group-level analysis for Excel or BI tools |
| [`outputs/analysis_ready.csv`](outputs/analysis_ready.csv) | Validated analysis facts |
| [`outputs/sql_results.csv`](outputs/sql_results.csv) | SQL query results |
| [`outputs/data_quality.csv`](outputs/data_quality.csv) | Source profiling evidence |
| [`outputs/dashboard.html`](outputs/dashboard.html) | Upgraded interactive Power BI-style HTML dashboard |
| [`outputs/powerbi_dashboard_preview.png`](outputs/powerbi_dashboard_preview.png) | High-resolution Power BI executive dashboard preview |
| [`powerbi/measures.dax`](powerbi/measures.dax) | Ready-to-paste DAX measures wired to `analysis_ready.csv` |
| [`powerbi/POWERBI_BUILD_GUIDE.md`](powerbi/POWERBI_BUILD_GUIDE.md) | Step-by-step Power BI Desktop layout & build guide |

## How to run

From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
cd 05-AB-Testing-and-Conversion-Analysis
python -m jupyterlab analysis.ipynb
```

Run notebook cells from top to bottom. To execute as a script from the project directory:

```bash
python analysis.py
```

To rebuild the original dataset:

```bash
python generate_data.py
```

## Power BI / Tableau extension

This project includes a ready-to-use Power BI pack:
1. Import [`../tajamul_executive_theme.json`](../tajamul_executive_theme.json) in Power BI Desktop (`View -> Themes -> Browse for themes`).
2. Connect [`outputs/analysis_ready.csv`](outputs/analysis_ready.csv) and paste the DAX formulas from [`powerbi/measures.dax`](powerbi/measures.dax).
3. Follow [`powerbi/POWERBI_BUILD_GUIDE.md`](powerbi/POWERBI_BUILD_GUIDE.md) and insert [`../tajamul_avatar_circle.png`](../tajamul_avatar_circle.png) in the header bar.
4. Reconcile unfiltered totals against [`outputs/metrics.json`](outputs/metrics.json) and save your `.pbix` in the `powerbi/` folder.

## Limitations

One fixed-horizon outcome and independent users are assumed. The ordinary interval is approximate; no peeking or multiple-testing adjustment is included.

## Recommended next step

Pre-register power, guardrails and a minimum practically important effect before collecting real data.

## Interview preparation

- What decision does this analysis support and what is the unit of analysis?
- Why did you choose this denominator and how could another denominator mislead?
- What did the data checks and SQL reconciliation establish?
- Which finding would you investigate first and what evidence would change your recommendation?
- What does this dataset prevent you from concluding?

### Resume bullet template

“Built a reproducible a/b test of checkout conversion portfolio case study using Python and SQL, validated business metrics and delivered an offline dashboard with documented findings and limitations.”

Use this only after completing and understanding the project. Add a verified analysis metric if useful; do not describe simulated results as employer impact or claim an unmeasured percentage improvement.

### 60-second STAR answer

“In this simulated case study, a product team must decide whether evidence supports shipping a checkout treatment. My task was to estimate conversion lift, uncertainty and allocation balance at user level. I used Python and SQL to validate the source, calculate defined metrics and communicate the results through a dashboard. The resulting metrics are recorded above. I would next pre-register power, guardrails and a minimum practically important effect before collecting real data.”

## Technologies

Python, Pandas, NumPy, SQLite, Matplotlib, Jupyter and HTML. The A/B testing project additionally uses SciPy.

## Author

**Tajamul Khan**

[GitHub](https://github.com/tajamulkhann) · [LinkedIn](https://www.linkedin.com/in/tajamulkhann/) · [Instagram](https://www.instagram.com/tajamul.codes/) · [Mentorship](https://topmate.io/tajamulkhan)

## Let's Connect

<div align="center">
<a href="https://www.linkedin.com/in/tajamulkhann/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a>
<a href="https://www.instagram.com/tajamul.codes/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white"></a>
<a href="https://topmate.io/tajamulkhan"><img src="https://img.shields.io/badge/Topmate-FF0000?style=for-the-badge"></a>
<a href="https://www.whatsapp.com/channel/0029VaYs05jJkK7JKCesw42f"><img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white"></a>
<a href="https://t.me/tajamul_khan"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"></a>
<a href="https://substack.com/@tajamulkhan"><img src="https://img.shields.io/badge/Substack-FF6719?style=for-the-badge&logo=substack&logoColor=white"></a>
<a href="https://www.kaggle.com/tajamulkhan"><img src="https://img.shields.io/badge/Kaggle-035a7d?style=for-the-badge&logo=kaggle&logoColor=white"></a>
<a href="https://github.com/tajamulkhann"><img src="https://img.shields.io/badge/GitHub-12100E?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="https://medium.com/@tajamulkhan"><img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white"></a>
</div>

