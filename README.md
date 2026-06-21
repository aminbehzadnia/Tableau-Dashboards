# Tableau Dashboards — Data Visualization & Storytelling

Two interactive **Tableau** dashboards built for data visualization and storytelling: an **HR Analytics** dashboard analysing employee attrition, and an **interactive Sales Pipeline** dashboard for a retail business. Each dashboard combines KPIs, multiple linked visualizations, and interactive filters to turn raw data into decisions.

> MSc Data Analytics — Visualization and Storytelling using Tableau module.

## 1. HR Analytics Dashboard

An employee-attrition dashboard built on the IBM HR Analytics dataset (1,470 employees), designed to help HR leaders understand *who* is leaving and *why*.

![HR Analytics Dashboard](images/hr_analytics_dashboard.png)

**Highlights**
- Five headline KPIs: active employees, attrition rate, average tenure, average monthly income, and diversity ratio.
- Attrition broken down by age group, department (with a gender filter), job role and income, performance rating, and work-life balance / overtime.
- An attrition-trend chart by years at company that surfaces early-tenure (0–3 year) risk.
- Interactive filters for over-time status, gender, age group, and attrition.

**Key insights:** Sales and Laboratory Technician roles show higher attrition; risk concentrates in the first three years; and attrition affects some high performers, not only low performers.

- Workbook: [`workbooks/HR-Analytics.twbx`](workbooks/HR-Analytics.twbx)
- Dataset: [`data/HR-Employee-Attrition.csv`](data/HR-Employee-Attrition.csv)

## 2. Interactive Sales Pipeline Dashboard

A sales-pipeline storytelling dashboard for "NextGen Retail Ltd," giving sales leadership real-time visibility into revenue trends, pipeline health, and team performance.

![Sales Pipeline Dashboard](images/sales_pipeline_dashboard.png)

**Highlights**
- KPIs: average deal size, conversion rate, monthly target achievement, pipeline coverage, and total revenue.
- Monthly revenue growth trend, revenue contribution by region (filled map), high-value deals by win probability, top-performing sales reps, and opportunity drop-off across pipeline stages.
- Built as a Tableau Story to walk the viewer through the narrative.

**🔗 Live interactive version on Tableau Public:** [Sales Pipeline Story](https://public.tableau.com/app/profile/tableau.developer4319/viz/Sales_pipeline/Story1)

- Workbook: [`workbooks/Sales_pipeline.twbx`](workbooks/Sales_pipeline.twbx)
- Dataset: [`data/Sales-Pipeline-Dataset.xlsx`](data/Sales-Pipeline-Dataset.xlsx)

## Tech Stack

| Area | Tools |
|------|-------|
| Visualization | Tableau Desktop / Tableau Public |
| Techniques | KPIs, calculated fields, dashboard actions & filters, filled maps, Tableau Story |
| Data | CSV, Excel |

## Repository Structure

```
Tableau-Dashboards/
├── README.md
├── images/        # Dashboard preview images (shown above)
├── workbooks/     # Packaged Tableau workbooks (.twbx)
├── data/          # Source datasets
└── report/        # Written reports + assignment brief (PDF)
```

## How to View

- **Quickest:** open the live version on Tableau Public (link above) — no install needed.
- **Locally:** open the `.twbx` files in [Tableau Desktop](https://www.tableau.com/products/desktop) or the free [Tableau Public](https://public.tableau.com/) app. The packaged workbooks already include their data.

## Notes

These dashboards were produced as academic assignments and are shared here as part of my data analytics portfolio.
