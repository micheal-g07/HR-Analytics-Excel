# HR Analytics Dashboard

## Data Audit Report

---

| Property | Value |
|----------|-------|
| **Project** | HR Analytics Dashboard |
| **Document** | Data Audit Report |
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
| v0.1.0 | July 2026 | Initial release of the Data Audit Report. |

---

# Table of Contents

1. Dataset Information
2. Dataset Summary
3. Column Inventory
4. Data Structure
5. Missing Value Analysis
6. Duplicate Analysis
7. Constant Value Analysis
8. Unique Value Analysis
9. Data Type Validation
10. Outlier Observation
11. Initial Findings
12. Recommendations

---

# 1. Dataset Information

## Dataset Name

IBM HR Analytics Employee Attrition & Performance

## Purpose

This dataset is used to analyze workforce demographics, employee attrition, compensation, job satisfaction, and organizational performance. The objective of this audit is to evaluate the dataset's quality, structure, and readiness for analysis before any cleaning or transformation activities are performed.

---

# 2. Dataset Summary

| Attribute | Value |
|-----------|-------|
| Dataset Name | IBM HR Analytics Employee Attrition & Performance |
| Original Source | IBM Sample HR Dataset |
| Download Source | Kaggle |
| File Format | CSV |
| Total Records | 1,470 |
| Total Columns | 35 |
| Missing Values | None |
| Duplicate Records | None |
| Target Variable | Attrition (Yes/No) |

### Dataset Attribution

This project uses the IBM HR Analytics Employee Attrition & Performance sample dataset. The dataset was originally created by IBM and downloaded from Kaggle for educational and portfolio purposes.

---


# 3. Column Inventory

| # | Column Name | Data Type | Category | Description |
|---|-------------|-----------|----------|-------------|
| 1 | Age | Integer | Demographic | Age of the employee in years |
| 2 | Attrition | Text | Target | Indicates whether the employee left the company (Yes/No) |
| 3 | BusinessTravel | Text | Employment | Frequency of business travel |
| 4 | DailyRate | Integer | Compensation | Employee's daily salary rate |
| 5 | Department | Text | Employment | Department where the employee works |
| 6 | DistanceFromHome | Integer | Demographic | Distance between employee's home and workplace |
| 7 | Education | Integer | Education | Education level (ordinal scale) |
| 8 | EducationField | Text | Education | Employee's field of education |
| 9 | EmployeeCount | Integer | Administrative | Constant value used for administrative purposes |
| 10 | EmployeeNumber | Integer | Identifier | Unique identifier assigned to each employee |
| 11 | EnvironmentSatisfaction | Integer | Satisfaction | Employee's satisfaction with the work environment (1-4) |
| 12 | Gender | Text | Demographic | Employee gender |
| 13 | HourlyRate | Integer | Compensation | Employee's hourly pay rate |
| 14 | JobInvolvement | Integer | Performance | Employee's level of job involvement (1-4) |
| 15 | JobLevel | Integer | Employment | Employee's organizational job level |
| 16 | JobRole | Text | Employment | Employee's job position or role |
| 17 | JobSatisfaction | Integer | Satisfaction | Employee's job satisfaction rating (1-4) |
| 18 | MaritalStatus | Text | Demographic | Employee's marital status |
| 19 | MonthlyIncome | Integer | Compensation | Employee's monthly salary |
| 20 | MonthlyRate | Integer | Compensation | Monthly pay rate recorded in the dataset |
| 21 | NumCompaniesWorked | Integer | Experience | Number of companies the employee has previously worked for |
| 22 | Over18 | Text | Administrative | Indicates whether the employee is over 18 years old (constant value) |
| 23 | OverTime | Text | Employment | Indicates whether the employee works overtime (Yes/No) |
| 24 | PercentSalaryHike | Integer | Compensation | Percentage increase in salary from the previous review period |
| 25 | PerformanceRating | Integer | Performance | Employee performance rating |
| 26 | RelationshipSatisfaction | Integer | Satisfaction | Satisfaction with workplace relationships (1-4) |
| 27 | StandardHours | Integer | Administrative | Standard working hours (constant value) |
| 28 | StockOptionLevel | Integer | Compensation | Employee stock option level |
| 29 | TotalWorkingYears | Integer | Experience | Total years of professional work experience |
| 30 | TrainingTimesLastYear | Integer | Training | Number of training sessions attended during the previous year |
| 31 | WorkLifeBalance | Integer | Satisfaction | Employee's work-life balance rating (1-4) |
| 32 | YearsAtCompany | Integer | Experience | Number of years the employee has worked at the company |
| 33 | YearsInCurrentRole | Integer | Experience | Number of years in the current job role |
| 34 | YearsSinceLastPromotion | Integer | Experience | Number of years since the employee's last promotion |
| 35 | YearsWithCurrManager | Integer | Experience | Number of years working with the current manager |

> **Note:** The complete inventory will include all 35 columns with their corresponding data types, business categories, and descriptions.


## Category Summary

| Category | Number of Columns |
|----------|------------------:|
| Demographic | 4 |
| Employment | 6 |
| Compensation | 6 |
| Experience | 6 |
| Satisfaction | 4 |
| Performance | 2 |
| Education | 2 |
| Administrative | 3 |
| Identifier | 1 |
| Target | 1 |
| **Total** | **35** |

### Observation

The dataset is well-balanced across multiple HR domains, including employee demographics, employment information, compensation, performance, satisfaction, and experience. This diversity enables comprehensive workforce analysis and supports a wide range of business questions and dashboard visualizations.

--- 

# 4. Data Structure

## Numeric Columns

- Age
- DailyRate
- DistanceFromHome
- EmployeeNumber
- HourlyRate
- MonthlyIncome
- MonthlyRate
- NumCompaniesWorked
- PercentSalaryHike
- StockOptionLevel
- TotalWorkingYears
- TrainingTimesLastYear
- YearsAtCompany
- YearsInCurrentRole
- YearsSinceLastPromotion
- YearsWithCurrManager

## Categorical Columns

- Attrition
- BusinessTravel
- Department
- EducationField
- Gender
- JobRole
- MaritalStatus
- OverTime

## Ordinal Columns

- Education
- EnvironmentSatisfaction
- JobInvolvement
- JobLevel
- JobSatisfaction
- PerformanceRating
- RelationshipSatisfaction
- StockOptionLevel
- WorkLifeBalance

## Constant Columns

- EmployeeCount
- Over18
- StandardHours

---

# 5. Missing Value Analysis

| Column | Missing Values | Percentage | Status |
|---------|---------------:|-----------:|--------|
| All Columns | 0 | 0.00% | Pass |

### Observation

No missing values were identified in any of the 35 columns. The dataset is complete and does not require missing value treatment.

---

# 6. Duplicate Analysis

| Check | Result |
|-------|--------|
| Duplicate Rows | 0 |
| Duplicate Records | Not Detected |

### Observation

No duplicate records were identified during the audit.

---

# 7. Constant Value Analysis

| Column | Constant Value | Recommendation |
|---------|---------------|----------------|
| EmployeeCount | 1 | Remove |
| Over18 | Y | Remove |
| StandardHours | 80 | Remove |

### Observation

These columns contain a single repeated value across all records and therefore do not contribute analytical value.

---

# 8. Unique Value Analysis

| Column | Unique Values |
|---------|--------------:|
| Attrition | 2 |
| Gender | 2 |
| Department | 3 |
| BusinessTravel | 3 |
| MaritalStatus | 3 |
| OverTime | 2 |
| JobRole | 9 |
| EducationField | 6 |

### Observation

The categorical variables contain an appropriate number of unique values and are suitable for segmentation and dashboard filtering.

---

# 9. Data Type Validation

| Category | Status |
|----------|--------|
| Numeric Columns | Valid |
| Categorical Columns | Valid |
| Ordinal Columns | Valid |
| Binary Columns | Valid |

### Observation

All columns use appropriate data types for descriptive and diagnostic analysis.

---

# 10. Outlier Observation

Potential outliers may exist in the following variables:

- MonthlyIncome
- TotalWorkingYears
- YearsAtCompany
- DistanceFromHome

### Observation

Outliers have been identified for further investigation during the data preparation phase. No records are modified during the audit.

---

# 11. Initial Findings

The dataset demonstrates excellent overall quality.

Key findings include:

- No missing values.
- No duplicate records.
- Well-structured employee information.
- Suitable for Excel-based analytics.
- Three constant columns identified for removal.
- Strong balance between demographic, employment, compensation, and satisfaction variables.

---

# 12. Recommendations

The following actions are recommended for the Data Cleaning phase:

- Remove constant-value columns.
- Verify data formats after importing into Excel.
- Preserve all valid observations.
- Document every cleaning action.
- Prepare calculated fields for dashboard development.

The dataset is considered ready to proceed to the Data Cleaning phase.

---

# Audit Summary

| Audit Item | Status |
|------------|:------:|
| Dataset Structure | ✅ |
| Missing Values | ✅ |
| Duplicate Records | ✅ |
| Constant Columns Identified | ✅ |
| Data Types Reviewed | ✅ |
| Initial Findings Documented | ✅ |
| Recommendations Prepared | ✅ |

---

**End of Document**