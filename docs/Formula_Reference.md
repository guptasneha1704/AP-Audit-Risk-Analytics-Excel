# Formula Reference Guide

**Nexora Industries Pvt. Ltd. | AP Audit & Risk Analytics | FY 2025-26**

Every formula in the workbook was written to answer a specific business question. Formulas use **structured references** to Excel Tables (`tblClean`, `tblVendor`, `tblBudget`), so they adjust automatically when data is refreshed.

**Excel version:** Microsoft 365 or Excel 2021+ (XLOOKUP, IFS, dynamic arrays).

---

## 1. Lookup functions

### XLOOKUP
- **Purpose:** Retrieve the registered vendor name, risk category and payment terms from the vendor master.
- **Syntax:** `XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found])`
- **Example** (Cleaned_Data, Vendor Name Master):
  ```
  =XLOOKUP([@[Vendor ID]], tblVendor[Vendor ID], tblVendor[Vendor Name], "Not in Master")
  ```
  V048 returns `Chambal Electricals Enterprises`.
- **Business interpretation:** Replaces more than 200 inconsistent vendor-name variants with the 120 registered names. **"Not in Master"** flags payments to vendors that are not registered, a key fraud-risk indicator (25 invoices, ₹43.03 lakh).

### INDEX + MATCH
- **Purpose:** Version-independent lookup, compatible with all Excel versions.
- **Syntax:** `INDEX(return_range, MATCH(lookup_value, lookup_range, 0))`
- **Example** (Vendor_Analysis, B3):
  ```
  =INDEX(tblVendor[Vendor Name], MATCH(A3, tblVendor[Vendor ID], 0))
  ```
  MATCH finds the position of the vendor ID; INDEX returns the name at that position.
- **Business interpretation:** Used to name the top 10 vendors. INDEX/MATCH is preferred where a workbook may be opened in Excel 2016/2019, which lack XLOOKUP.

---

## 2. Logical functions

### IF
- **Purpose:** Apply a business rule that has two outcomes.
- **Syntax:** `IF(logical_test, value_if_true, value_if_false)`
- **Example** (Due Date Final):
  ```
  =IF([@[Due Date]]="", [@[Invoice Date]]+[@[Payment Days]], [@[Due Date]])
  ```
  An invoice dated 01-04-2025 with 30-day terms and a blank due date gets 01-05-2025.
- **Business interpretation:** Fills 60 missing due dates using the vendor's contractual payment terms instead of leaving them blank, so overdue analysis covers every invoice.

### IFS
- **Purpose:** Test several conditions in order and return the first match.
- **Syntax:** `IFS(test1, value1, test2, value2, …, TRUE, default)`
- **Example** (Aging Bucket):
  ```
  =IFS([@[Days Overdue]]=0,"Not Overdue",[@[Days Overdue]]<=30,"1-30 Days",[@[Days Overdue]]<=60,"31-60 Days",[@[Days Overdue]]<=90,"61-90 Days",TRUE,"90+ Days")
  ```
  334 days overdue returns `90+ Days`.
- **Business interpretation:** Standard AP aging buckets show how old the unpaid balance is. Here, 44.8% of outstanding payables fall in the 90+ bucket.

### AND / OR
- **Purpose:** Combine conditions. AND requires all conditions to be true; OR requires any one.
- **Example, AND** (PO Check):
  ```
  =IF([@[PO Amount]]="","No PO",IF(AND(ABS([@[PO Variance %]])>5%,ABS([@[Invoice Amount]]-[@[PO Amount]])>1000),"Mismatch","Matched"))
  ```
- **Example, OR** (Days Overdue):
  ```
  =IF(OR([@[Payment Status]]="Paid",[@[Due Date Final]]>=DATE(2026,3,31)),0,DATE(2026,3,31)-[@[Due Date Final]])
  ```
- **Business interpretation:** The AND condition avoids flagging trivial differences: a 6% variance on a ₹5,000 invoice (₹300) is not material. The OR condition treats both paid invoices and not-yet-due invoices as not overdue.

### IFERROR
- **Purpose:** Return a clean value instead of an error.
- **Syntax:** `IFERROR(value, value_if_error)`
- **Example** (PO Variance %):
  ```
  =IFERROR(([@[Invoice Amount]]-[@[PO Amount]])/[@[PO Amount]], "")
  ```
- **Business interpretation:** 150 invoices have no PO, so dividing by a blank PO would return #DIV/0!. IFERROR keeps the column clean; those invoices are flagged separately as "No PO".

---

## 3. Counting and summing functions

### COUNT and COUNTA
- **Purpose:** COUNT counts numeric cells; COUNTA counts non-empty cells.
- **Examples:**
  ```
  =COUNTA(tblClean[Invoice ID])     → 10,130 invoices
  =COUNT(tblClean[PO Amount])       → 9,980 invoices with a PO amount
  ```
- **Business interpretation:** COUNTA gives the population size for completeness checks. The difference between the two (10,130 − 9,980 = 150) independently confirms the "No PO" count.

### COUNTIF / COUNTIFS
- **Purpose:** Count rows that meet one condition (COUNTIF) or several conditions (COUNTIFS).
- **Syntax:** `COUNTIFS(criteria_range1, criteria1, criteria_range2, criteria2, …)`
- **Example** (Duplicate Flag, composite key):
  ```
  =IF(COUNTIFS([Vendor ID],[@[Vendor ID]],[Vendor Invoice No],[@[Vendor Invoice No]])>1,"Duplicate","Unique")
  ```
- **Example** (Aging_Analysis, unpaid invoices per bucket):
  ```
  =COUNTIFS(tblClean[Aging Bucket],A3,tblClean[Payment Status],"<>Paid")
  ```
- **Business interpretation:** Duplicates in AP systems usually carry a new system ID, so matching on Vendor ID + Vendor Invoice No is the correct test. This found 200 duplicate rows. The `"<>Paid"` criterion means "everything except Paid".

### SUM / SUMIFS
- **Purpose:** Total amounts, optionally filtered by conditions.
- **Syntax:** `SUMIFS(sum_range, criteria_range1, criteria1, …)`
- **Example** (Budget_Analysis, actual expenditure by department):
  ```
  =SUMIFS(tblBudget[Actual Expenditure], tblBudget[Department], A3)
  ```
- **Example** (Aging_Analysis, outstanding amount):
  ```
  =SUMIFS(tblClean[Invoice Amount],tblClean[Aging Bucket],A3,tblClean[Payment Status],"<>Paid")
   -SUMIFS(tblClean[Payment Amount],tblClean[Aging Bucket],A3,tblClean[Payment Status],"<>Paid")
  ```
- **Business interpretation:** Subtracting the amount already paid gives the true outstanding balance for partially paid invoices (₹31.52 Cr in total).

### AVERAGE / AVERAGEIFS
- **Purpose:** Average invoice value overall and by month.
- **Example:**
  ```
  =AVERAGEIFS(tblClean[Invoice Amount], tblClean[Invoice Month], A3)
  =AVERAGE(tblClean[Invoice Amount])       → ₹1.88 lakh
  ```
- **Business interpretation:** Shows whether month-to-month spend changes come from more invoices or from larger invoices.

### SUMPRODUCT
- **Purpose:** Count or sum with conditions that compare two columns, which COUNTIFS cannot do.
- **Example** (Risk_Analysis, payment before invoice date):
  ```
  =SUMPRODUCT((tblClean[Payment Date]<>"")*(tblClean[Payment Date]<tblClean[Invoice Date]))
  ```
- **Example** (Duplicate_Detection, potential double payment):
  ```
  =SUMPRODUCT((tblClean[Duplicate Flag]="Duplicate")*(tblClean[Payment Status]="Paid")
   *(COUNTIFS(tblClean[Vendor ID],tblClean[Vendor ID],tblClean[Vendor Invoice No],tblClean[Vendor Invoice No],tblClean[Payment Status],"Paid")>1)
   *tblClean[Invoice Amount])/2
  ```
- **Business interpretation:** Finds the 20 payments dated before their invoice, and the 50 invoices whose every copy was paid (₹85.52 lakh). The result is divided by 2 because one of each pair of payments was legitimate.

### LARGE
- **Purpose:** Return the k-th largest value.
- **Example** (Vendor_Analysis, top 10):
  ```
  =LARGE($C$3:$C$122, G3)        with G3 = rank 1…10
  ```
- **Business interpretation:** Ranks vendors by spend to measure concentration risk (top 10 = 50.4%). The `$` signs lock the range when the formula is copied down.

---

## 4. Date functions

| Function | Example | Use in project |
|---|---|---|
| DATE | `DATE(2026,3,31)` | Fixed reporting date for overdue calculation |
| YEAR, MONTH | `=DATE(YEAR([@[Invoice Date]]),MONTH([@[Invoice Date]]),1)` | Converts each invoice date to its month (Invoice Month) |
| EDATE | `=EDATE(A3,1)` | Generates the 12 months of FY 2025-26 for the trend table |
| Date arithmetic | `DATE(2026,3,31)-[@[Due Date Final]]` | Number of days past due |

---

## 5. Risk scoring formula

### Exception Count
```
=([@[Duplicate Flag]]="Duplicate")+([@[PO Check]]<>"Matched")+([@[Payment Check]]="Overpaid")
 +([@[High Value Flag]]="High Value")+([@[Late Payment]]="Late")+([@[Vendor Name Master]]="Not in Master")
 +([@[Invoice Amount]]<=0)+AND([@[Invoice Amount]]>=490000,[@[Invoice Amount]]<500000)
 +AND([@[Payment Date]]<>"",[@[Payment Date]]<[@[Invoice Date]])
```
- **How it works:** Each test returns TRUE (1) or FALSE (0). Adding them gives the number of rules an invoice triggers.
- **Risk Level:** `=IFS([@[Exception Count]]>=2,"High",[@[Exception Count]]=1,"Medium",TRUE,"Low")`
- **Business interpretation:** Supports a risk-based audit approach. Instead of reviewing all 10,130 invoices, auditors start with the 125 High-risk invoices (₹4.83 Cr).

---

## 6. Conditional formatting

| Rule | Where | Purpose |
|---|---|---|
| Data Bars | Duplicate counts, vendor spend, aging amounts, department spend | Compare magnitudes visually |
| Text that Contains "Over" (light red) | Budget_Analysis status column | Highlight over-budget departments |
| Red fill (static) | High-risk KPI cards and High risk level | Draw attention to exceptions |

---

## 7. Power Query (M) custom columns

| Step | M expression (summary) | Purpose |
|---|---|---|
| Standardise department | `Text.Upper(Text.Remove([Department], {" ", ".", "&"}))` mapped with `if … then … else` | Resolves variants such as `H.R.`, `hr`, `Human Resources` |
| Context-aware payment method | `if [Payment Method] = null and ([Payment Status] = "Unpaid" or [Payment Status] = "On Hold") then "Not Applicable" else if [Payment Method] = null then "Not Recorded" …` | Separates expected blanks from control gaps |
| Parse text dates | `Date.FromText(Text.Replace(Text.Trim([Invoice Date]), ".", "/"), "en-IN")` | Converts Indian day-first text dates |
| Parse text amounts | `Number.From(Text.Replace(… "Rs. ", "₹", "," …), "en-US")` | Converts `Rs. 1,99,857.79` to 199857.79 |
| Remove duplicates | Remove Duplicates on all columns | Removes 150 exact system duplicates and keeps near-duplicates for audit |
