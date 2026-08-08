# Data Dictionary

## IBM HR Analytics Dashboard

---

| Property | Value |
|----------|-------|
| **Project** | HR Analytics Dashboard |
| **Document** | Data Dictionary |
| **Version** | v1.0.0 |
| **Status** | Final |
| **Tool** | Microsoft Excel |
| **Dataset** | IBM HR Analytics Employee Attrition & Performance |
| **Author** | Micheal |
| **Last Updated** | August 2026 |

---

# Revision History

| Version | Date | Description |
|----------|------|-------------|
| v1.0.0 | August 2026 | Initial release of the Data Dictionary. |

---

# Table of Contents

1. Introduction
2. Dataset Overview
3. Column Dictionary
4. Data Types
5. Data Quality Notes
6. Conclusion

---

# 1. Introduction

## Purpose

This document provides a comprehensive reference for every column used in the **IBM HR Analytics Employee Attrition & Performance** dataset.

The Data Dictionary defines each field, its data type, business meaning, and expected values to ensure consistency throughout the data preparation, analysis, and dashboard development phases.

It serves as the primary reference for understanding the dataset and supports reproducible analysis by documenting all original and engineered fields.

---

## Intended Audience

This document is intended for:

- Data Analysts
- HR Analysts
- Business Analysts
- Recruiters reviewing the project
- Project reviewers
- Anyone using the dataset for reporting or analysis

---

# 2. Dataset Overview

The dataset contains employee-level information covering workforce demographics, job characteristics, compensation, satisfaction, performance, and attrition.

The dataset was prepared for Human Resource Analytics and was used throughout the project to perform data cleaning, feature engineering, PivotTable analysis, and dashboard development.

### Dataset Summary

| Item | Value |
|------|-------|
| Dataset Name | IBM HR Analytics Employee Attrition & Performance |
| Total Records | 1,470 |
| Original Columns | 35 |
| Engineered Columns | 11 |
| Final Columns | 46 |
| Missing Values | None |
| Duplicate Records | None |
| Data Source | IBM HR Analytics Dataset |

---

# 3. Column Dictionary

## Overview

The HR Analytics dataset consists of **47 columns**, including **35 original columns** from the IBM HR Analytics dataset and **12 engineered columns** created during the Data Preparation phase.

To improve readability, the columns are organized into logical business categories.

---

## 3.1 Identifier

| Column | Data Type | Description | Example |
|---------|-----------|-------------|---------|
| EmployeeNumber | Integer | Unique identifier assigned to each employee. | 1001 |

---

## 3.2 Demographic Information

| Column | Data Type | Description | Example |
|---------|-----------|-------------|---------|
| Age | Integer | Employee age in years. | 34 |
| Gender | Text | Employee gender. | Male |
| MaritalStatus | Text | Employee marital status. | Married |
| Education | Integer | Numeric education level (1-5). | 3 |
| EducationField | Text | Employee's field of education. | Life Sciences |
| DistanceFromHome | Integer | Distance from employee residence to workplace (miles). | 8 |
| Over18 | Text | Indicates whether the employee is over 18 years of age. | Y |

---

## 3.3 Employment Information

| Column | Data Type | Description | Example |
|---------|-----------|-------------|---------|
| Department | Text | Employee department. | Research & Development |
| JobRole | Text | Employee job title. | Research Scientist |
| JobLevel | Integer | Organizational job level. | 2 |
| BusinessTravel | Text | Frequency of employee business travel. | Travel_Rarely |
| OverTime | Text | Indicates whether the employee works overtime. | Yes |
| StockOptionLevel | Integer | Employee stock option level. | 1 |
| EmployeeCount | Integer | Administrative field containing a constant value. | 1 |
| StandardHours | Integer | Standard working hours. | 80 |

---

## 3.4 Compensation

| Column | Data Type | Description | Example |
|---------|-----------|-------------|---------|
| MonthlyIncome | Integer | Employee monthly salary. | 6500 |
| DailyRate | Integer | Employee daily pay rate. | 1200 |
| HourlyRate | Integer | Employee hourly pay rate. | 65 |
| MonthlyRate | Integer | Monthly rate used within the dataset. | 21000 |
| PercentSalaryHike | Integer | Percentage salary increase after appraisal. | 15 |

---

## 3.5 Experience & Career

| Column | Data Type | Description | Example |
|---------|-----------|-------------|---------|
| TotalWorkingYears | Integer | Total years of professional experience. | 10 |
| YearsAtCompany | Integer | Years employed within the organization. | 6 |
| YearsInCurrentRole | Integer | Years in the current job role. | 4 |
| YearsSinceLastPromotion | Integer | Years since the employee's last promotion. | 2 |
| YearsWithCurrManager | Integer | Years working under the current manager. | 5 |
| NumCompaniesWorked | Integer | Number of companies worked for before joining. | 3 |
| TrainingTimesLastYear | Integer | Training programs completed during the previous year. | 3 |

---

## 3.6 Satisfaction & Engagement

| Column | Data Type | Description | Example |
|---------|-----------|-------------|---------|
| EnvironmentSatisfaction | Integer | Employee rating of the work environment. | 4 |
| JobSatisfaction | Integer | Overall employee job satisfaction rating. | 3 |
| RelationshipSatisfaction | Integer | Employee satisfaction with workplace relationships. | 3 |
| WorkLifeBalance | Integer | Employee work-life balance rating. | 3 |
| JobInvolvement | Integer | Employee involvement in daily work activities. | 3 |

---

## 3.7 Performance

| Column | Data Type | Description | Example |
|---------|-----------|-------------|---------|
| PerformanceRating | Integer | Employee performance evaluation score. | 4 |

---

## 3.8 Administrative Fields

| Column | Data Type | Description | Example |
|---------|-----------|-------------|---------|
| Attrition | Text | Indicates whether the employee has left the organization. | Yes |

---

## 3.9 Engineered Features

The following columns were created during the **Data Preparation** phase to improve reporting, simplify analysis, and support interactive dashboard development.

| Column | Data Type | Business Purpose |
|---------|-----------|------------------|
| Age_Group | Text | Groups employees into business-friendly age categories. |
| Income_Band | Text | Categorizes employees into salary ranges. |
| YearsAtCompany_Group | Text | Groups employees by organizational tenure. |
| TotalWorkingYears_Group | Text | Categorizes employees by professional experience. |
| Attrition_Flag | Integer | Converts Attrition into a numeric indicator for KPI calculations. |
| OverTime_Flag | Integer | Converts OverTime into a binary indicator. |
| DistanceFromHome_Group | Text | Categorizes commuting distance into reporting groups. |
| JobSatisfaction_Level | Text | Converts Job Satisfaction ratings into descriptive labels. |
| EnvironmentSatisfaction_Level | Text | Converts Environment Satisfaction ratings into descriptive labels. |
| WorkLifeBalance_Level | Text | Converts Work-Life Balance ratings into descriptive labels. |
| Education_Level | Text | Converts Education codes into descriptive education levels. |
| PerformanceRating_Label | Text | Converts Performance Rating values into descriptive performance labels. |

---

# 4. Data Types

The HR Analytics dataset contains a combination of numeric, categorical, and engineered fields. Standardizing data types ensures accurate calculations, consistent reporting, and reliable dashboard interactions.

| Data Type | Usage | Examples |
|-----------|-------|----------|
| Integer | Whole numbers used for identifiers, counts, ratings, and years. | Age, JobLevel, MonthlyIncome, YearsAtCompany |
| Text | Descriptive values representing categories or labels. | Department, JobRole, Gender, MaritalStatus |
| Boolean (Categorical) | Binary Yes/No or Y/N values represented as text. | Attrition, OverTime, Over18 |
| Engineered Text | Calculated categorical labels created during feature engineering. | Age_Group, Income_Band, Education_Level |
| Engineered Integer | Binary indicators created to simplify calculations and KPI reporting. | Attrition_Flag, OverTime_Flag |

---

## Data Type Standardization

During the Data Preparation phase, all columns were reviewed to ensure appropriate data types were assigned. Numeric fields were preserved for calculations, while categorical fields were standardized for consistent grouping and reporting.

This standardization supports accurate PivotTable aggregation, dashboard filtering, and KPI calculations throughout the project.

---

# 5. Data Quality Notes

To ensure the reliability and consistency of the dataset, several data quality checks were performed before analysis and dashboard development.

## Data Validation Summary

| Validation Check | Status |
|------------------|:------:|
| Missing Values Checked | ✅ |
| Duplicate Records Verified | ✅ |
| Data Types Standardized | ✅ |
| Categorical Values Reviewed | ✅ |
| Engineered Columns Validated | ✅ |
| Formula Accuracy Verified | ✅ |
| Dataset Converted to Excel Table | ✅ |

---

## Data Quality Improvements

The following actions were completed during the Data Preparation phase:

- Verified that no missing values affected analytical results.
- Confirmed the absence of duplicate employee records.
- Standardized categorical values to ensure reporting consistency.
- Validated all engineered columns against their underlying business rules.
- Confirmed that PivotTables and dashboard calculations referenced the prepared dataset correctly.
- Converted the dataset into an Excel Table to support structured references, automatic expansion, and dynamic reporting.

These validation steps improve data integrity and ensure that all dashboard metrics are based on a consistent and analysis-ready dataset.

---

# 6. Conclusion

The **Data Dictionary** serves as the primary reference document for the HR Analytics dataset used throughout this project.

By documenting every field, its data type, business meaning, and engineered transformation, this document establishes a consistent understanding of the dataset for analysts, reviewers, and project stakeholders.

The standardized structure improves data transparency, simplifies future maintenance, and supports reproducible analysis across data preparation, PivotTable reporting, dashboard development, and business documentation.

Together with the accompanying project documentation, this Data Dictionary provides a complete technical reference for the HR Analytics Dashboard and contributes to a well-documented, portfolio-ready analytics project.

---

# End of Document

---

**Document Status:** Final

**Project:** HR Analytics Dashboard

**Document:** Data Dictionary

**Documentation Version:** v1.0.0

**Prepared Using:** Microsoft Excel

**Prepared By:** Micheal

**Last Updated:** August 2026