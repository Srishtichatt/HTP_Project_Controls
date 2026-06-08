# HTP Project Controls Dashboards

Project controls simulation for the **Hudson Tunnel Project (HTP)** / Gateway Program — schedule, cost (EVM), and risk reporting using PMIS data and NYC Open Data.

**Documentation:** [SOP.md](SOP.md) — Standard Operating Procedure (SOP-PC-001) for data workflow, EVM rules, PMIS entry standards, and QA/QC before reporting.

---

## Dashboard Build Guide

Use the exported `evm_dashboard_data.csv` and the PMIS workbook tabs to build three dashboards in **Tableau Public** or **Power BI Desktop**.

## 1. Schedule Dashboard

**Data source:** `outputs/HTP_Project_Controls_PMIS.xlsx` → Schedule Tracker tab

| Visual | Field mapping |
|--------|---------------|
| Gantt chart | Planned Start / Planned Finish on columns; Work Package on rows |
| Color encoding | Schedule Variance (days): green ≤ 0, amber 1–14, red > 14 |
| KPI card | Count of work packages with SV > 14 days |

**Tableau tip:** Use a dual-axis Gantt with `DATEDIFF('day', [Planned Start], [Planned Finish])` for bar length.

## 2. Cost Dashboard

**Data source:** `evm_dashboard_data.csv`

| Visual | Field mapping |
|--------|---------------|
| Bar chart | BAC vs AC by `managing_agency` or `borough` |
| Line chart | CPI trend by `reporting_period` (if multi-period data loaded) |
| KPI cards | Portfolio CPI, portfolio SPI, total At Risk count |

Filter to `Status = 'At Risk'` or `Status = 'Critical'` for the exception report view.

## 3. Risk Heatmap

**Data source:** `outputs/HTP_Project_Controls_PMIS.xlsx` → Risk Register tab

| Visual | Field mapping |
|--------|---------------|
| 5×5 matrix | Probability (columns) × Impact (rows), sized by count of risks |
| Color | Risk Score: green ≤ 8, amber 9–14, red ≥ 15 |
| Detail table | Risk ID, Description, Mitigation, Owner |

## Publishing

- **Tableau Public:** File → Save to Tableau Public → paste URL in repo README
- **Power BI:** Save `.pbix` to this folder; publish to Power BI Service for sharing

Training: [Tableau Public Learning](https://public.tableau.com/learn/training)
