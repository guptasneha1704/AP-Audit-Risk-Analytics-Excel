# Accounts Payable Audit & Risk Analytics | Advanced Excel

**Financial Audit, Risk & Business Performance Analytics** for a fictional company, *Nexora Industries Pvt. Ltd.*, FY 2025-26.

An end-to-end audit analytics project built entirely in Microsoft Excel. It simulates the Accounts Payable (AP) function of a mid-sized company and applies rule-based audit tests to identify duplicate invoices, purchase-order mismatches, overpayments, overdue payables, vendor concentration and budget deviations.

> **Disclaimer:** All data in this project is **synthetic**, generated for portfolio purposes. It does not represent any real company, vendor or person. Audit exceptions flagged in this project are **indicators for further investigation, not proof of fraud.**

![Executive Dashboard](screenshots/01_executive_dashboard.png)

---

## Key results at a glance

| Metric | Result |
|---|---|
| Invoices analysed | 10,130 (after removing 150 exact duplicate records) |
| Total invoice value | ₹190.80 Cr |
| Duplicate invoices detected | 200 rows (100 invoices entered twice) |
| Invoices paid twice | 50, with potential double payment of ₹85.52 lakh |
| Invoices exceeding PO tolerance | 430, with net excess billing of ₹1.03 Cr over approved PO value |
| Invoices without a purchase order | 150 (₹2.22 Cr) |
| Outstanding payables | ₹31.52 Cr, of which ₹14.12 Cr (44.8%) is more than 90 days overdue |
| Top 10 vendor share of spend | 50.4% |
| Budget utilization | 98.6% (5 of 8 departments over budget) |
| High-risk transactions | 125 invoices (₹4.83 Cr) triggering two or more audit rules |

Full findings: [Business Insights Report](docs/Business_Insights_Report.md)

---

## Tools and Excel version

- **Microsoft Excel 365 / Excel 2021 or later** (required for `XLOOKUP`, `IFS` and dynamic arrays)
- Power Query (data cleaning)
- Excel Tables and structured references
- Pivot Tables, Pivot Charts and Slicers
- Conditional Formatting

---

## Project architecture

```
RAW LAYER          Raw_Transactions (tblRaw) · Vendor_Master (tblVendor) · Department_Budget (tblBudget)
     │  Power Query (qry_Cleaned)
CLEAN LAYER        Cleaned_Data (tblClean) + 15 calculated audit columns
     │  COUNTIFS · SUMIFS · XLOOKUP · INDEX/MATCH
ANALYSIS LAYER     Duplicate_Detection · Reconciliation · Vendor_Analysis · Aging_Analysis
                   Budget_Analysis · Invoice_Analysis · Risk_Analysis
     │  Pivot Tables + Slicers
PRESENTATION       Pivot_Analysis → Executive_Dashboard (8 KPI cards, 6 charts, 3 slicers)
```

### Workbook sheets

| # | Sheet | Purpose |
|---|---|---|
| 1 | README | Project overview, assumptions and thresholds |
| 2 | Raw_Transactions | Original invoice data with data-quality issues (never edited) |
| 3 | Vendor_Master | 120 vendors with risk category, contract value and payment terms |
| 4 | Department_Budget | Allocated budget and actual expenditure by department and category |
| 5 | Cleaned_Data | Power Query output with calculated audit columns |
| 6 | Invoice_Analysis | Monthly trend, payment method mix, department-wise spend |
| 7 | Duplicate_Detection | Duplicate and double-paid invoices, by department |
| 8 | Reconciliation | Invoice vs PO and payment vs invoice reconciliation |
| 9 | Vendor_Analysis | Vendor spend, top 10 vendors, concentration and risk-wise spend |
| 10 | Aging_Analysis | Outstanding payables by aging bucket |
| 11 | Budget_Analysis | Budget vs actual variance and utilization |
| 12 | Risk_Analysis | Audit exception register and risk-level distribution |
| 13 | Pivot_Analysis | Pivot tables feeding the dashboard |
| 14 | Executive_Dashboard | Interactive management dashboard |

---

## Dataset

| Dataset | Records | Description |
|---|---|---|
| Invoice transactions | 10,280 raw / 10,130 clean | 15 fields: invoice, vendor, dates, department, category, PO, amounts, status, method |
| Vendor master | 120 | Vendor profile, risk category, contract value, payment terms |
| Department budget | 24 | 8 departments × 3 budget categories |

Controlled data-quality issues and audit exceptions were intentionally introduced, including duplicate records, missing values, inconsistent text, dates and amounts stored as text, PO mismatches, overpayments, late payments, unusual amounts, unregistered vendors and threshold-avoidance patterns. A separate answer-key file was used to validate the detection rules.

See the [Data Dictionary](docs/Data_Dictionary.md) for field definitions.

---

## Methodology

### 1. Data cleaning (Power Query)
- Trimmed extra spaces from text fields
- Standardised department, payment status and payment method labels (for example, `H.R.`, `hr`, `Human Resources` → `HR`)
- Distinguished expected blanks from errors: a blank payment method on an unpaid invoice became **Not Applicable**, while a blank on a paid invoice became **Not Recorded**
- Converted dates stored as text (Indian `dd/mm/yyyy` order) and amounts stored as text (`Rs. 1,99,857.79`) into proper data types
- Removed 150 exact duplicate records; near-duplicates with new invoice IDs were **retained** as audit findings
- Preserved the raw data separately

### 2. Calculated audit columns
Vendor name and risk lookup (`XLOOKUP`), due-date completion (`IF`), days overdue and aging bucket (`IF`, `OR`, `IFS`, date functions), PO variance (`IFERROR`, `ABS`, `AND`), duplicate flag (`COUNTIFS` on a composite key), overpayment, high-value, late-payment flags, exception count and risk level.

### 3. Analysis
Seven analysis sheets built with `COUNTIFS`, `SUMIFS`, `AVERAGEIFS`, `INDEX/MATCH`, `LARGE` and `SUMPRODUCT`, each with completeness checks (category totals reconcile to 10,130 invoices and ₹190.80 Cr).

### 4. Dashboard
Six pivot tables with pivot charts, connected through three slicers (Department, Payment Status, Risk Level).

Formula details: [Formula Reference Guide](docs/Formula_Reference.md)

---

## Audit rules and thresholds

| # | Rule | Logic |
|---|---|---|
| 1 | Duplicate invoice | Same Vendor ID + Vendor Invoice No appears more than once |
| 2 | PO mismatch | \|Invoice − PO\| / PO > 5% **and** \|Invoice − PO\| > ₹1,000 |
| 3 | No purchase order | PO Amount is blank |
| 4 | Overpayment | Payment Amount > Invoice Amount |
| 5 | High-value transaction | Invoice Amount > ₹10,00,000 |
| 6 | Late payment | Payment Date > Due Date |
| 7 | Unregistered vendor | Vendor ID not found in Vendor Master |
| 8 | Invalid amount | Invoice Amount ≤ 0 |
| 9 | Threshold avoidance | ₹4,90,000 ≤ Invoice Amount < ₹5,00,000 (assumed approval limit ₹5,00,000) |
| 10 | Payment before invoice | Payment Date < Invoice Date |

**Risk level:** High = 2 or more rules triggered · Medium = 1 rule · Low = none

### Assumptions
- Reporting date: **31-Mar-2026** (end of FY 2025-26)
- Currency: INR; 1 Cr = ₹1,00,00,000
- Missing due dates are derived as Invoice Date + vendor payment terms
- Outstanding amount = Invoice Amount − Payment Amount for invoices not fully paid
- Aging buckets: Not Overdue, 1–30, 31–60, 61–90 and 90+ days past due

---

## Rule validation

Detection results were compared against the answer key of intentionally planted issues:

| Rule | Detected | Planted | Result |
|---|---|---|---|
| Duplicate invoices | 200 | 200 | Match |
| PO mismatch | 430 | 430* | Match |
| No PO | 150 | 150 | Match |
| Overpayment | 75 | 75* | Match |
| High value | 30 | 30 | Match |
| Unregistered vendor | 25 | 25 | Match |
| Invalid amount | 25 | 25 | Match |
| Payment before invoice | 20 | 20 | Match |
| Threshold avoidance | 73 | 40 | 33 false positives |

\* Includes overlap with invalid-amount records, as documented in the answer key.

The threshold-avoidance rule produced 33 false positives (normal invoices that naturally fall in the ₹4.90–5.00 lakh band). Reviewing the flagged invoices by vendor isolated the suspicious pattern: four vendors each submitted exactly 10 invoices in the band.

---

## Screenshots

**Power Query cleaning steps**
![Power Query](screenshots/02_power_query_steps.png)

**Calculated audit columns in Cleaned_Data**
![Cleaned Data](screenshots/03_cleaned_data.png)

**Duplicate detection**
![Duplicate Detection](screenshots/04_duplicate_detection.png)

**Audit exception register and risk levels**
![Risk Analysis](screenshots/05_risk_analysis.png)

**Interactive filtering: dashboard with the Finance department selected**
![Slicer demo](screenshots/06_slicer_demo.png)

---

## Repository structure

```
├── Nexora_Audit_Project.xlsx        Main workbook
├── data/
│   ├── Nexora_AP_Raw_Data.xlsx      Synthetic raw data
│   └── Injected_Issues_Log.xlsx     Answer key of planted issues (used for rule validation)
├── docs/
│   ├── Business_Insights_Report.md
│   ├── Data_Dictionary.md
│   ├── Formula_Reference.md
│   └── Sheetwise_Formula_Guide.pdf  Every formula, sheet by sheet and cell by cell
├── screenshots/                     Dashboard and analysis screenshots
└── README.md
```

---

## Skills demonstrated

Data cleaning and validation · Power Query · Advanced Excel formulas · Reconciliation · Duplicate detection · AP aging · Vendor concentration analysis · Budget variance analysis · Rule-based audit analytics · Risk scoring · Pivot tables · Dashboard design · Business storytelling

---

## Author

**Sneha Gupta**
B.Tech Computer Science (Data Science), Hindustan College of Science and Technology, Class of 2027

[LinkedIn](https://www.linkedin.com/in/sneha-gupta-385a6330b) · [GitHub](https://github.com/guptasneha1704)
