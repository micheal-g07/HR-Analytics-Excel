# Excel Analysis Report

## IBM HR Analytics Dashboard

---

| Property | Value |
|----------|-------|
| **Project** | HR Analytics Dashboard |
| **Document** | Excel Analysis Report |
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
| v1.0.0 | August 2026 | Initial release of the Excel Analysis Report. |

---

# Table of Contents

1. Executive Summary
2. Analysis Objectives
3. Excel Techniques Used
4. Workforce Overview
5. Demographic Analysis
6. Key Demographic Insights
7. Organizational Analysis
8. Key Organizational Insights
9. Compensation, Satisfaction & Performance Analysis
10. Attrition Analysis
11. Business Recommendations
12. Conclusion

---

# 1. Executive Summary

This report presents a comprehensive analysis of the **IBM HR Analytics Employee Attrition & Performance** dataset using **Microsoft Excel**.

Following the completion of data cleaning, feature engineering, dataset validation, and data preparation, Excel's analytical capabilities were utilized to transform raw employee records into meaningful business insights. The project leverages **Excel Tables, PivotTables, PivotCharts, GETPIVOTDATA, KPI Cards, and Interactive Slicers** to analyze workforce composition, employee attrition, compensation, job satisfaction, organizational structure, and overall workforce performance.

The primary objective of this analysis is to identify workforce trends, understand the factors influencing employee attrition, and provide actionable recommendations that support strategic Human Resource decision-making.

The project concludes with an interactive executive dashboard that enables stakeholders to explore HR metrics dynamically through real-time filtering and KPI updates.

---

# 2. Analysis Objectives

## Purpose of the Analysis

The analysis was conducted to answer key business questions related to workforce management and employee retention.

### Primary Objectives

- Analyze the overall workforce composition.
- Measure employee attrition and retention.
- Evaluate workforce distribution across departments and job roles.
- Identify demographic trends within the organization.
- Analyze employee compensation across departments.
- Evaluate employee satisfaction and work-life balance.
- Investigate the relationship between overtime and employee attrition.
- Generate business insights to support Human Resource decision-making.

---

## Key Business Questions

The analysis aims to answer the following questions:

- What is the current workforce size?
- What percentage of employees have left the organization?
- Which departments experience the highest employee turnover?
- Which job roles are most affected by attrition?
- How is the workforce distributed across age groups and gender?
- Does overtime significantly impact employee attrition?
- How does compensation vary across departments?
- What is the overall employee satisfaction level?
- Which workforce characteristics should HR prioritize for improvement?

---

# 3. Excel Techniques Used

The project demonstrates the use of Microsoft Excel as a Business Intelligence and Data Analytics platform.

## Data Preparation

The dataset was prepared using several data transformation techniques, including:

- Data validation
- Duplicate verification
- Missing value inspection
- Data consistency checks
- Feature engineering
- Business-friendly categorization
- Formula validation

---

## Feature Engineering

To improve analytical capabilities, the following calculated columns were created:

| Calculated Column | Business Purpose |
|-------------------|------------------|
| Age_Group | Workforce age segmentation |
| Income_Band | Salary segmentation |
| YearsAtCompany_Group | Employee tenure analysis |
| TotalWorkingYears_Group | Experience analysis |
| Attrition_Flag | KPI calculations |
| OverTime_Flag | Overtime analysis |
| DistanceFromHome_Group | Commute analysis |
| JobSatisfaction_Level | Satisfaction reporting |
| EnvironmentSatisfaction_Level | Workplace satisfaction reporting |
| WorkLifeBalance_Level | Work-life balance reporting |
| PerformanceRating_Label | Performance reporting |
| Education_Level | Education reporting |

---

## Excel Features Utilized

The following Excel features were used throughout the project:

### Data Management

- Excel Tables
- Structured References
- Named Ranges
- Data Validation

### Data Analysis

- PivotTables
- PivotCharts
- Sorting and Filtering
- Custom Grouping
- Aggregations

### Dashboard Development

- GETPIVOTDATA
- Linked KPI Cards
- Interactive Slicers
- Dynamic Charts
- Shape Formatting
- Conditional Formatting
- Professional Dashboard Layout

---

## Analysis Workflow

The Excel analysis followed a structured workflow to ensure data quality and analytical consistency.

```mermaid
flowchart TD
A[Raw Dataset] --> B[Data Cleaning]
B --> C[Feature Engineering]
C --> D[Dataset Validation]
D --> E[PivotTable Analysis]
E --> F[Business Insights]
F --> G[Interactive Dashboard]
```

This workflow ensures that every visualization and KPI presented in the dashboard is supported by validated data and reproducible analytical processes.

---

# 4. Workforce Overview

## Workforce Summary

The organization consists of **1,470 employees**, including **1,233 active employees** and **237 employees who have left the organization**, resulting in an overall **employee attrition rate of 16.12%**.

The workforce has:

| KPI | Value |
|-----|------:|
| Total Employees | 1,470 |
| Active Employees | 1,233 |
| Employees Left | 237 |
| Attrition Rate | 16.12% |
| Average Age | 36.9 Years |
| Average Monthly Income | 6,503 |
| Average Years at Company | 7 Years |
| Average Job Satisfaction | 2.73 / 4 |

These KPIs provide a high-level overview of workforce composition and serve as the foundation for the detailed analyses presented in subsequent sections.

---

## Workforce Summary

The organization's workforce demonstrates a balanced mix of experienced and early-career professionals while maintaining a moderate overall employee attrition rate.

Although overall employee performance remains consistently high, the attrition analysis suggests that workforce retention is influenced more by organizational and workplace factors than by employee performance alone.

The workforce overview establishes the baseline for analyzing demographic characteristics, organizational structure, employee satisfaction, compensation, and attrition trends.

---

# 5. Demographic Analysis

## Workforce Demographics

Understanding workforce demographics helps Human Resource teams evaluate employee diversity, workforce maturity, talent distribution, and future workforce planning.

This section examines employee distribution across gender, age groups, education levels, and marital status to identify key demographic trends within the organization.

---

## Gender Distribution

The organization employs a total of **1,470 employees**, consisting of:

| Gender | Employee Count | Percentage |
|--------|---------------:|-----------:|
| Male | 882 | 60% |
| Female | 588 | 40% |

The workforce is predominantly male, with male employees representing approximately **60%** of the total workforce.

Although female employees account for a smaller proportion, the overall gender distribution indicates a reasonably balanced workforce that supports diversity across the organization.

---

## Age Group Distribution

Employees were segmented into five age categories to better understand workforce maturity and career progression.

| Age Group | Employee Count |
|-----------|---------------:|
| Young Adult | 123 |
| Early Career | 606 |
| Mid Career | 468 |
| Experienced | 226 |
| Senior | 47 |

The **Early Career** segment represents the largest portion of the workforce, followed by **Mid Career** employees.

Only a small percentage of employees belong to the Senior age category, indicating that the organization primarily consists of early- and mid-career professionals.

This workforce composition provides opportunities for long-term employee development while emphasizing the importance of effective career progression strategies.

---

## Education Level Distribution

Employee education levels were analyzed to understand the academic profile of the workforce.

| Education Level | Employee Count |
|-----------------|---------------:|
| Bachelor | 572 |
| Master | 398 |
| College | 282 |
| Below College | 170 |
| Doctor | 48 |

Bachelor's degree holders represent the largest educational segment, followed by employees with Master's degrees.

The education profile indicates that the organization primarily recruits employees with undergraduate and postgraduate qualifications, supporting knowledge-intensive and technical business operations.

---

## Marital Status Distribution

Employee marital status provides additional demographic context that may influence workforce planning and employee engagement initiatives.

| Marital Status | Employee Count |
|----------------|---------------:|
| Married | 673 |
| Single | 470 |
| Divorced | 327 |

Married employees represent the largest employee group, followed by single and divorced employees.

Although marital status is not a direct performance indicator, understanding employee demographics can assist Human Resource teams in designing employee engagement and well-being programs.

---

## Section Summary

The demographic analysis reveals a workforce that is relatively young, academically qualified, and moderately diverse. The concentration of employees within the Early Career and Mid Career stages suggests significant opportunities for employee development, leadership cultivation, and long-term workforce planning.

---

# 6. Key Demographic Insights

The demographic analysis highlights several important workforce characteristics:

- Male employees represent approximately **60%** of the workforce, while female employees account for **40%**.
- Early Career employees form the largest workforce segment, indicating a relatively young employee population.
- Bachelor's degree holders represent the largest educational group, followed by employees with Master's degrees.
- Married employees constitute the largest marital status category.
- The relatively small Senior employee population presents opportunities for succession planning and leadership development.
- The organization's demographic profile supports long-term workforce growth through investment in employee development and career progression initiatives.

---

# 7. Organizational Analysis

## Organizational Structure

Organizational analysis evaluates how employees are distributed across departments, job roles, and job levels.

Understanding workforce allocation enables management to assess operational priorities, resource distribution, organizational hierarchy, and potential workforce risks.

---

## Department Distribution

| Department | Employee Count | Percentage |
|------------|---------------:|-----------:|
| Research & Development | 961 | 65.37% |
| Sales | 446 | 30.34% |
| Human Resources | 63 | 4.29% |

Research & Development represents the largest department, employing nearly two-thirds of the organization's workforce.

The Sales department serves as the second-largest business function, while Human Resources maintains a comparatively small workforce consistent with its administrative responsibilities.

The department distribution reflects an organization that prioritizes product development, innovation, and customer acquisition.

---

## Job Role Distribution

Employee distribution across job roles highlights the organization's operational focus.

| Job Role | Employee Count |
|----------|---------------:|
| Sales Executive | 326 |
| Research Scientist | 292 |
| Laboratory Technician | 259 |
| Manufacturing Director | 145 |
| Healthcare Representative | 131 |
| Manager | 102 |
| Sales Representative | 83 |
| Research Director | 80 |
| Human Resources | 52 |

Sales Executives represent the largest job role within the organization, followed closely by Research Scientists and Laboratory Technicians.

Together, these operational roles account for the majority of employees, indicating that the organization is heavily focused on research, technical operations, and sales activities.

Management and leadership positions represent a comparatively smaller proportion of employees, reflecting a traditional organizational hierarchy.

---

## Job Level Distribution

Employee job levels provide insight into the organization's hierarchical structure.

| Job Level | Employee Count |
|-----------|---------------:|
| Level 1 | 543 |
| Level 2 | 534 |
| Level 3 | 218 |
| Level 4 | 106 |
| Level 5 | 69 |

Most employees belong to **Job Levels 1 and 2**, representing entry-level and early-career positions.

Higher job levels contain progressively fewer employees, illustrating a standard organizational pyramid where operational staff significantly outnumber leadership positions.

This distribution supports efficient workforce management while providing opportunities for career advancement.

---

## Section Summary

The organizational structure demonstrates a balanced hierarchy with a strong operational workforce supported by a smaller leadership team. The concentration of employees within Research & Development and Sales reflects the organization's strategic emphasis on innovation, product development, and revenue generation.

---

# 8. Key Organizational Insights

The organizational analysis identifies several important business observations:

- Research & Development is the organization's largest department, employing approximately **65%** of the workforce.
- Sales represents the second-largest department, highlighting the organization's focus on business growth and customer engagement.
- Human Resources maintains a lean workforce appropriate for its administrative function.
- Sales Executives, Research Scientists, and Laboratory Technicians form the organization's largest operational workforce.
- The workforce follows a traditional organizational hierarchy, with most employees concentrated within Job Levels 1 and 2.
- The current organizational structure supports operational efficiency while providing a clear pathway for employee progression into leadership roles.

---

# 9. Compensation, Satisfaction & Performance Analysis

## Workforce Well-Being and Performance

Employee compensation, workplace satisfaction, and performance are fundamental indicators of organizational health. Together, these metrics provide valuable insight into employee engagement, motivation, productivity, and long-term retention.

This section evaluates compensation patterns, employee satisfaction, work-life balance, and performance ratings to better understand the overall workforce environment.

---

## Average Monthly Income by Department

Compensation analysis evaluates salary distribution across departments to understand differences in workforce investment and organizational priorities.

The analysis indicates that **Research & Development** employees receive the highest average monthly income, followed by **Sales** and **Human Resources**.

This variation is expected because Research & Development positions generally require specialized technical expertise, higher educational qualifications, and greater professional experience.

The overall compensation structure appears consistent with the organization's operational focus and hierarchical workforce model.

### Business Interpretation

The salary distribution suggests that compensation is aligned with departmental responsibilities and technical skill requirements.

Although competitive compensation contributes to employee satisfaction, salary alone does not fully explain employee retention, highlighting the importance of workplace culture, career development, and work-life balance.

---

## Job Satisfaction Analysis

Employee Job Satisfaction measures how employees perceive their daily work, responsibilities, and overall job experience.

The workforce reports an **average Job Satisfaction score of 2.73 out of 4**, indicating a moderate level of overall satisfaction.

While the organization maintains a generally satisfied workforce, the results suggest opportunities to improve employee engagement through career development, recognition programs, leadership support, and professional growth initiatives.

### Business Interpretation

Moderate satisfaction levels indicate that employees are generally engaged; however, increasing job satisfaction could positively influence employee retention, organizational commitment, and overall productivity.

---

## Environment Satisfaction Analysis

Environment Satisfaction evaluates employees' perception of their physical workplace, organizational culture, leadership support, and working conditions.

The analysis indicates that the majority of employees report moderate to high satisfaction with their working environment.

A positive workplace environment contributes to improved employee engagement, collaboration, and long-term organizational commitment.

### Business Interpretation

Maintaining a supportive workplace culture should remain a strategic priority, as organizational environment is closely associated with employee morale and retention.

---

## Work-Life Balance Analysis

Work-Life Balance reflects employees' ability to manage professional responsibilities while maintaining personal well-being.

The majority of employees report positive work-life balance ratings.

However, the overtime analysis demonstrates that employees who regularly work overtime experience significantly higher attrition rates, suggesting that excessive workload may negatively influence employee retention.

### Business Interpretation

Maintaining healthy workloads and encouraging work-life balance initiatives can improve employee well-being while reducing the likelihood of employee burnout and voluntary turnover.

---

## Performance Rating Analysis

Performance Ratings measure employee performance against organizational expectations.

The analysis shows that the majority of employees achieve either **Excellent** or **Outstanding** performance ratings.

This indicates that the workforce is generally productive and capable of meeting organizational objectives.

### Business Interpretation

Since employee performance remains consistently high while attrition persists, workforce turnover is more likely influenced by organizational factors than by individual performance.

Consequently, improving employee experience may have a greater impact on retention than focusing solely on performance management.

---

## Section Summary

The compensation and satisfaction analysis demonstrates that the organization maintains a capable and productive workforce supported by competitive compensation and generally positive workplace conditions.

However, moderate job satisfaction and evidence of overtime-related attrition indicate opportunities to strengthen employee engagement and improve long-term retention.

---

# 10. Attrition Analysis

## Employee Attrition Overview

Employee attrition represents one of the most critical Human Resource metrics because it directly affects recruitment costs, workforce stability, organizational productivity, and business continuity.

The organization recorded **237 employee departures**, resulting in an overall **attrition rate of 16.12%**.

Understanding where employee turnover occurs and why is essential for developing effective retention strategies.

---

## Attrition by Department

| Department | Active Employees | Employees Left |
|------------|----------------:|---------------:|
| Research & Development | 828 | 133 |
| Sales | 354 | 92 |
| Human Resources | 51 | 12 |

Research & Development recorded the highest number of employee departures.

However, this department also employs the largest workforce, making higher absolute turnover expected.

The Sales department also experienced significant employee turnover relative to its workforce size, indicating potential retention challenges.

Human Resources recorded comparatively fewer employee departures due to its smaller workforce.

### Business Interpretation

Although employee turnover exists across all departments, Research & Development and Sales should remain the primary focus of retention initiatives because of their strategic importance to business operations.

---

## Attrition by Job Role

The analysis identifies the following job roles with the highest employee turnover:

| Job Role | Employees Left |
|----------|---------------:|
| Laboratory Technician | 62 |
| Sales Executive | 57 |
| Research Scientist | 47 |
| Sales Representative | 33 |
| Human Resources | 12 |
| Manufacturing Director | 10 |
| Healthcare Representative | 9 |
| Manager | 5 |
| Research Director | 2 |

Operational and customer-facing positions account for the majority of employee departures.

Laboratory Technicians and Sales Executives experience the highest employee turnover, followed by Research Scientists.

### Business Interpretation

These roles represent critical operational functions.

High turnover within these positions may increase recruitment costs, reduce operational efficiency, and negatively impact organizational productivity.

---

## Overtime and Employee Attrition

The relationship between overtime and employee attrition reveals one of the strongest findings in this analysis.

| Overtime Status | Attrition Rate |
|-----------------|---------------:|
| No | 10.44% |
| Yes | 30.53% |

Employees working overtime experience an attrition rate nearly **three times higher** than employees who do not work overtime.

This finding suggests that excessive workload and work-life imbalance are significant contributors to employee turnover.

### Business Interpretation

Overtime should be continuously monitored as a strategic workforce metric.

Reducing excessive overtime may significantly improve employee well-being while lowering voluntary employee turnover.

---

## Attrition by Employee Tenure

The analysis indicates that employee attrition is concentrated among individuals with fewer years of service.

Employees classified within the **Early Tenure** and **Established** groups account for the majority of employee departures.

Conversely, employees with longer organizational tenure demonstrate substantially lower turnover.

### Business Interpretation

The findings suggest that employee retention efforts should focus primarily on the first several years of employment through structured onboarding, mentoring, career development, and employee engagement initiatives.

---

## Section Summary

The attrition analysis indicates that employee turnover is influenced more by organizational and workplace conditions than by employee performance.

Departments with large operational workforces, customer-facing roles, excessive overtime, and early-tenure employees represent the organization's highest retention priorities.

Addressing these factors can significantly improve workforce stability while reducing recruitment costs and improving long-term organizational performance.

---

# 11. Business Recommendations

## Strategic Recommendations

Based on the findings from the workforce, organizational, compensation, satisfaction, and attrition analyses, the following recommendations are proposed to strengthen employee retention, improve workforce planning, and support long-term organizational performance.

---

## Priority 1 - Strengthen Employee Retention

Employee attrition should remain a strategic Human Resource priority.

Recommendations include:

- Develop targeted retention programs for high-attrition departments.
- Conduct periodic stay interviews to identify employee concerns before resignation.
- Improve employee engagement through recognition and career development initiatives.
- Monitor employee turnover trends using the interactive HR dashboard.

**Expected Outcome**

- Reduced voluntary employee turnover
- Improved workforce stability
- Lower recruitment and onboarding costs

---

## Priority 2 - Improve Work-Life Balance

The overtime analysis revealed that employees working overtime experience significantly higher attrition.

Recommendations include:

- Reduce excessive overtime wherever operationally feasible.
- Balance workloads across departments.
- Encourage managers to monitor employee workload regularly.
- Promote flexible work practices where appropriate.

**Expected Outcome**

- Reduced employee burnout
- Improved employee well-being
- Higher employee retention

---

## Priority 3 - Support Early-Career Employees

Employee turnover is concentrated among employees with fewer years of organizational experience.

Recommendations include:

- Strengthen onboarding programs.
- Implement structured mentoring initiatives.
- Create clear career progression pathways.
- Increase employee feedback during the first years of employment.

**Expected Outcome**

- Improved early-career retention
- Higher employee engagement
- Faster employee development

---

## Priority 4 - Enhance Employee Engagement

Although overall satisfaction is moderate, additional improvements can strengthen organizational commitment.

Recommendations include:

- Conduct regular employee satisfaction surveys.
- Expand employee recognition programs.
- Increase learning and development opportunities.
- Encourage continuous manager feedback.

**Expected Outcome**

- Improved job satisfaction
- Higher employee motivation
- Increased organizational commitment

---

## Priority 5 - Continuous HR Monitoring

The interactive dashboard should become part of regular HR reporting.

Recommendations include:

- Review workforce KPIs monthly.
- Monitor attrition trends by department and job role.
- Track overtime patterns continuously.
- Use dashboard insights to support workforce planning and management decisions.

**Expected Outcome**

- Faster decision-making
- Data-driven HR strategies
- Continuous performance monitoring

---

# 12. Conclusion

## Project Summary

This project demonstrates a complete end-to-end Human Resource Analytics workflow using **Microsoft Excel**, beginning with raw employee data and progressing through data cleaning, feature engineering, exploratory analysis, interactive reporting, and executive dashboard development.

The project successfully transformed operational HR data into meaningful business insights using a structured analytical process.

Throughout the project, Microsoft Excel was used to:

- Clean and validate employee data.
- Create business-ready analytical features.
- Develop PivotTable-based workforce analysis.
- Build dynamic KPI calculations.
- Design interactive PivotCharts.
- Develop an executive HR Analytics Dashboard.
- Generate business recommendations based on analytical findings.

The analysis identified several important workforce characteristics:

- Research & Development represents the organization's largest department.
- Early Career employees form the largest workforce segment.
- The overall employee attrition rate is **16.12%**.
- Laboratory Technicians and Sales Executives experience the highest employee turnover.
- Employees working overtime demonstrate substantially higher attrition than employees who do not work overtime.
- Employee performance remains consistently high, indicating that organizational factors have a greater influence on employee retention than individual performance.

Overall, the project demonstrates how Microsoft Excel can be effectively used as a Business Intelligence and Data Analytics platform to transform raw HR data into actionable business insights that support workforce planning, employee engagement, retention strategies, and executive decision-making.

---

# End of Document

**Document Status:** Final

**Project:** HR Analytics Dashboard

**Prepared Using:** Microsoft Excel

**Version:** v1.0.0

**Last Updated:** August 2026