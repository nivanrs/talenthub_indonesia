# The HR Employee Retention Model — TalentHub Indonesia

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

MVP in excel are here: (Google Sheets)[https://docs.google.com/spreadsheets/d/18vT0DmsF2deWhQizvV7OAN1tKUBTwi1iOAstwQQMq3A/edit?usp=sharing]

## Overview

This is a personal end-to-end HR analytics project I built to explore employee attrition patterns using a realistic Indonesian company dataset. The goal was to practice the full data analysis workflow — from raw data cleaning through statistical analysis to an interactive Excel dashboard — and to produce actionable, evidence-based retention recommendations. The dataset covers **TalentHub Indonesia**, a fictional company, and includes 2,010 employee records spanning 2018–2026.


---

## Data Source

| Property | Value |
|---|---|
| File | `dataset/data.csv` |
| Data Period | 2018-01-01 to 2026-03-31 |
| Raw Records | 2,010 rows |
| Analysis Date | 2026-02-22 |

### Columns

| Column | Type | Description |
|---|---|---|
| `EmployeeID` | string | Unique employee identifier (e.g. `EMP_0001`) |
| `Name` | string | Employee full name |
| `Department` | string | Department (Engineering, Finance, HR, etc.) |
| `JoinDate` | date | Date the employee joined the company |
| `LastPromotionDate` | date | Date of last promotion (NULL = never promoted) |
| `Salary` | float | Monthly salary in IDR |
| `PerformanceScore` | float | Performance rating (1.0–5.0 scale) |
| `Satisfaction` | float | Job satisfaction score (1.0–5.0 scale) |
| `WorkHours` | float | Average daily work hours |
| `IsResigned` | string | `"Yes"` if employee has resigned, `"No"` if still active |

---

## Project Scope

This project is organized into four natural phases:

- **Data Cleaning** — Import the raw CSV, detect anomalies (missing values, duplicates, outliers), remove invalid records, and engineer derived features (`Tenure_Years`, `Sat_Floor`)
- **Attrition Risk Analysis** — Calculate overall attrition rate and break it down by department, tenure cohort, and satisfaction score; build a cross-tab heatmap to surface high-risk segments
- **Visualization & Dashboard** — Produce 4 charts (department bar, tenure area, satisfaction bar, heatmap) and embed them into a professional Excel dashboard with KPI cards
- **Recommendations** — Write evidence-based action plans targeting early-tenure retention, satisfaction improvement, and high-attrition departments

---

## Key Findings

### Data Cleaning

| Step | Count |
|---|---|
| Raw records | 2,010 |
| Records removed — date filter | 0 |
| Duplicates removed | 10 |
| Missing values removed (Salary: 4, PerformanceScore: 6, Satisfaction: 10) | 20 |
| WorkHours outliers >16h (documented only, not removed) | 5 |
| **Clean records** | **1,980** |

### Attrition Analysis

| Metric | Value |
|---|---|
| Total employees (clean) | 1,980 |
| Active employees | 1,589 |
| Resigned employees | 391 |
| **Overall attrition rate** | **19.75%** |

**Attrition by department:**

| Department | Total | Resigned | Attrition Rate |
|---|---|---|---|
| Customer Support | 270 | 57 | **21.11%** ← highest |
| HR | 276 | 58 | 21.01% |
| Finance | 302 | 62 | 20.53% |
| Marketing | 260 | 53 | 20.38% |
| Operations | 311 | 61 | 19.61% |
| Sales | 298 | 55 | 18.46% |
| Engineering | 263 | 45 | **17.11%** ← lowest |

**Satisfaction score vs attrition rate:**

| Satisfaction (Floor) | Total | Resigned | Attrition Rate |
|---|---|---|---|
| 1 | 45 | 34 | **75.56%** |
| 2 | 392 | 211 | 53.83% |
| 3 | 748 | 145 | 19.39% |
| 4 | 587 | 1 | 0.17% |
| 5 | 208 | 0 | 0.00% |

> Employees with satisfaction score ≤ 2 account for the vast majority of resignations. Score 1–2 vs score 4–5 is night-and-day.

**Peak attrition by tenure:** Year 3 (23.32%)

---

## Project Structure

```
talenthub_indonesia/
├── dataset/
│   ├── data.csv                        # Raw employee data (2,010 rows)
│   └── data.xlsx                       # Same data in Excel format
├── HR_Retention_Analysis.ipynb         # Main analysis notebook
├── HR_Retention_Analysis_TalentHub.xlsx # Final Excel dashboard (output)
├── chart_dept_attrition.png            # VIZ 1: Attrition by department
├── chart_tenure_resignation.png        # VIZ 2: Resignation by tenure
├── chart_satisfaction_attrition.png    # VIZ 3: Satisfaction vs attrition
├── chart_heatmap.png                   # VIZ 4: Satisfaction × Dept heatmap
├── HR Retention Analysis - windata.id.pdf  # Reference analysis document
└── README.md
```

**Excel dashboard sheets:**

| Sheet | Contents |
|---|---|
| Raw Data | Original 2,010 rows with alternating-row styling |
| Anomaly Log | 35 anomaly records with colour-coded type (red/yellow/blue) |
| Cleaned Data | 1,980 clean rows with engineered features (Tenure_Years, Sat_Floor) |
| Attrition Analysis | KPI cards + 4 analysis tables + conditional-format heatmap |
| Dashboard | 4 embedded charts + KPI banner |
| Recommendations | Formatted narrative with evidence-based retention recommendations |

---

## How to Run

```bash
# 1. Install dependencies
pip install pandas numpy matplotlib seaborn openpyxl

# 2. Launch notebook (run from the talenthub_indonesia/ directory)
jupyter notebook HR_Retention_Analysis.ipynb
```

Run all cells top-to-bottom. The notebook will:
- Load `dataset/data.csv`
- Clean and engineer features
- Generate the 4 chart PNG files
- Export `HR_Retention_Analysis_TalentHub.xlsx`

---

## Results Summary

| Metric | Expected Value |
|---|---|
| Jumlah Karyawan Bersih | **1,980** |
| Total Salary (after cleaning) | **Rp 20,436,500,108.00** |
| Overall Attrition Rate | **19.75%** |
| Highest Attrition Dept | **Customer Support (21.11%)** |
| Lowest Attrition Dept | **Engineering (17.11%)** |
| Satisfaction Score 1 Attrition | **75.56%** |
| Peak Tenure Attrition (Year 3) | **23.32%** |

---
