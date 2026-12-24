# SaaS Revenue Retention & Churn Audit

An Excel commercial-analytics workbook and executive report auditing 600 B2B SaaS accounts across industries, contract types, regions, and risk tiers to surface retention and revenue-at-risk signals.

## Repository Contents
- `saas_financial_model.xlsx` — Multi-sheet workbook (`01_Executive_Summary`, `02_Cohort_Analytics`, `03_Data_Engine`, `04_Documentation`).
- `saas_churn_risk_Executive_audit_report.pdf` — Executive report summarizing retention findings, risk scoring, and revenue exposure.
- `dashboard_preview.jpeg` — Screenshot preview of the executive dashboard.

![Dashboard Preview](dashboard_preview.jpg)

## Workbook Architecture
- **01_Executive_Summary:** Top-line commercial KPIs (Active MRR, Gross Churn Rate, Revenue at Risk, Average Enterprise LTV).
- **02_Cohort_Analytics:** Segment breakdowns cross-tabulating Monthly Revenue by industry and risk tier (`CRITICAL RISK`, `MODERATE RISK`, `HEALTHY`).
- **03_Data_Engine:** Account-level table (600 accounts) tracking `Contract_Type`, `Monthly_Revenue`, `Account_Status`, `Churn_Date`, `Support_Tickets_30D`, `region`, and `Contient`.
- **04_Documentation:** In-workbook audit notes and scope documentation.

## Key Metrics & Scope
- **Dataset Size:** 600 B2B SaaS accounts (portfolio/audit exercise; verify source/synthetic status before external claims).
- **Headline Snapshot:** ~$1.07M active MRR, ~24.2% gross churn rate, ~$6.66M revenue at risk, and ~$152.9K average enterprise LTV in the current sheet outputs.

## Business Development & CS Implications
- **Expansion vs. Save Playbooks:** Segment accounts with elevated support-ticket load and `CRITICAL RISK` flags for early CSM/AE intervention before renewal windows.
- **Pricing & Packaging:** Compare `Monthly` vs. `Multi-Year` cohorts to see where upfront commitments lower churn.

## Limitations & Next Steps
- Document exact formula definitions for LTV and Revenue at Risk directly on `04_Documentation`.
- Add a clean net-dollar-retention (NDR) bridge and a short data-dictionary table for columns like `Contient`.
