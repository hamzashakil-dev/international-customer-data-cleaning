# International Customer Data Cleaning (Excel)

A documented, 12-stage data-cleaning workflow in **Microsoft Excel** that profiles, standardizes, and validates **5,250** international customer records while preserving all raw rows for auditability.

---

## Project Summary
* **Dataset:** 5,250 customer records across 14 source fields (`Customer_ID` through `Marketing_Opt_In`).
* **Zero Silent Deletions:** All 5,250 rows remain in `Cleaned_Data` (`5,250 raw = 5,250 cleaned`), with **1,061** flagged duplicate/contact-match rows staged in `Review_Log` for manual adjudication.
* **Audit & Documentation:** Includes `Quality_Dashboard`, `Assumptions_Log`, `Review_Log`, `Raw_Data`, and reference tabs (`Profiling Report`, `Project_Brief`, `Task_List`, `Data_Dictionary`).

---

## Quality Dashboard
![Quality Dashboard](images/quality_dashboard.png)

| Metric | Value |
| :--- | :--- |
| **Total Raw Rows** | 5,250 |
| **Total Cleaned Rows** | 5,250 |
| **Valid Emails %** | 93.54% (4,911 valid) |
| **Invalid / Missing Emails** | 339 |
| **Missing Phones** | 321 |
| **Unparsed / Partial Dates** | 1,436 |
| **Invalid Numeric Records** | 307 |
| **Business-Rule Errors** | 243 (`196` Order Before Signup, `47` Future Date) |
| **Duplicate Candidates** | 1,061 (`895` Conflicting/Dup ID, `162` Likely Duplicate Contact Match, `4` Exact Duplicate) |
| **Rows Requiring Manual Review** | 1,061 |
| **Complete Rows (No Blanks)** | 2,556 |

---

## Key Cleaning Steps
1. **Standardization:** Trimmed whitespace and normalized text, country variants, customer statuses, channels, and opt-in labels.
2. **Validation Flags:** Added Excel formulas for `Email_Status`, `Phone_Status` (international `+` prefix check without rewriting raw entries), `Date_Parse_Flag`, `Numeric_Flag`, `Missing_Flag`, and `Business_Rule_Flag`.
3. **Duplicate Detection:** Built a 14-column `Exact_dup_Check` alongside `Duplicate_Customer_ID`, `Duplicate_Email`, and `Duplicate_Phone` flags feeding into `Duplicate_Status`.
4. **Reconciliation:** Verified row counts and formula accuracy across all tabs (`5,250` raw = `5,250` cleaned; `1,061` flagged = `1,061` in `Review_Log`).

---

## Data Previews & Assumptions Log
![Raw Data Preview](images/raw_data_preview.png)

![Cleaned Data Preview](images/cleaned_data_preview.png)

![Assumptions Log](images/assumptions_log.png)

---

## How to Open
Download `international_customer_data_cleaning.xlsx`, open it in Excel, and press **`F9`** (or **Data → Refresh All**) if you want to refresh formula calculations.
