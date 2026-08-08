# Feature Engineering

## IBM HR Analytics Dashboard

---

| Property | Value |
|----------|-------|
| **Project** | HR Analytics Dashboard |
| **Document** | Feature Engineering |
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
| v1.0.0 | August 2026 | Initial release of the Feature Engineering document. |

---

# Table of Contents

1. Introduction
2. Purpose of Feature Engineering
3. Engineered Features
4. Business Benefits
5. Validation
6. Conclusion

---

# 1. Introduction

## Purpose

Feature Engineering is the process of creating new variables from existing data to improve analysis, reporting, and business decision-making.

Within this project, several engineered features were created to transform raw employee attributes into business-friendly categories that simplify workforce analysis and support interactive dashboard development.

These engineered fields improve readability, enable meaningful grouping within PivotTables, and reduce repetitive calculations throughout the reporting process.

---

## Objectives

The feature engineering process was designed to:

- Improve data readability.
- Simplify PivotTable analysis.
- Create business-friendly reporting categories.
- Support KPI calculations.
- Enable dynamic dashboard filtering.
- Improve consistency across analytical reports.

---

# 2. Purpose of Feature Engineering

Raw datasets often contain detailed numerical values that are difficult to interpret directly.

For example:

- Employee age is easier to analyze when grouped into career stages.
- Salary becomes more meaningful when categorized into income bands.
- Satisfaction ratings become easier to interpret when converted into descriptive labels.

By transforming numerical values into business-oriented categories, feature engineering improves both analytical efficiency and dashboard usability.

Within this project, all engineered features were created using Microsoft Excel formulas and validated before being incorporated into PivotTables and dashboard visualizations.

---

# 3. Engineered Features

## Overview

During the Data Preparation phase, **12 engineered features** were created to transform raw employee attributes into business-friendly variables.

These features simplify reporting, improve data consistency, enable meaningful segmentation, and support interactive dashboard development.

Each engineered feature was validated before being incorporated into PivotTables, KPI calculations, and dashboard visualizations.

---

## Engineered Feature Summary

| Feature | Source Column(s) | Data Type | Business Purpose |
|---------|------------------|-----------|------------------|
| Age_Group | Age | Text | Groups employees into career-stage age categories. |
| Income_Band | MonthlyIncome | Text | Segments employees into salary ranges. |
| YearsAtCompany_Group | YearsAtCompany | Text | Groups employees based on organizational tenure. |
| TotalWorkingYears_Group | TotalWorkingYears | Text | Categorizes employees by professional experience. |
| Attrition_Flag | Attrition | Integer | Creates a binary indicator for KPI calculations. |
| OverTime_Flag | OverTime | Integer | Creates a binary indicator for overtime analysis. |
| DistanceFromHome_Group | DistanceFromHome | Text | Groups commuting distance into reporting categories. |
| JobSatisfaction_Level | JobSatisfaction | Text | Converts satisfaction ratings into descriptive labels. |
| EnvironmentSatisfaction_Level | EnvironmentSatisfaction | Text | Converts environment ratings into descriptive labels. |
| WorkLifeBalance_Level | WorkLifeBalance | Text | Converts work-life balance ratings into descriptive labels. |
| PerformanceRating_Label | PerformanceRating | Text | Converts performance ratings into descriptive labels. |
| Education_Level | Education | Text | Converts education codes into readable qualification levels. |

---

# 3.1 Age_Group

### Source Column

- Age

### Business Logic

Employee ages were grouped into career-stage categories to simplify demographic analysis and workforce segmentation.

### Business Purpose

- Analyze workforce maturity.
- Support age-based reporting.
- Improve dashboard readability.

### Example Output

| Age | Age_Group |
|----:|-----------|
| 24 | Young Adult |
| 31 | Early Career |
| 39 | Mid Career |
| 47 | Experienced |
| 58 | Senior |

---

# 3.2 Income_Band

### Source Column

- MonthlyIncome

### Business Logic

Monthly income values were categorized into salary bands to simplify compensation analysis.

### Business Purpose

- Analyze salary distribution.
- Compare compensation across employee groups.
- Improve executive reporting.

### Example Output

| Monthly Income | Income_Band |
|---------------:|-------------|
| 2,900 | Low Income |
| 5,800 | Medium Income |
| 11,200 | High Income |

---

# 3.3 YearsAtCompany_Group

### Source Column

- YearsAtCompany

### Business Logic

Employees were grouped according to organizational tenure.

### Business Purpose

- Analyze employee retention.
- Identify workforce stability.
- Support tenure-based reporting.

### Example Output

| Years at Company | Group |
|-----------------:|-------|
| 2 | Early Tenure |
| 7 | Established |
| 14 | Long Tenure |

---

# 3.4 TotalWorkingYears_Group

### Source Column

- TotalWorkingYears

### Business Logic

Professional experience was categorized into business-friendly experience groups.

### Business Purpose

- Evaluate workforce experience.
- Compare junior and experienced employees.
- Support workforce planning.

### Example Output

| Total Working Years | Group |
|--------------------:|-------|
| 3 | Early Career |
| 11 | Experienced |
| 24 | Veteran |

---

# 3.5 Attrition_Flag

### Source Column

- Attrition

### Business Logic

Employee attrition values were converted into numeric indicators.

- Yes → 1
- No → 0

### Business Purpose

- Simplify KPI calculations.
- Support PivotTable aggregations.
- Improve dashboard performance.

---

# 3.6 OverTime_Flag

### Source Column

- OverTime

### Business Logic

OverTime values were converted into binary indicators.

- Yes → 1
- No → 0

### Business Purpose

- Analyze overtime trends.
- Compare overtime against employee attrition.
- Improve reporting calculations.

---

# 3.7 DistanceFromHome_Group

### Source Column

- DistanceFromHome

### Business Logic

Employee commuting distances were grouped into broader distance categories.

### Business Purpose

- Analyze commuting patterns.
- Support workforce accessibility reporting.
- Improve visualization readability.

### Example Output

| Distance | Group |
|---------:|-------|
| 4 | Nearby |
| 12 | Moderate |
| 25 | Far |

---

# 3.8 JobSatisfaction_Level

### Source Column

- JobSatisfaction

### Business Logic

Numeric satisfaction ratings were converted into descriptive labels.

### Business Purpose

- Improve dashboard readability.
- Simplify satisfaction reporting.
- Make reports easier for business users.

### Example Output

| Rating | Label |
|--------|-------|
| 1 | Low |
| 2 | Medium |
| 3 | High |
| 4 | Very High |

---

# 3.9 EnvironmentSatisfaction_Level

### Source Column

- EnvironmentSatisfaction

### Business Logic

Environment satisfaction ratings were converted into descriptive categories.

### Business Purpose

- Improve workplace satisfaction reporting.
- Enhance PivotTable readability.

---

# 3.10 WorkLifeBalance_Level

### Source Column

- WorkLifeBalance

### Business Logic

Work-life balance ratings were converted into descriptive categories.

### Business Purpose

- Improve employee well-being reporting.
- Support HR decision-making.

---

# 3.11 PerformanceRating_Label

### Source Column

- PerformanceRating

### Business Logic

Performance ratings were converted into descriptive labels.

### Business Purpose

- Improve performance reporting.
- Enhance dashboard readability.
- Simplify executive reporting.

### Example Output

| Rating | Label |
|--------|-------|
| 3 | Excellent |
| 4 | Outstanding |

---

# 3.12 Education_Level

### Source Column

- Education

### Business Logic

Numeric education codes were translated into descriptive education levels.

### Business Purpose

- Improve report readability.
- Support demographic analysis.
- Remove dependence on numeric codes.

### Example Output

| Code | Education Level |
|-----:|-----------------|
| 1 | Below College |
| 2 | College |
| 3 | Bachelor |
| 4 | Master |
| 5 | Doctor |

---

## Section Summary

The engineered features transformed raw employee data into business-oriented attributes that improved analytical efficiency, simplified reporting, and enhanced the usability of the HR Analytics Dashboard.

These engineered columns reduced repetitive calculations, enabled meaningful workforce segmentation, and supported dynamic KPI calculations and interactive visualizations throughout the project.

---

# 4. Business Benefits

The engineered features significantly enhanced the analytical capabilities of the HR Analytics dataset by transforming raw employee data into meaningful business attributes.

Rather than relying solely on raw numerical values, the engineered features introduced standardized categories that improved data interpretation, simplified reporting, and enabled more effective decision-making.

---

## Key Benefits

### Improved Data Readability

Numeric values such as education levels, satisfaction ratings, and performance scores were converted into descriptive labels that are easier for business users to understand.

This improved the clarity of PivotTables, charts, and dashboard visualizations.

---

### Enhanced Workforce Segmentation

Grouping employees into business-oriented categories enabled more meaningful workforce analysis.

Examples include:

- Age grouped into career stages
- Salary grouped into income bands
- Experience grouped by tenure
- Commuting distance grouped into reporting categories

These transformations simplified comparative analysis across employee segments.

---

### Simplified KPI Calculations

Binary indicator fields such as **Attrition_Flag** and **OverTime_Flag** simplified KPI calculations by eliminating the need for repetitive conditional formulas.

These engineered features improved the efficiency and consistency of PivotTable aggregations and dashboard metrics.

---

### Improved Dashboard Usability

Business-friendly labels replaced technical codes and numeric values, making the dashboard more intuitive for managers and stakeholders.

Interactive slicers and PivotCharts became easier to interpret, improving the overall user experience.

---

### Consistent Business Reporting

Standardized categories ensured that the same business logic was applied consistently throughout the project.

This consistency reduced reporting errors and improved the reliability of analytical results.

---

# 5. Validation

To ensure the accuracy and reliability of the engineered features, each calculated column was validated before being used in analysis and dashboard development.

---

## Validation Process

The following quality assurance checks were performed during the Data Preparation phase:

| Validation Activity | Status |
|---------------------|:------:|
| Formula logic reviewed | ✅ |
| Formula results verified | ✅ |
| Category assignments validated | ✅ |
| Boundary conditions tested | ✅ |
| PivotTable calculations verified | ✅ |
| Dashboard KPI calculations validated | ✅ |
| Slicer interactions tested | ✅ |

---

## Validation Approach

Each engineered feature was compared against its corresponding source column to confirm that the transformation logic produced the expected business category or calculated value.

Special attention was given to:

- Age grouping boundaries
- Income band classification
- Experience group thresholds
- Binary flag conversions
- Descriptive label mappings
- PivotTable aggregation accuracy

Validation was performed using sample records, cross-checks with source values, and dashboard testing to ensure consistent results across all analyses.

---

## Outcome

All engineered features were successfully validated and incorporated into the final dataset without introducing inconsistencies or calculation errors.

The validated features were subsequently used throughout the PivotTable analysis, KPI calculations, and interactive dashboard.

---

# 6. Conclusion

Feature Engineering played a critical role in transforming the raw IBM HR Analytics dataset into an analysis-ready dataset suitable for business reporting and dashboard development.

By creating twelve engineered features, the project improved data readability, standardized business categories, simplified analytical calculations, and enhanced the overall reporting experience.

The engineered features served as the foundation for dynamic PivotTables, interactive visualizations, KPI cards, and executive dashboard reporting, enabling users to analyze workforce trends more effectively.

Combined with the Data Cleaning, Data Preparation, and Excel Analysis phases, the Feature Engineering process contributed to a structured, reliable, and maintainable analytics solution that demonstrates practical Microsoft Excel skills for real-world Human Resource Analytics.

---

# End of Document

---

**Document Status:** Final

**Project:** HR Analytics Dashboard

**Document:** Feature Engineering

**Documentation Version:** v1.0.0

**Prepared Using:** Microsoft Excel

**Prepared By:** Micheal

**Last Updated:** August 2026