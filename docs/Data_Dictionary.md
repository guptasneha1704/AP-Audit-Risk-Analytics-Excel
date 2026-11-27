# Data Dictionary

**Nexora Industries Pvt. Ltd. | AP Audit & Risk Analytics | FY 2025-26**

All data is synthetic. Currency is INR. Dates use the Indian `dd-mm-yyyy` format.

---

## 1. Raw_Transactions (`tblRaw`)

10,280 rows of invoice data, including intentionally introduced data-quality issues. This sheet is never edited.

| Field | Type | Description | Example |
|---|---|---|---|
| Invoice ID | Text | System-generated unique invoice reference | INV-2025-000001 |
| Vendor Invoice No | Text | Invoice number printed on the vendor's bill; used for duplicate detection | CHA/25-26/0002 |
| Vendor ID | Text | Vendor reference; links to Vendor_Master | V048 |
| Vendor Name | Text | Vendor name as entered (may contain variants or blanks) | Chambal Electricals Enterprises |
| Invoice Date | Date | Date of the vendor invoice | 01-04-2025 |
| Due Date | Date | Payment due date (Invoice Date + payment terms) | 31-05-2025 |
| Payment Date | Date | Date of payment; blank if not paid | 28-05-2025 |
| Department | Text | Department that incurred the expense | Operations |
| Category | Text | Expense category | Maintenance |
| Purchase Order ID | Text | Linked purchase order; blank if none | PO-2526-00001 |
| Invoice Amount | Number (₹) | Amount billed by the vendor | 1,09,857.13 |
| PO Amount | Number (₹) | Amount approved on the purchase order | 1,08,767.58 |
| Payment Amount | Number (₹) | Amount actually paid (0 if unpaid) | 1,09,857.13 |
| Payment Status | Text | Paid, Partially Paid, Unpaid or On Hold | Paid |
| Payment Method | Text | NEFT, RTGS, Cheque, UPI or Credit Card | Cheque |

### Intentional data-quality issues in raw data

| Issue | Fields affected |
|---|---|
| Exact duplicate records (150) | All fields |
| Missing values | Vendor Name, Due Date, Department, Purchase Order ID, PO Amount, Payment Method |
| Inconsistent text (case, spaces, abbreviations) | Department, Payment Status, Payment Method, Vendor Name |
| Dates stored as text | Invoice Date, Payment Date |
| Amounts stored as text (`Rs.`, `₹`, commas) | Invoice Amount |

---

## 2. Vendor_Master (`tblVendor`)

120 registered vendors.

| Field | Type | Description |
|---|---|---|
| Vendor ID | Text | Unique vendor reference (V001–V120) |
| Vendor Name | Text | Registered vendor name |
| Vendor Category | Text | Primary supply category |
| Registration Date | Date | Date the vendor was registered |
| Country | Text | Vendor's country of registration |
| Vendor Risk Category | Text | Low, Medium or High |
| Total Contract Value | Number (₹) | Total contract value agreed with the vendor |
| Payment Terms (Days) | Number | Days allowed for payment: 30, 45 or 60 |

---

## 3. Department_Budget (`tblBudget`)

24 rows: 8 departments × 3 budget categories.

| Field | Type | Description |
|---|---|---|
| Department | Text | Finance, IT, HR, Operations, Marketing, Procurement, Admin, R&D |
| Allocated Budget | Number (₹) | Budget allocated for the financial year |
| Actual Expenditure | Number (₹) | Expenditure recorded in the general ledger |
| Financial Year | Text | FY 2025-26 |
| Budget Category | Text | Expense category the budget applies to |

---

## 4. Cleaned_Data (`tblClean`)

10,130 rows produced by the Power Query `qry_Cleaned`. It contains all raw fields, cleaned and typed, plus the calculated columns below.

### Cleaning changes to raw fields

| Field | Cleaning applied |
|---|---|
| Department | Trimmed and mapped to 8 standard names; blanks set to **Unassigned** |
| Payment Status | Mapped to Paid, Partially Paid, Unpaid, On Hold |
| Payment Method | Mapped to 5 standard methods; blanks set to **Not Applicable** (unpaid) or **Not Recorded** (paid) |
| Invoice Date, Payment Date, Due Date | Converted to Date type (text dates parsed with locale en-IN) |
| Invoice Amount | Text amounts converted to Decimal Number |
| All columns | Exact duplicate records removed (150) |

### Calculated columns

| Column | Type | Formula logic | Values |
|---|---|---|---|
| Vendor Name Master | Text | XLOOKUP of Vendor ID in Vendor_Master | Registered name, or **Not in Master** |
| Vendor Risk | Text | XLOOKUP of Vendor Risk Category | Low, Medium, High, **Unregistered** |
| Payment Days | Number | XLOOKUP of Payment Terms (Days) | 30, 45, 60 (0 if unregistered) |
| Due Date Final | Date | Due Date, or Invoice Date + Payment Days if blank | Date |
| Days Overdue | Number | Reporting date (31-Mar-2026) − Due Date Final for invoices not paid and past due | 0 or positive days |
| Aging Bucket | Text | Grouping of Days Overdue | Not Overdue, 1-30 Days, 31-60 Days, 61-90 Days, 90+ Days |
| PO Variance % | Percent | (Invoice Amount − PO Amount) / PO Amount | Blank if no PO |
| PO Check | Text | Tolerance test on PO variance | Matched, Mismatch, No PO |
| Duplicate Flag | Text | COUNTIFS on Vendor ID + Vendor Invoice No | Unique, Duplicate |
| Payment Check | Text | Payment Amount > Invoice Amount | OK, Overpaid |
| High Value Flag | Text | Invoice Amount > ₹10,00,000 | Normal, High Value |
| Late Payment | Text | Payment Date > Due Date Final | No, Late |
| Invoice Month | Date | First day of the invoice month | Apr-25 to Mar-26 |
| Exception Count | Number | Number of the 9 audit rules the invoice triggers | 0–9 |
| Risk Level | Text | Based on Exception Count | Low (0), Medium (1), High (2+) |
