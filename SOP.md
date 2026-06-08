# Standard Operating Procedure: Project Controls Data Workflow

**Document ID:** SOP-PC-001  
**Project:** Hudson Tunnel Project (HTP) — Controls Simulation  
**Effective Date:** June 2026  
**Owner:** Project Controls Analyst  
**Review Cycle:** Quarterly  

---

## 1. Purpose

This SOP defines how to collect, validate, analyze, and report project performance data for the Hudson Tunnel Project (HTP) controls simulation. It ensures consistent Earned Value Management (EVM) reporting, PMIS maintenance, dashboard refresh, and quality review before any output is shared with stakeholders.

**Related documents:** [README.md](README.md) (dashboard build guide) · [evm_dashboard_data.csv](evm_dashboard_data.csv) · [HTP_Project_Controls.twb](HTP_Project_Controls.twb)

---

## 2. Scope

This procedure applies to anyone maintaining:

- Master Issues Log, Change Register, and Lessons Learned  
- Schedule Tracker and Risk Register (PMIS workbook)  
- Cost / EVM performance data and status flags  
- Tableau dashboards and GitHub repository updates  

---

## 3. Definitions

| Term | Definition |
|------|------------|
| **PMIS** | Project Management Information System — Excel workbook holding project registers |
| **EVM** | Earned Value Management (PV, EV, AC, SPI, CPI, SV, CV) |
| **QA/QC** | Quality Assurance / Quality Control review before reports are distributed |
| **BAC** | Budget at Completion |
| **Exception report** | Subset of projects or work packages outside tolerance (At Risk, Critical, SV > 14 days) |

---

## 4. Repository Contents

| File | Role |
|------|------|
| `evm_dashboard_data.csv` | Cost / EVM source for Tableau (1,353 NYC capital projects, period 202601) |
| `HTP_Project_Controls.twb` | Tableau workbook (Schedule dashboard) |
| `HTP_Project_Controls_PMIS.xlsx` | PMIS workbook — Schedule Tracker, Risk Register, Issues Log, etc. *(maintained locally; regenerate or export as needed)* |
| `README.md` | Dashboard field mappings and build instructions |
| `SOP.md` | This document |

---

## 5. Data Sources

### 5.1 Cost / EVM data (real public data)

1. Download the [NYC Capital Projects Dashboard](https://data.cityofnewyork.us/City-Government/Capital-Projects-Dashboard-Citywide-Budget-and-Sch/fb86-vt7u) CSV after each OMB reporting release (typically January, May, September).  
2. Filter to transit / transportation portfolio (DOT, tunnels, bridges, rail, etc.).  
3. Derive EVM metrics (see Section 6) and export an updated `evm_dashboard_data.csv`.  
4. Commit the new CSV to this repository with the reporting period noted in the commit message.

### 5.2 Schedule and risk data (HTP simulation)

1. Maintain `HTP_Project_Controls_PMIS.xlsx` with current work package dates, variance, issues, changes, and risks.  
2. Schedule Tracker covers **12 work packages** (WP-01 through WP-12).  
3. Risk Register covers **8 active risks** with probability, impact, score, mitigation, and owner.

---

## 6. EVM Calculation Procedure

The NYC Open Data source provides budget and spend but **not** native EVM fields. Derive metrics as follows:

| Metric | Derivation |
|--------|------------|
| **AC** | `spend_to_date` (actual cost) |
| **BAC** | `total_budget` (committed budget) |
| **EV** | BAC × physical % complete (phase-weighted, reconciled with spend ratio) |
| **PV** | BAC × planned schedule % complete (milestone dates or phase proxy) |
| **SPI** | EV ÷ PV |
| **CPI** | EV ÷ AC |
| **SV** | EV − PV (dollars) |
| **CV** | EV − AC |

### Performance thresholds

| Status | Trigger |
|--------|---------|
| **On Track** | SPI ≥ 0.90 AND CPI ≥ 0.90 |
| **At Risk** | SPI < 0.90 OR CPI < 0.90 |
| **Critical** | SPI < 0.75 OR CPI < 0.75 |

*Current portfolio (202601): 806 On Track · 222 At Risk · 325 Critical*

---

## 7. PMIS Entry Standards

| Register | When to update | Required fields | ID format |
|----------|----------------|-----------------|-----------|
| Master Issues Log | Within 24 hrs of issue identification | Issue ID, Owner, Priority, Status, Linked WP | `ISS-###` |
| Change Register | On change request submission | Cost/schedule impact, approval status | `CHG-###` |
| Lessons Learned | Phase gate or monthly controls meeting | Phase, category, recommendation | `LL-###` |
| Schedule Tracker | Weekly or when dates slip | Planned/actual dates, % complete, SV (days) | `WP-##` |
| Risk Register | Monthly risk workshop | Probability, impact, mitigation, owner | `R-###` |

**Schedule variance (days) — dashboard color rules:**

- Green: SV ≤ 0  
- Amber: SV 1–14 days  
- Red: SV > 14 days → add to exception KPI (currently **4 work packages**)

---

## 8. Dashboard Refresh Procedure

| Dashboard | Frequency | Data source |
|-----------|-----------|-------------|
| Schedule (Gantt + KPI) | Weekly | PMIS → Schedule Tracker |
| Cost / EVM | Monthly (post-OMB release) | `evm_dashboard_data.csv` |
| Risk heatmap | Monthly | PMIS → Risk Register |

**Steps:**

1. Complete PMIS updates and QA checklist (Section 9).  
2. Replace `evm_dashboard_data.csv` if a new reporting period is available.  
3. Open `HTP_Project_Controls.twb` in Tableau → refresh data connections.  
4. Verify KPI cards and exception filters match QA totals.  
5. Publish to Tableau Public (optional) and update README with the live URL.  
6. Commit updated files to GitHub.

---

## 9. QA/QC Checklist (before any report goes out)

The Project Controls Analyst completes this review; the Project Controls Lead approves distribution.

- [ ] EVM row count is ~1,350 projects (flag if ±5% change vs prior period without explanation)  
- [ ] No duplicate `fms_id` values in the cost dataset  
- [ ] CPI and SPI values are numeric (no divide-by-zero blanks on active projects)  
- [ ] At Risk / Critical counts match manual spot-check of threshold rules  
- [ ] Schedule Tracker RAG colors match current SV (days) values  
- [ ] All Critical work packages (SV > 14 days) appear on the exception KPI  
- [ ] Risk scores = Probability × Impact; red cells ≥ 15  
- [ ] Issues Log and Change Register statuses are current  
- [ ] Dashboard totals match CSV / PMIS source (±$1,000 tolerance on dollar KPIs)  

---

## 10. Version Control (GitHub)

| Item | Method |
|------|--------|
| CSV / workbook / Tableau files | Commit to `main` with descriptive message, e.g. `Update EVM data — 202601 OMB release` |
| SOP or methodology changes | Separate commit; note version in Section 11 |
| Archive | Git history retains prior versions; tag releases per reporting period if needed |

**Do not commit:** local file paths, credentials, or unpublished personal data.

---

## 11. Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | June 2026 | Srishti Chatterjee | Initial release — SOP-PC-001 |

---

## 12. Escalation (simulation)

| Condition | Action |
|-----------|--------|
| CPI or SPI < 0.75 on a project > $10M | Log issue in Master Issues Log within 48 hrs |
| Work package SV > 14 days on critical path | Schedule recovery review within 1 week |
| Data source unavailable | Use prior period; document assumption in commit message and Issues Log |
