# HR Analytics Dashboard

## Data Preparation Report

---

| Property | Value |
|----------|-------|
| **Project** | HR Analytics Dashboard |
| **Document** | Data Preparation Report |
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
| v0.1.0 | July 2026 | Initial release of the Data Preparation Report. |

---

# Table of Contents

1. Data Preparation Overview
2. Preparation Objectives
3. Preparation Rules
4. Calculated Columns
5. Business Logic
6. Formula Summary
7. Dataset Validation
8. Final Dataset Summary
9. Preparation Log
10. Recommendations
11. Preparation Summary

---

# 1. Data Preparation Overview

The Data Preparation phase enhances the cleaned HR dataset by creating business-oriented calculated columns that simplify reporting, analysis, PivotTables, PivotCharts, and dashboard development.

Unlike data cleaning, this phase focuses on enriching the dataset with analytical dimensions that support business decision-making while preserving the integrity of the original employee records.

---

# 2. Preparation Objectives

The objectives of this phase are:

- Create business-ready calculated columns.
- Simplify dashboard development.
- Improve KPI calculations.
- Support PivotTables and PivotCharts.
- Enable workforce segmentation.
- Preserve data integrity.

---

# 3. Preparation Rules

The following rules were followed:

- No original employee records were modified.
- No original business values were changed.
- Only calculated columns were added.
- Every calculated field serves a business purpose.
- Formula consistency was validated across all records.
- The prepared dataset became the master dataset for analysis.

---

# 4. Calculated Columns

| Calculated Column | Purpose |
|-------------------|---------|
| Age_Group | Employee age segmentation |
| Income_Band | Monthly income segmentation |
| YearsAtCompany_Group | Company tenure analysis |
| TotalWorkingYears_Group | Overall experience analysis |
| Attrition_Flag | Numeric attrition calculations |
| OverTime_Flag | Numeric overtime calculations |
| DistanceFromHome_Group | Commute distance analysis |
| JobSatisfaction_Level | Dashboard-friendly satisfaction labels |
| EnvironmentSatisfaction_Level | Workplace satisfaction labels |
| WorkLifeBalance_Level | Work-life balance labels |
| PerformanceRating_Label | Performance rating labels |

---

# 5. Business Logic

The calculated columns were created to improve workforce analysis by converting raw numeric and categorical fields into meaningful business dimensions.

These dimensions enable segmentation by:

- Age
- Income
- Experience
- Company tenure
- Commute distance
- Job satisfaction
- Environment satisfaction
- Work-life balance
- Performance
- Attrition
- Overtime

These additions significantly improve dashboard readability and analytical flexibility.

---

# 6. Formula Summary

| Calculated Column | Formula Type |
|-------------------|--------------|
| Age_Group | Nested IF |
| Income_Band | Nested IF |
| YearsAtCompany_Group | Nested IF |
| TotalWorkingYears_Group | Nested IF |
| Attrition_Flag | IF |
| OverTime_Flag | IF |
| DistanceFromHome_Group | Nested IF |
| JobSatisfaction_Level | Nested IF |
| EnvironmentSatisfaction_Level | Nested IF |
| WorkLifeBalance_Level | Nested IF |
| PerformanceRating_Label | IF |

---

# 7. Dataset Validation

| Validation | Result | Status |
|------------|--------|:------:|
| Row Count | 1,470 | ✅ |
| Total Columns | 43 | ✅ |
| Formula Errors | None | ✅ |
| Category Labels | Verified | ✅ |
| Flag Columns | Verified | ✅ |
| Dataset Integrity | Preserved | ✅ |

---

# 8. Final Dataset Summary

| Attribute | Value |
|-----------|-------|
| Original Columns | 35 |
| Removed Columns | 3 |
| Added Calculated Columns | 11 |
| Final Columns | 43 |
| Total Records | 1,470 |
| Dataset Status | Analysis Ready |

---

# 9. Preparation Log

| Step | Action | Status |
|------|--------|:------:|
| 1 | Created Age_Group | ✅ |
| 2 | Created Income_Band | ✅ |
| 3 | Created YearsAtCompany_Group | ✅ |
| 4 | Created TotalWorkingYears_Group | ✅ |
| 5 | Created Attrition_Flag | ✅ |
| 6 | Created OverTime_Flag | ✅ |
| 7 | Created DistanceFromHome_Group | ✅ |
| 8 | Created JobSatisfaction_Level | ✅ |
| 9 | Created EnvironmentSatisfaction_Level | ✅ |
| 10 | Created WorkLifeBalance_Level | ✅ |
| 11 | Created PerformanceRating_Label | ✅ |
| 12 | Validated Dataset | ✅ |

---

# 10. Recommendations

The prepared dataset is ready for advanced Excel analysis.

The next phase includes:

- Building PivotTables
- Creating PivotCharts
- Developing KPI calculations
- Designing dashboard visualizations
- Performing business analysis

---

# 11. Preparation Summary

The Data Preparation phase successfully transformed the cleaned HR dataset into a business-ready analytical dataset.

Eleven calculated columns were added to support workforce segmentation, KPI reporting, and dashboard development. All formulas were validated successfully, no original records were modified, and the dataset is now fully prepared for advanced Excel analysis and visualization.

---

# Preparation Completion Checklist

| Item | Status |
|------|:------:|
| Calculated Columns Added | ☑ |
| Business Logic Applied | ☑ |
| Formula Validation Completed | ☑ |
| Dataset Validation Completed | ☑ |
| Analysis-Ready Dataset Created | ☑ |
| Ready for PivotTables | ☑ |
| Ready for Dashboard Development | ☑ |

---

**End of Document**