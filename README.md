# 📊 HR Analytics – Employee Attrition Analysis

**An end-to-end HR Analytics project using MySQL, Power BI, DAX and Power Query to explore employee attrition patterns and identify potential employee retention challenges.**

---

## 📌 Project Overview

Employee attrition can create challenges for organizations, including increased recruitment costs, workload pressure on existing employees and disruption to business operations.

This project analyzes HR workforce data to identify employee segments and workplace factors associated with higher attrition. The goal is to provide HR teams with meaningful insights that can support data-driven retention strategies.

## 🎯 Business Objectives

The analysis focuses on answering the following business questions:

- Which departments and job roles have higher employee attrition?
- Are employees with shorter company tenure more likely to leave?
- How is overtime associated with employee attrition?
- How do job satisfaction and work-life balance relate to attrition?
- Which employee groups may require further retention investigation?

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power BI** | Interactive dashboard development and data visualization |
| **MySQL** | Data analysis, aggregations, CTEs, subqueries and views |
| **DAX** | Measures, calculated columns and KPI calculations |
| **Power Query** | Data cleaning and transformation |
| **Excel** | Initial data inspection |

## 🔄 Project Workflow

1. **Data Understanding:** Explored the HR dataset and reviewed its structure.
2. **Data Cleaning:** Checked data types, missing values, duplicates and data quality using Power Query.
3. **SQL Analysis:** Performed exploratory analysis using MySQL to examine attrition across different employee segments.
4. **SQL Views:** Created reusable views for department, job role, demographic, workplace, salary and tenure analysis.
5. **DAX Calculations:** Developed measures and calculated columns for workforce KPIs and attrition metrics.
6. **Dashboard Development:** Built an interactive two-page Power BI dashboard.
7. **Business Insights:** Interpreted the findings and identified areas for further HR investigation.

## 📊 Power BI Dashboard

### Page 1 – Attrition Overview

Provides a high-level overview of workforce KPIs, including total employees, active employees, employees who left and overall attrition rate.

![Attrition Overview](Screenshot-%20Attrition%20Overview.png)

### Page 2 – Employee Attrition Drivers

Explores employee attrition across job roles, departments, demographics, income groups, job satisfaction, tenure and workplace factors.

![Employee Attrition Drivers](Screenshot-Employee%20Attrition%20Drivers.png)

## 🔍 Key Findings

| Area | Key Finding |
|---|---|
| **Overall Attrition** | Overall employee attrition rate is 16.12%. |
| **Overtime** | Employees working overtime have a 30.53% attrition rate, compared with 10.44% for employees not working overtime. |
| **Early Tenure** | Employees with 0–2 years of company tenure have a 29.82% attrition rate. |
| **Job Role** | Sales Representatives have the highest job-role attrition rate at 39.76%. |
| **Job Satisfaction** | Employees with a job satisfaction score of 1 have a 22.84% attrition rate. |

## 💡 Business Recommendations

Based on the analysis, HR could investigate the following areas:

- **Workload Management:** Review overtime patterns and workload distribution to identify potential employee well-being concerns.
- **Employee Onboarding:** Evaluate onboarding experiences, training and support for employees in their first two years.
- **Role-Based Retention:** Investigate retention challenges within job roles with higher attrition rates, particularly Sales Representatives.
- **Employee Satisfaction:** Gather feedback from employees reporting lower job satisfaction to identify opportunities for improvement.

*Note: These findings highlight associations, not proven causes of employee attrition. Further investigation would be required before drawing causal conclusions.*

## 📂 Dataset

**IBM HR Analytics Employee Attrition & Performance Dataset**

The dataset contains employee-level HR information used to explore workforce trends and attrition patterns.

## 👩‍💻 Skills Demonstrated

- SQL querying and data analysis
- Data cleaning and transformation
- MySQL views and aggregations
- DAX measures and calculated columns
- Power BI dashboard development
- Exploratory data analysis
- Business insight generation
- Data storytelling and recommendations

---

**Project Focus:** Turning HR data into actionable workforce insights.
