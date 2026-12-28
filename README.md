# HR Attrition Analysis | Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Data%20Visualization-yellow?logo=powerbi)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Project Overview

This project focuses on analyzing employee attrition using Microsoft Power BI. The goal is to transform HR data into meaningful insights that help organizations understand employee turnover, identify potential retention challenges, and support data-driven HR decisions.

The project includes an interactive HR Analytics Dashboard featuring employee demographics, attrition trends, salary analysis, job roles, departments, and manager-level comparisons.

## Project Objectives

- Analyze employee attrition and calculate the overall attrition rate.
- Understand how age, education, gender, and salary relate to employee attrition.
- Identify job roles and departments with higher employee turnover.
- Explore the relationship between salary hikes and attrition.
- Compare attrition rates across different managers.
- Build an interactive dashboard to support HR decision-making.

## Tools & Technologies

| Tool                       | Usage                                   |
| -------------------------- | --------------------------------------- |
| Microsoft Power BI         | Dashboard development and visualization |
| DAX                        | Calculated measures and analytical KPIs |
| Power Query                | Data preparation and transformation     |
| Data Modeling              | Organizing data for analysis            |
| Power BI Filters & Slicers | Interactive exploration                 |
| Data Visualization         | Presenting analytical findings          |

## Dashboard Preview
[HR Attrition Analysis Dashboard.png
](https://github.com/IbrahimElsayedShaaban/HR-Attrition-Analysis-PowerBI/blob/45183a96ec4a6e3df3da529aa5597206164ca3fa/HR%20Attrition%20Analysis%20Dashboard.png)
## Key Performance Indicators (KPIs)

The dashboard provides an overview of the organization's HR metrics:

| KPI                      | Value |
| ------------------------ | ----: |
| Total Employees          | 1,470 |
| Employee Attrition       |   237 |
| Attrition Rate           | 16.1% |
| Average Age              |    37 |
| Average Salary           |  6.5K |
| Average Years at Company |   7.0 |

## Dashboard Analysis

### 1. Attrition by Education

Analyzes employee attrition across different educational backgrounds:

- Life Sciences
- Medical
- Marketing
- Technical Degree
- Other

### 2. Attrition by Age

Examines attrition across different age groups:

- 18–25
- 26–35
- 36–45
- 46–55
- 55+

### 3. Attrition by Job Role

Compares employee attrition across job roles to identify positions with higher turnover.

### 4. Attrition by Gender

Provides a comparison of male and female employee attrition.

### 5. Attrition by Salary

Analyzes employee attrition across salary ranges to explore possible relationships between compensation and employee retention.

### 6. Attrition by Salary Hike

Explores how employee attrition varies across different salary hike percentages.

### 7. Attrition by Manager

Compares attrition rates across managers to identify differences in employee retention.

## DAX Measures

The project uses DAX to create analytical measures and calculate key HR indicators.

**1. Total Employees**

```dax
Total Employees =
DISTINCTCOUNT(HR_Analytics[EmployeeNumber])
```

**2. Attrition Count**

```dax
Attrition Count =
CALCULATE(
    [Total Employees],
    HR_Analytics[Attrition] = "Yes"
)
```

**3. Attrition Rate**

```dax
Attrition Rate =
DIVIDE(
    [Attrition Count],
    [Total Employees],
    0
)
```

**4. Average Age**

```dax
Average Age =
AVERAGE(HR_Analytics[Age])
```

**5. Average Salary**

```dax
Average Salary =
AVERAGE(HR_Analytics[MonthlyIncome])
```

**6. Average Years at Company**

```dax
Average Years =
AVERAGE(HR_Analytics[YearsAtCompany])
```

_Note: These are representative DAX measures. Table and column names should be adjusted to match the actual dataset and model._

## Data Modeling & Preparation

The project incorporates data preparation and modeling to support accurate calculations and interactive analysis.

The documentation of the final model should include:

- Data structure and table relationships.
- Data types and column preparation.
- Handling missing or inconsistent values, where applicable.
- Calculated columns and measures.
- Filter context and relationship behavior.

## Interactive Features

- Job Level filtering.
- Department filtering.
- Dynamic KPI calculations.
- Interactive charts and visual comparisons.
- Cross-filtering between dashboard visuals.

## Key Business Insights

The dashboard helps HR teams investigate questions such as:

- Which age groups experience the highest attrition?
- Which job roles have the highest employee turnover?
- Does salary level appear to influence employee attrition?
- How does attrition differ between male and female employees?
- Are some managers associated with higher attrition rates?
- Is there a relationship between salary increases and employee retention?

## Business Value

This dashboard provides HR teams with a centralized analytical view of employee attrition. It helps identify workforce patterns, monitor retention indicators, and explore areas that may require further investigation.

## Project Structure

```text
HR-Attrition-Analysis/
│
├── Dashboard/
│   └── HR_Attrition_Dashboard.pbix
│
├── Dataset/
│   └── HR_Analytics.csv
│
├── images/
│   └── hr-attrition-dashboard.png
│
└── README.md
```

## Conclusion

This project demonstrates the application of Business Intelligence techniques to HR analytics, combining data preparation, data modeling, DAX calculations, and interactive visualizations to transform raw employee data into actionable business insights.

---

**Developed using Microsoft Power BI | DAX | Business Intelligence | HR Analytics**
