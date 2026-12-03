# Customer Churn – Customer History Preparation

## 1. Project Overview
This project is part of the Swynx Data Science Internship. The objective is to prepare customer history using a simulated customer churn dataset.

The project focuses on data inspection, data preparation, contract type encoding, split planning, and validation.

## 2. Tools Used
- Microsoft Excel
- Excel formulas
- Data filtering and sorting
- One-Hot Encoding

## 3. Dataset Description
- Total records: 160
- Total fields: 6
- Unique customer IDs: 8
- Records per customer: 20

### Dataset Columns
- customer_id
- tenure_months
- monthly_charge
- tickets
- contract
- churn

The dataset contains fictional practice data.

## 4. Missing Value Inspection
Used Excel COUNTBLANK to inspect all six columns.

Result: No missing values were reported in the dataset.

## 5. Duplicate Inspection
Used Excel Remove Duplicates to check complete duplicate records.

Result: No duplicate records were found.

Repeated customer IDs were preserved because they represent multiple records for the same customer.

## 6. Contract Type Encoding
Identified three contract categories:
- Annual
- Monthly
- Quarterly

Applied One-Hot Encoding using Excel IF formulas.

Created three columns:
- contract_annual
- contract_monthly
- contract_quarterly

An encoding check confirmed that each inspected record belongs to exactly one contract category.

## 7. Train/Test Split Plan
A proposed group-based split was documented.

- Total records: 160
- Unique customers: 8
- Training customers: 6 (120 records)
- Testing customers: 2 (40 records)
- Split ratio: 75:25
- Group column: customer_id
- Target column: churn

All records belonging to one customer should remain in the same split to prevent customer-level leakage.

Note: This is a proposed split plan. An actual train/test split was not performed.

#### 8. Validation Results

Three validation cases were documented in the Excel Validation_Results worksheet.

| Test | Description | Expected Result | Observed Result | Status |
|---|---|---|---|---|
| T01 | Normal input | Valid input | Valid input | PASS |
| T02 | Missing or empty input | Missing input detected | Missing input detected | PASS |
| T03 | Invalid contract | Invalid contract detected | Invalid contract detected | PASS |

The expected and observed results were recorded and compared in Excel.

A screenshot of the Validation_Results worksheet is maintained as supporting documentation.

These cases cover selected input conditions and do not represent exhaustive validation.

## 9. Assumptions and Limitations
- The dataset contains synthetic practice records.
- Original customer IDs and churn values were preserved.
- Contract categories were encoded without using the churn target.
- No machine learning model was built because the assigned task focused on customer history preparation.
- Only eight unique customers are available, limiting the reliability of a proposed group-based evaluation split.
- The validation cases cover selected input conditions, not every possible data-quality issue.

## 10. Conclusion
The customer history preparation task was completed using Microsoft Excel.

Missing values and duplicate records were inspected, contract types were encoded, and a group-based split plan was documented. Three validation cases were recorded in Excel.

The clean customer history table, split plan, and validation results are documented for internship submission.
