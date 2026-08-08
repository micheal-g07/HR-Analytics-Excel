# HR Analytics Dashboard  <a name="top"></a>

> An end-to-end Microsoft Excel HR Analytics project focused on employee attrition, workforce demographics, compensation, satisfaction, performance, and organizational analysis.

![HR Analytics Dashboard](09_Screenshots/Dashboard.png)

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Business Problem](#2-business-problem)
- [3. Project Objectives](#3-project-objectives)
- [4. Dataset](#4-dataset)
- [5. Project Workflow](#5-project-workflow)
- [6. Tools & Techniques](#6-tools--techniques)
- [7. Dashboard](#7-dashboard)
- [8. Key Business Insights](#8-key-business-insights)
- [9. Repository Structure](#9-repository-structure)
- [10. Documentation](#10-documentation)
- [11. How to Use](#11-how-to-use)
- [12. Workbook Access & Protection](#12-workbook-access--protection)
- [13. Dataset Attribution](#13-dataset-attribution)
- [14. Limitations](#14-limitations)
- [15. License](#15-license)
- [16. Author](#16-author)

---

## 1. Project Overview

The **HR Analytics Dashboard** is an end-to-end Microsoft Excel analytics project developed to transform employee-level HR data into an interactive business intelligence solution.

The project follows a structured analytics lifecycle, beginning with raw employee data and progressing through data auditing, data cleaning, feature engineering, data preparation, Excel-based analysis, dashboard development, business insights, and professional documentation.

Using Microsoft Excel as the primary analytical platform, the project transforms raw HR data into meaningful workforce insights that support Human Resource decision-making and workforce planning.

The final deliverable is an interactive executive dashboard supported by structured documentation covering the complete analytical workflow.

### Project Scope

The analysis focuses on:

- Workforce demographics
- Organizational structure
- Employee attrition
- Compensation
- Employee satisfaction
- Performance
- Overtime
- Workforce experience and tenure

[↑ Back to Top](#top)

---

## 2. Business Problem

Human Resource teams need reliable workforce insights to monitor employee retention, understand workforce composition, and identify patterns associated with employee attrition.

Raw employee data can be difficult to interpret because it may contain numerical codes, detailed employee attributes, and fields that are not immediately suitable for business reporting.

Without structured preparation and analysis, HR teams may struggle to:

- Monitor employee attrition.
- Identify departments with higher employee turnover.
- Analyze attrition across job roles.
- Understand workforce demographics.
- Evaluate compensation patterns.
- Examine the relationship between overtime and attrition.
- Compare employee satisfaction and workforce characteristics.
- Support data-driven workforce planning.

This project addresses these challenges by transforming raw employee data into a structured, analysis-ready dataset and an interactive Excel dashboard.

The resulting solution enables users to explore workforce metrics through KPI cards, PivotCharts, and interactive slicers.

[↑ Back to Top](#top)

---

## 3. Project Objectives

The project was developed with the following objectives:

- Build a complete HR Analytics solution using Microsoft Excel.
- Audit and prepare raw employee data for analysis.
- Standardize data and validate the analysis-ready dataset.
- Create business-oriented engineered features.
- Develop reusable PivotTable-based analysis.
- Build dynamic KPI cards and PivotCharts.
- Design an interactive executive dashboard.
- Analyze employee attrition across multiple workforce dimensions.
- Generate meaningful business insights.
- Document the complete analytical workflow professionally.
- Deliver a structured portfolio project suitable for recruiter and interview evaluation.

[↑ Back to Top](#top)

---

## 4. Dataset

The project uses the **IBM HR Analytics Employee Attrition & Performance** dataset, which contains employee-level information covering demographics, employment, compensation, experience, satisfaction, performance, and attrition.

The dataset was prepared and transformed before analysis to create a consistent, analysis-ready structure for PivotTables, PivotCharts, KPI calculations, and dashboard reporting.

### Dataset Summary

| Attribute | Details |
|---|---|
| Dataset | IBM HR Analytics Employee Attrition & Performance |
| Records | 1,470 employees |
| Original Columns | 35 |
| Engineered Columns | 12 |
| Final Columns | 47 |
| Missing Values | None |
| Duplicate Records | None |
| Primary Tool | Microsoft Excel |

### Dataset Source

The original dataset is available on Kaggle:

[IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

### Data Domains

The dataset supports analysis across the following business domains:

- **Demographics** - Age, Gender, Marital Status, Education, and Distance from Home
- **Employment** - Department, Job Role, Job Level, Business Travel, and Overtime
- **Compensation** - Monthly Income, Rates, and Salary Hike
- **Experience** - Total Working Years, Tenure, Promotions, and Previous Employers
- **Satisfaction** - Job, Environment, Relationship, and Work-Life Balance
- **Performance** - Employee Performance Ratings
- **Attrition** - Employee departure status and related analytical indicators
- **Engineered Features** - Business-friendly categories and analytical flags created during data preparation

### Data Preparation

Before analysis, the dataset underwent a structured preparation process that included:

- Data auditing
- Data cleaning
- Data type validation
- Categorical value review
- Feature engineering
- Data quality validation
- Preparation for PivotTable and dashboard analysis

The final analysis-ready dataset was then used as the foundation for the Excel analysis and interactive dashboard.

[↑ Back to Top](#top)

---

## 5. Project Workflow

The project follows a structured end-to-end analytics workflow designed to transform raw employee data into a validated, analysis-ready, and interactive reporting solution.

![Project Workflow](09_Screenshots/Project_Workflow.png)

### Workflow Stages

| Stage | Description |
|---|---|
| **Business Understanding** | Defined the project scope, HR business objectives, analytical requirements, and dashboard goals. |
| **Data Collection** | Obtained and reviewed the IBM HR Analytics Employee Attrition & Performance dataset. |
| **Data Audit** | Examined the dataset structure, columns, data types, missing values, duplicates, and potential data quality issues. |
| **Data Cleaning** | Standardized and cleaned the dataset to establish a reliable foundation for analysis. |
| **Feature Engineering** | Created business-oriented categories and analytical indicators from existing employee attributes. |
| **Data Preparation** | Validated the prepared dataset and structured it for efficient Excel analysis. |
| **PivotTable Analysis** | Developed PivotTables and supporting calculations to analyze workforce trends and HR metrics. |
| **Interactive Dashboard** | Built KPI cards, PivotCharts, and slicers to provide an interactive executive reporting experience. |
| **Business Insights** | Interpreted analytical results and identified workforce, attrition, compensation, and satisfaction insights. |
| **Documentation** | Created structured technical and business documentation covering the project methodology, analysis, dashboard, and supporting references. |

### Analytics Lifecycle

The workflow was completed sequentially to maintain data quality and analytical consistency throughout the project. Each stage produced an output that served as the foundation for the following stage.

[↑ Back to Top](#top)

---

## 6. Tools & Techniques

The project was developed entirely in **Microsoft Excel**, using Excel's data preparation, analytical, visualization, and reporting capabilities to build the complete HR Analytics solution.

### Primary Tool

| Tool | Purpose |
|---|---|
| **Microsoft Excel** | Data cleaning, feature engineering, analysis, KPI development, dashboard creation, and reporting |

### Excel Techniques

#### Data Preparation

- Excel Tables
- Structured References
- Sorting and Filtering
- Data Validation
- Data Type Standardization
- Custom Formatting

#### Feature Engineering

- `IF`
- `IFS`
- `AND`
- Nested Logical Functions
- Lookup Tables
- Logical Classification

#### Data Analysis

- PivotTables
- PivotCharts
- Aggregations
- Filtering
- Sorting
- Grouping
- KPI Calculations
- Comparative Analysis

#### Dashboard Development

- Dynamic KPI Cards
- `GETPIVOTDATA`
- Interactive Slicers
- PivotCharts
- Shape Formatting
- Number Formatting
- Dashboard Layout Design
- Worksheet Protection
- Workbook Structure Protection

### Analytical Skills

The project demonstrates practical experience in:

- Data Cleaning
- Data Validation
- Feature Engineering
- Exploratory Data Analysis
- KPI Development
- Data Visualization
- Workforce Analysis
- Employee Attrition Analysis
- Compensation Analysis
- Demographic Analysis
- Business Reporting
- Business Insight Generation

### Documentation & Project Practices

The project also demonstrates:

- Structured project organization
- Data quality documentation
- Data dictionary development
- Feature engineering documentation
- Dashboard documentation
- Reproducible analytical workflow
- Professional project documentation
- GitHub portfolio organization

[↑ Back to Top](#top)

---

## 7. Dashboard

The final deliverable is an interactive **HR Analytics Dashboard** developed in Microsoft Excel.

The dashboard consolidates key workforce metrics and analytical findings into a single executive reporting interface. Users can explore employee characteristics, organizational structure, attrition, overtime, compensation, and satisfaction through dynamic KPI cards, PivotCharts, and interactive slicers.

![HR Analytics Dashboard](09_Screenshots/Dashboard.png)

---

### Dashboard KPIs

The dashboard contains eight KPI cards:

| KPI | Purpose |
|---|---|
| **Total Employees** | Shows the total number of employees in the selected dataset or filtered population. |
| **Active Employees** | Shows the number of employees who remain with the organization. |
| **Employees Left** | Shows the number of employees who have left the organization. |
| **Attrition Rate** | Measures employee attrition within the selected population. |
| **Average Age** | Shows the average age of employees. |
| **Average Monthly Income** | Shows the average monthly income of employees. |
| **Average Years at Company** | Shows average organizational tenure. |
| **Average Job Satisfaction** | Shows the average employee job satisfaction rating. |

---

### Dashboard Visualizations

The dashboard contains eight dynamic visualizations:

- **Gender Distribution** - Workforce composition by gender.
- **Department Distribution** - Employee distribution across departments.
- **Job Role Distribution** - Workforce distribution across job roles.
- **Age Group Distribution** - Workforce distribution across career-stage age groups.
- **Attrition by Department** - Comparison of active employees and employee departures by department.
- **Top Job Roles by Employee Attrition** - Job roles with the highest number of employee departures.
- **Impact of Overtime on Attrition** - Comparison of attrition between overtime and non-overtime employees.
- **Average Monthly Income by Department** - Average monthly income across departments.

---

### Interactive Slicers

The dashboard provides six slicers for interactive filtering:

- Department
- Job Role
- Gender
- OverTime
- Business Travel
- Marital Status

Slicer selections dynamically update the connected KPI cards and visualizations, allowing users to analyze specific employee segments without modifying the underlying dataset.

---

### Filtered Dashboard Example

The following screenshot demonstrates the dashboard after applying filters:

![Filtered HR Analytics Dashboard](09_Screenshots/Dashboard_Filtered.png)

This demonstrates the interactive nature of the dashboard, where KPI values and visualizations respond to the selected workforce segment.

---

### Dashboard Design

The dashboard follows a single-page executive reporting layout designed to prioritize:

- Clear visual hierarchy
- Consistent formatting
- KPI visibility
- Minimal visual clutter
- Logical chart placement
- Interactive filtering
- Business-focused visualization

The dashboard and workbook structure are protected to prevent accidental modification while preserving the intended interactive reporting experience.

[↑ Back to Top](#top)

---

## 8. Key Business Insights

The completed analysis and dashboard highlight several workforce patterns that are relevant to Human Resource planning and employee retention.

### Workforce Overview

- The organization contains **1,470 employees**, including **1,233 active employees** and **237 employees who have left**.
- The overall **employee attrition rate is 16.12%**.
- The workforce is primarily concentrated within the **Early Career** and **Mid Career** groups.

### Organizational Insights

- **Research & Development** is the largest department by employee count.
- **Sales** is the second-largest department.
- **Sales Executives, Research Scientists, and Laboratory Technicians** represent some of the largest operational job roles.

### Attrition Insights

- Research & Development records the highest number of employee departures, largely reflecting its larger workforce size.
- **Laboratory Technicians and Sales Executives** show the highest employee attrition among job roles.
- Employees working **overtime** demonstrate substantially higher attrition than employees who do not work overtime.

### Compensation & Satisfaction

- **Sales** has the highest average monthly income among departments, followed by Human Resources and Research & Development.
- Overall employee job satisfaction is moderate.
- Employee performance ratings remain consistently high across the organization.

### Business Implications

These findings highlight several areas that HR teams could investigate further:

- Retention strategies for high-attrition job roles.
- Workload and overtime management.
- Department-specific employee retention patterns.
- Compensation and career progression.
- Employee engagement and satisfaction.

The dashboard provides a descriptive view of these patterns and can be used as a starting point for deeper HR investigation and workforce planning.

[↑ Back to Top](#top)

---

## 9. Repository Structure

The repository is organized according to the project lifecycle, with each major phase separated into its own directory.

This structure makes the project easier to navigate, review, maintain, and reproduce.

```text
HR-Analytics-Excel/
│
├── 01_Project_Understanding/
│
├── 02_Data_Source/
│
├── 03_Data_Audit/
│
├── 04_Data_Cleaning/
│
├── 05_Data_Preparation/
│
├── 06_Excel_Analysis/
│
├── 07_Dashboard/
│   └── HR_Analytics_Dashboard.xlsx
│
├── 08_Documentation/
│
├── 09_Screenshots/
│   ├── Dashboard.png
│   ├── Dashboard_Filtered.png
│   └── Project_Workflow.png
│
├── README.md
├── LICENSE
└── .gitignore
```

### Folder Structure

| Folder / File | Purpose |
|---|---|
| `01_Project_Understanding/` | Business requirements, project scope, objectives, and analytical questions. |
| `02_Data_Source/` | Dataset source information and source documentation. |
| `03_Data_Audit/` | Initial data profiling, structural review, and data quality assessment. |
| `04_Data_Cleaning/` | Data cleaning procedures and validation records. |
| `05_Data_Preparation/` | Prepared dataset and documentation of transformation activities. |
| `06_Excel_Analysis/` | PivotTable analysis, KPI analysis, and analytical findings. |
| `07_Dashboard/` | Final interactive Excel workbook and dashboard-related documentation. |
| `08_Documentation/` | Data Dictionary, Feature Engineering documentation, and Project Summary. |
| `09_Screenshots/` | Dashboard and project workflow images used for portfolio presentation. |
| `README.md` | Main GitHub project documentation and entry point. |
| `LICENSE` | License governing the project's original materials. |
| `.gitignore` | Prevents temporary and unnecessary files from being committed. |

### Project Organization

The numbered folder structure reflects the sequence in which the project was developed:

```text
Understanding
     ↓
Source
     ↓
Audit
     ↓
Cleaning
     ↓
Preparation
     ↓
Analysis
     ↓
Dashboard
     ↓
Documentation
     ↓
Portfolio Presentation
```

This organization separates analytical outputs from supporting documentation while allowing reviewers to trace the project from the original business requirements through the final dashboard.

[↑ Back to Top](#top)

---

## 10. Documentation

The project includes supporting documentation covering the analytical workflow, data preparation, dashboard usage, and technical definitions.

The documentation is organized to allow reviewers to understand both the business analysis and the technical methodology behind the final dashboard.

### Documentation Set

| Document | Purpose |
|---|---|
| **Excel Analysis Report** | Documents the Excel-based analysis, KPIs, analytical findings, and business interpretation. |
| **Dashboard Guide** | Explains the dashboard layout, KPI cards, slicers, visualizations, and dashboard usage. |
| **Data Dictionary** | Defines the dataset fields, data types, business meanings, and engineered features. |
| **Feature Engineering** | Documents the engineered columns, transformation logic, business purpose, and validation. |
| **Project Summary** | Provides an executive overview of the complete project, workflow, dashboard, insights, and skills demonstrated. |

### Documentation Formats

The documentation is provided in the following formats:

- **Markdown (`.md`)** - GitHub-friendly technical documentation.
- **Microsoft Word (`.docx`)** - formatted documentation for offline review.
- **PDF (`.pdf`)** - portable documentation for convenient sharing and presentation.

### Documentation Location

All supporting documentation is available in:

```text
08_Documentation/
```

The documentation is intentionally separated from the main README so that the README remains concise while detailed technical and analytical information remains accessible to reviewers.

[↑ Back to Top](#top)

---

## 11. How to Use

The final Excel workbook is available in the `07_Dashboard/` directory.

### 1. Open the Workbook

Open:

```text
07_Dashboard/HR_Analytics_Dashboard.xlsx
```

The workbook opens to the main **HR Analytics Dashboard**.

### 2. Review the KPI Cards

The dashboard provides eight KPI cards summarizing the selected workforce:

- Total Employees
- Active Employees
- Employees Left
- Attrition Rate
- Average Age
- Average Monthly Income
- Average Years at Company
- Average Job Satisfaction

### 3. Use the Slicers

Use the interactive slicers on the dashboard to filter the analysis by:

- Department
- Job Role
- Gender
- OverTime
- Business Travel
- Marital Status

Multiple slicers can be used together to analyze specific employee segments.

### 4. Review the Updated Analysis

After applying a filter, the connected KPI cards and PivotCharts update automatically.

This allows users to compare workforce characteristics and attrition patterns across different employee groups.

### 5. Reset Filters

Use the **Clear Filter** option within a slicer to remove an applied filter and return to the broader dashboard view.

### 6. Review Supporting Documentation

For detailed information about the project, refer to:

```text
08_Documentation/
```

The documentation includes the Data Dictionary, Feature Engineering reference, Project Summary, and Dashboard Guide.

### Recommended Viewing

For the best dashboard experience:

- Open the workbook in **Microsoft Excel**.
- Use the dashboard's interactive slicers to explore the data.
- Keep the workbook structure protected.
- Avoid modifying or deleting dashboard objects, PivotTables, or supporting worksheets.

[↑ Back to Top](#top)

---

## 12. Workbook Access & Protection

The final Excel workbook has been protected to preserve the dashboard layout, workbook structure, and analytical components while maintaining the intended interactive functionality.

### Protection Status

| Component | Status |
|---|---|
| Dashboard Worksheet | Protected |
| Workbook Structure | Protected |
| Dashboard Layout | Protected |
| Supporting Worksheets | Protected |
| Slicer Filtering | Enabled |
| Slicer Position & Size | Fixed |
| KPI Updates | Enabled through slicer filtering |
| Workbook Password | Not publicly disclosed |

### Purpose of Protection

Workbook protection is used to prevent accidental modification of:

- Dashboard layout and positioning
- KPI card structures
- PivotTables and supporting calculations
- Charts and visual elements
- Slicer configuration
- Workbook structure

The protection is intended to preserve the integrity of the completed analytical solution while allowing users to interact with the dashboard as designed.

### Password

The workbook is password protected. The password is **not published in this repository or its documentation**.

This prevents unauthorized modification of protected workbook components while keeping the public repository safe for portfolio and recruiter review.

> If access to protected workbook components is required for review or modification, the password can be provided separately by the project owner.

[↑ Back to Top](#top)

---

## 13. Dataset Attribution

This project uses the **IBM HR Analytics Employee Attrition & Performance** dataset as its underlying data source.

The dataset provides employee-level information used to perform workforce, compensation, satisfaction, performance, and attrition analysis.

### Dataset Source

| Item | Details |
|---|---|
| Dataset | IBM HR Analytics Employee Attrition & Performance |
| Source Platform | Kaggle |
| Data Provider | IBM |
| Records Used | 1,470 employees |
| Original Columns | 35 |
| Project Engineered Columns | 12 |
| Final Analysis Columns | 47 |

**Source:** [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

### Use of the Dataset

The dataset was used as the starting point for this project and was subsequently prepared and transformed for analytical purposes.

Project-specific work includes:

- Data auditing
- Data cleaning
- Data preparation
- Feature engineering
- Excel-based analysis
- KPI development
- Dashboard development
- Business insight generation
- Project documentation

### Original Dataset vs. Project Work

The underlying dataset is a third-party resource and is **not claimed as original work**.

The following components were developed as part of this project:

- Data preparation workflow
- Engineered features
- Excel analysis
- KPI calculations
- Interactive dashboard
- Dashboard design
- Business insights
- Documentation
- Project repository structure

Users should refer to the original dataset source for its applicable ownership, attribution, and usage terms.

[↑ Back to Top](#top)

---

## 14. Limitations

While the HR Analytics Dashboard provides a structured view of workforce and attrition patterns, several limitations should be considered when interpreting the results.

### Dataset Limitations

- The analysis is based on a single employee-level HR dataset containing **1,470 records**.
- The dataset represents a specific organizational context and may not generalize to other organizations, industries, or geographic regions.
- The available variables limit the scope of workforce analysis to the attributes included in the dataset.
- The dataset does not provide sufficient context to explain all underlying reasons for employee attrition.

### Analytical Limitations

- The dashboard primarily provides **descriptive analysis** rather than predictive or prescriptive analytics.
- Relationships identified between variables should not automatically be interpreted as causal relationships.
- For example, higher attrition among employees working overtime indicates an observed association, but the analysis does not establish that overtime directly causes employee attrition.
- Dashboard results depend on the quality and completeness of the underlying dataset.

### Excel Limitations

- The solution was developed in Microsoft Excel and therefore relies on Excel's PivotTable, PivotChart, formula, and slicer capabilities.
- The dashboard is designed for interactive reporting rather than automated real-time data refresh.
- The workbook is protected to preserve its structure and dashboard functionality, which limits direct modification of protected components.

### Interpretation

The findings presented in this project should therefore be considered **analytical observations rather than definitive causal conclusions**.

Further investigation using additional organizational data, statistical testing, longitudinal employee records, or predictive modeling could provide deeper insights into the factors associated with employee attrition.

[↑ Back to Top](#top)

---

## 15. License

This project is licensed under the **MIT License**.

The MIT License applies to the original project materials created for this repository, including the Excel analysis, dashboard, documentation, project structure, and other original project assets.

The underlying **IBM HR Analytics Employee Attrition & Performance** dataset is a third-party resource and is not claimed as original work. Its use remains subject to the applicable terms of its original source.

See the [`LICENSE`](LICENSE) file for the complete license text.

[↑ Back to Top](#top)

---

## 16. Author

### Micheal

Data Analytics Project focused on the practical application of Microsoft Excel for data preparation, analysis, visualization, dashboard development, and business reporting.

### Project Focus

- Data Analytics
- Microsoft Excel
- HR Analytics
- Data Cleaning
- Feature Engineering
- PivotTable Analysis
- Dashboard Development
- Business Intelligence
- Data Visualization

### Connect

- **LinkedIn:** [Micheal](https://www.linkedin.com/in/micheal-gonsalvis)
- **GitHub:** [Micheal](https://github.com/micheal-g07)

This project is part of my Data Analytics portfolio and demonstrates an end-to-end approach to transforming raw business data into a structured analytical and reporting solution.

[↑ Back to Top](#top)

---

## Project Status

**Status:** Completed

**Version:** v1.0.0

**Primary Tool:** Microsoft Excel

**Project Type:** HR Analytics / Business Intelligence

---

**Thank you for reviewing this project.**

[↑ Back to Top](#top)