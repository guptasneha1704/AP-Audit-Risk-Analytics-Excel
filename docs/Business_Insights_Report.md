# Business Insights Report

**Nexora Industries Pvt. Ltd. | Accounts Payable Audit & Risk Analytics | FY 2025-26**

> All data is synthetic and was generated for portfolio purposes. Every figure in this report is calculated from the project workbook (`Nexora_Audit_Project.xlsx`). Exceptions are indicators for further investigation, not proof of fraud.

---

## 1. Management executive summary

The Accounts Payable ledger for FY 2025-26 contains 10,130 invoices worth ₹190.80 Cr, issued by 120 registered vendors and 2 unregistered vendors. Rule-based testing identified control weaknesses in four areas:

1. **Duplicate payments.** 50 invoices were paid twice, a potential double payment of ₹85.52 lakh.
2. **Billing above approved purchase orders.** 430 invoices exceeded the 5% PO tolerance, with a net excess of ₹1.03 Cr over approved PO value, and a further 150 invoices (₹2.22 Cr) were processed without any purchase order.
3. **Payment backlog.** ₹31.52 Cr was outstanding at year-end, of which ₹14.12 Cr (44.8%) was more than 90 days overdue.
4. **Concentration and budget pressure.** The top 10 vendors received 50.4% of total spend, and 5 of 8 departments exceeded their budgets.

A composite risk score classified 125 invoices (₹4.83 Cr) as **High Risk** because each triggered two or more audit rules. These invoices are the recommended starting point for detailed investigation.

---

## 2. Ten business insights

| # | Insight | Supporting figures | Source sheet |
|---|---|---|---|
| 1 | **Half of all spend goes to 10 vendors.** Nexora depends heavily on a small vendor base. | Top 10 vendors: 50.4% of spend. Top 5: 36.3%. Largest vendor (Chambal Polymers Ltd): ₹21.80 Cr, 11.4%. | Vendor_Analysis |
| 2 | **Spending rises sharply at year-end.** | Apr–Nov average: ₹14.47 Cr per month. Jan–Mar average: ₹19.21 Cr per month (+32.8%). Q4 (Jan–Mar) accounts for 30.2% of annual spend. Peak month: Jan-26, ₹19.72 Cr. | Invoice_Analysis |
| 3 | **R&D is the largest spending department.** | R&D: ₹42.43 Cr (22.2% of spend), followed by Procurement (₹29.26 Cr) and Operations (₹28.17 Cr). | Invoice_Analysis |
| 4 | **Overall budget is nearly fully used, but overruns are hidden by underspends.** | Utilization: 98.6% (₹171.43 Cr of ₹173.84 Cr). 5 departments overspent by ₹3.34 Cr combined; R&D, IT and Finance underspent by ₹5.75 Cr. | Budget_Analysis |
| 5 | **Marketing has the largest budget overrun.** | Marketing: 106.2% utilization, ₹1.30 Cr over budget. Procurement: 103.8%, ₹0.97 Cr over. | Budget_Analysis |
| 6 | **A large share of payables is long overdue.** | Outstanding: ₹31.52 Cr across 2,035 invoices. Overdue: 1,379 invoices, ₹20.68 Cr (65.6% of outstanding). 90+ days: 919 invoices, ₹14.12 Cr. | Aging_Analysis |
| 7 | **About 1 in 9 payments is made late.** | 950 of 8,685 payments (10.9%) were made after the due date, covering invoices worth ₹19.12 Cr. | Risk_Analysis |
| 8 | **Electronic transfers dominate payments.** | NEFT: 46% of amount paid. RTGS: 34%. Cheque: 14%. UPI and credit card together: 5%. | Invoice_Analysis |
| 9 | **High-risk vendors receive a significant share of spend.** | Vendors rated High Risk in the vendor master received 16.8% of spend across 1,332 invoices. | Vendor_Analysis |
| 10 | **Most invoices are clean; risk is concentrated.** | Low risk: 8,293 invoices (81.9%). Medium: 1,712 (16.9%). High: 125 (1.2%), worth ₹4.83 Cr. | Risk_Analysis |

---

## 3. Five audit observations

### Observation 1: Duplicate invoices and double payments
- **Condition:** 200 invoice records share the same Vendor ID and Vendor Invoice Number under different system invoice IDs (100 invoices entered twice). In 50 cases, both copies were paid.
- **Impact:** Potential double payment of ₹85.52 lakh. Duplicates appear across all departments, with the highest counts in Procurement (33 rows) and Operations (32 rows).
- **Root cause (indicative):** The AP system does not block entry of an invoice number already recorded for the same vendor.

### Observation 2: Invoices billed above approved purchase orders
- **Condition:** 430 invoices differ from their PO by more than 5% and ₹1,000. Of these, 315 (73%) were billed above the PO value.
- **Impact:** Net excess billing of ₹1.03 Cr over approved PO value (invoice value ₹8.28 Cr against PO value ₹7.25 Cr).
- **Root cause (indicative):** Three-way matching (PO, goods receipt, invoice) is not enforced before payment approval.

### Observation 3: Invoices processed without a purchase order
- **Condition:** 150 invoices (₹2.22 Cr) have no linked PO.
- **Impact:** Spend bypassed the procurement approval process, so there is no evidence that the purchase was authorised before the invoice was received.

### Observation 4: Payments to unregistered vendors and unrecorded payment methods
- **Condition:** 25 invoices (₹43.03 lakh) were paid to 2 vendor IDs that do not exist in the vendor master. Separately, 150 paid invoices (₹2.67 Cr paid) have no payment method recorded, and 120 invoices (₹2.11 Cr) have no department assigned.
- **Impact:** Payments to unverified parties and incomplete payment records weaken the audit trail and increase the risk of fictitious-vendor payments.

### Observation 5: Overpayments, invalid amounts and threshold patterns
- **Condition:**
  - 60 invoices were paid above their invoice value, with ₹6.10 lakh excess.
  - 25 invoices carry zero or negative amounts; 15 negative-value invoices bring the total overpayment count to 75 (₹11.61 lakh).
  - 20 payments are dated before their invoice date.
  - 73 invoices (₹3.61 Cr) fall just below the assumed ₹5,00,000 approval limit. Of these, 40 come from four vendors with exactly 10 invoices each: Deccan Paper Co Ltd, Yamuna Stationers LLP, Brahmaputra Property Care Pvt Ltd and Pennar Property Care Pvt Ltd.
- **Impact:** These patterns indicate weak payment validation and possible invoice splitting to avoid approval limits. The remaining 33 band invoices appear to be normal transactions (false positives).

---

## 4. Five actionable recommendations

| # | Recommendation | Addresses | Expected benefit |
|---|---|---|---|
| 1 | **Recover the ₹85.52 lakh of double payments and add a hard duplicate check** in the AP system on Vendor ID + Vendor Invoice No + Amount. | Observation 1 | Prevents future double payments; recovers cash |
| 2 | **Enforce three-way matching** (PO, goods receipt, invoice) with automatic hold for invoices above the 5% tolerance, and mandate a PO for all purchases above a defined value. | Observations 2, 3 | Stops payment of ₹1.03 Cr-type excess billing; restores approval control |
| 3 | **Clear the 90+ day backlog** (₹14.12 Cr) through a weekly overdue review, prioritising vendors with the highest outstanding balances, and track a "% paid on time" KPI. | Insight 6, 7 | Protects vendor relationships; avoids late-payment penalties |
| 4 | **Strengthen vendor master controls:** block payments to vendor IDs not in the master, re-verify the 2 unregistered vendors, and develop alternative suppliers for the top 5 vendors (36.3% of spend). | Observation 4, Insight 1 | Reduces fictitious-vendor and supply-concentration risk |
| 5 | **Investigate the four vendors with repeated invoices just below the approval limit** and review the 125 high-risk invoices first; make payment method and department mandatory fields at entry. | Observation 5, Insight 10 | Focuses audit effort; detects invoice splitting; completes the audit trail |

---

## 5. Financial risk summary

| Risk area | Exposure | Invoices | Priority |
|---|---|---|---|
| Overdue payables (90+ days) | ₹14.12 Cr | 919 | High |
| Excess billing over PO (net) | ₹1.03 Cr | 315 above PO | High |
| Double payments | ₹85.52 lakh | 50 | High |
| Invoices without PO | ₹2.22 Cr | 150 | Medium |
| Threshold-band invoices | ₹3.61 Cr | 73 (40 suspicious) | Medium |
| Payments to unregistered vendors | ₹43.03 lakh | 25 | Medium |
| Overpayments (excess paid) | ₹11.61 lakh | 75 | Medium |
| Payments before invoice date | ₹27.33 lakh invoice value | 20 | Low |

*Exposures overlap and should not be added together; one invoice can trigger more than one rule.*

---

## 6. Scope and limitations

- The analysis covers one financial year of synthetic data. Trends should not be generalised beyond this dataset.
- Rules are deterministic and threshold-based. The threshold-avoidance rule produced 33 false positives, which shows why flagged items need human review.
- Goods-receipt data was not available, so PO mismatches cannot distinguish between over-billing and legitimate price or quantity changes.
- Vendor-level controls such as registration-date checks and contract-value limits were outside the scope of this workbook and are recommended as future extensions.
