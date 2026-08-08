# HR Analytics Dashboard

## Data Cleaning Report

---

| Property | Value |
|----------|-------|
| **Project** | HR Analytics Dashboard |
| **Document** | Data Cleaning Report |
| **Version** | v0.1.0 |
| **Status** | Final |
| **Tool** | Microsoft Excel |
| **Dataset** | IBM HR Analytics Employee Attrition & Performance |
| **Author** | Micheal |
| **Last Updated** | July 2026 |

---

# Revision History

| Version | Date | Description |
|----------|------|-------------|
| v0.1.0 | July 2026 | Initial release of the Data Cleaning Report. |

---

# Table of Contents

1. Data Cleaning Overview
2. Cleaning Objectives
3. Pre-Cleaning Dataset Summary
4. Cleaning Rules
5. Cleaning Actions Performed
6. Removed Columns
7. Data Validation
8. Post-Cleaning Dataset Summary
9. Cleaning Log
10. Recommendations
11. Cleaning Summary

---

# 1. Data Cleaning Overview

The Data Cleaning phase transforms the audited HR dataset into a clean, analysis-ready dataset while preserving data integrity. All cleaning activities were performed on a working copy of the dataset, leaving the original data unchanged.

The objective of this phase is to remove non-analytical fields, verify dataset integrity, and ensure the data is suitable for Excel-based analysis, PivotTables, PivotCharts, and dashboard development.

---

# 2. Cleaning Objectives

The primary objectives of the Data Cleaning phase are:

- Preserve the original dataset.
- Remove non-informative columns.
- Maintain complete data integrity.
- Verify dataset consistency.
- Validate row and column counts.
- Ensure the dataset is ready for analysis.

---

# 3. Pre-Cleaning Dataset Summary

| Attribute | Value |
|-----------|-------|
| Total Records | 1,470 |
| Total Columns | 35 |
| Missing Values | None |
| Duplicate Records | None |
| Constant Columns | 3 |
| Dataset Status | Ready for Cleaning |

---

# 4. Cleaning Rules

The following rules were applied throughout the cleaning process:

- The original dataset was preserved without modification.
- Cleaning was performed only on the **Clean_Data** worksheet.
- Only columns with no analytical value were removed.
- No employee records were deleted.
- Every cleaning action was documented.
- Data integrity was verified after each structural modification.

---

# 5. Cleaning Actions Performed

## Action 1 — Remove EmployeeCount

**Reason**

The `EmployeeCount` column contains a constant value of **1** for every employee and provides no analytical value.

**Action**

- Removed the `EmployeeCount` column.

**Impact**

- No impact on business analysis.

---

## Action 2 — Remove Over18

**Reason**

The `Over18` column contains the constant value **Y** for every employee.

**Action**

- Removed the `Over18` column.

**Impact**

- No impact on business analysis.

---

## Action 3 — Remove StandardHours

**Reason**

The `StandardHours` column contains the constant value **80** for every employee.

**Action**

- Removed the `StandardHours` column.

**Impact**

- No impact on business analysis.

---

# 6. Removed Columns

| Column | Reason for Removal |
|---------|-------------------|
| EmployeeCount | Constant value (1) |
| Over18 | Constant value (Y) |
| StandardHours | Constant value (80) |

### Observation

The removed columns contained identical values across all records and did not contribute to workforce analysis or dashboard reporting.

---

# 7. Data Validation

## Dataset Validation

| Validation | Result | Status |
|------------|--------|:------:|
| Missing Values | None | ✅ |
| Duplicate Records | None | ✅ |
| Row Count | 1,470 | ✅ |
| Column Count | 32 | ✅ |
| Data Types | Valid | ✅ |
| Text Consistency | Verified | ✅ |

### Validation Summary

After cleaning, the dataset remained complete, consistent, and suitable for further analysis. No records were removed during the cleaning process.

---

# 8. Post-Cleaning Dataset Summary

| Attribute | Value |
|-----------|-------|
| Total Records | 1,470 |
| Total Columns | 32 |
| Removed Columns | 3 |
| Removed Rows | 0 |
| Dataset Status | Clean and Analysis Ready |

---

# 9. Cleaning Log

| Step | Cleaning Action | Reason | Impact |
|------|-----------------|--------|--------|
| 1 | Removed EmployeeCount | Constant value | None |
| 2 | Removed Over18 | Constant value | None |
| 3 | Removed StandardHours | Constant value | None |
| 4 | Verified Missing Values | Data validation | Passed |
| 5 | Verified Duplicate Records | Data validation | Passed |
| 6 | Verified Data Types | Data validation | Passed |
| 7 | Verified Text Consistency | Data validation | Passed |

---

# 10. Recommendations

The cleaned dataset is suitable for the Data Preparation phase.

The following activities are recommended:

- Create analysis-ready calculated fields.
- Develop business segmentation columns.
- Prepare PivotTables and PivotCharts.
- Build dashboard KPIs.
- Maintain the cleaned dataset as the master source for all subsequent analyses.

---

# 11. Cleaning Summary

The Data Cleaning phase was successfully completed without affecting the integrity of the original employee records.

Three constant-value columns were removed, all validation checks passed successfully, and the dataset is now clean, consistent, and ready for data preparation and dashboard development.

---

# Cleaning Completion Checklist

| Item | Status |
|------|:------:|
| Original Dataset Preserved | ☑ |
| Clean_Data Worksheet Created | ☑ |
| Constant Columns Removed | ☑ |
| Missing Values Verified | ☑ |
| Duplicate Records Verified | ☑ |
| Data Types Validated | ☑ |
| Text Consistency Verified | ☑ |
| Dataset Ready for Preparation | ☑ |

---

**End of Document**