# International Customer Master Data Cleaning

An auditable **Microsoft Excel** workflow for profiling, standardizing, and validating **5,250** international customer records while preserving raw source data and isolating records that require manual review.

---

## Overview
* **Scope:** 5,250 customer records across 14 source attributes (`Customer_ID` through `Marketing_Opt_In`).
* **Non-Destructive Auditability:** All 5,250 records remain in `Cleaned_Data` (`5,250` raw = `5,250` cleaned), with **1,061** duplicate, conflicting-ID, or contact-match candidates staged in `Review_Log` rather than silently merged or deleted.
* **Workbook Structure:** Includes `Quality_Dashboard`, `Cleaned_Data`, `Review_Log`, `Assumptions_Log`, `Raw_Data`, and reference tabs (`Profiling Report`, `Project_Brief`, `Task_List`, `Data_Dictionary`).

---

## Data Quality Summary
![Quality Dashboard](images/quality_dashboard_2.png)

| Metric | Value |
| :--- | :--- |
| **Total Raw Rows** | 5,250 |
| **Total Cleaned Rows** | 5,250 |
| **Valid Emails %** | 94% (4,911 valid) |
| **Invalid / Missing Emails** | 339 |
| **Missing Phones** | 321 |
| **Unparsed / Partial Dates** | 1,436 |
| **Invalid Numeric Records** | 307 |
| **Business-Rule Errors** | 243 (`196` Order Before Signup, `47` Future Date) |
| **Duplicate Candidates** | 1,061 (`895` Conflicting/Dup ID, `162` Likely Duplicate Contact Match, `4` Exact Duplicate) |
| **Rows Requiring Manual Review** | 1,061 |
| **Complete Rows (No Blanks)** | 2,556 |

---

## Key Methodology & Rules
* **Standardization:** Trims extra whitespace and standardizes country labels, customer statuses, acquisition channels, and marketing opt-in values while leaving ambiguous or missing values unfabricated.
* **Validation & Business-Rule Flags:** Uses Excel checks to classify email status, international `+` phone format (`Valid Format` vs. `Needs Review` / `Missing` without rewriting raw strings), date parsing, numeric anomalies/outliers, missing fields, and date-order or future-date rules.
* **Duplicate & Review Governance:** Evaluates exact row matches alongside `Customer_ID`, email, and phone duplicates to route non-unique records into `Review_Log` for review.
* **Reconciliation:** Cross-checks row counts and summary metrics across tabs so reporting reflects explicit rules documented in `Assumptions_Log`.

---

## Workbook Previews & Assumptions
![Raw Data Preview](images/raw_data_preview.png)

![Cleaned Data Preview](images/cleaned_data_preview_2.png)

![Assumptions Log](images/assumptions_log_2.png)

---

## Usage
Download `international_customer_data_cleaning.xlsx` and open it in Microsoft Excel. Press **`F9`** (or go to **Data → Refresh All**) to recalculate workbook formulas.
```[cite: 5, 6, 7, 8]

---

### Quick Questions to Tailor This Further
1. **Who is the primary audience for this repository?**
   * **A:** Data analyst / BI hiring managers & recruiters
   * **B:** Coursework, bootcamp, or technical portfolio showcase
   * **C:** Internal or team reference documentation
2. **How detailed should the `README.md` be?**
   * **A:** Concise executive overview (like the version above)
   * **B:** Detailed breakdown including exact column definitions, formula logic, and reconciliation notes
3. **Do you want me to generate a downloadable `README.md` file or add a brief "Limitations & Next Steps" section?**
   * **A:** Yes, include a short "Limitations & Next Steps" section
   * **B:** No, keep it focused on what is already built in the workbook
