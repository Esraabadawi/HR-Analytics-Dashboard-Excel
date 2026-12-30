# HR Analytics & Employee Retention Dashboard

## Project Overview
An end-to-end HR Analytics Dashboard built entirely in Microsoft Excel. This project analyzes employee attrition, performance, operational metrics (absenteeism & overtime), and salary distribution to uncover actionable insights regarding employee attrition and retention strategies.

## Tech Stack & Skills Demonstrated
* **Data Extraction & Cleaning:** Power Query (ETL processes, conditional columns, handling missing values).
* **Data Modeling:** Power Pivot & Star Schema design (connecting HRfact and dimension tables : ** `DepDim`, `JobDim`, `EmployeeDim`, `DateDim`).
* **Calculations:** DAX for creating robust measures (e.g., Total Payroll, Average Salary, Attrition Rate).
* **Data Visualization:** Interactive Excel Pivot Charts, Slicers, and UI/UX focused dashboard design.

## Key Business Questions Answered
* **Demographics:** What is the overall attrition rate and how is the workforce distributed?
* **Performance:** How does training cost and overtime impact employee performance scores?
* **Operations:** Which departments record the highest absence days and overtime hours?
* **Compensation:** What is the total payroll budget, and is there a salary gap between active and exited employees?

## Dashboard Previews
### 1. Home / Objectives Page
![Home Page](ScreenShots/Home.png)

### 2. General Overview & Demographics
![Overview](ScreenShots/Overview.png)

### 3. Performance & Training Analysis
![Performance](ScreenShots/Performance.png)

### 4. Operations Analysis
![Operations](ScreenShots/Operations.png)

### 4. Salary Distribution & Payroll
![Salary](ScreenShots/Salary.png)

## Key Insights
- Attrition is highest in Operations (31%), followed by Sales (24%) and IT (23%).
- Active and Exited employees earn almost the same on average (9,667 vs 9,570 EGP).
- Employees working excessive overtime hours tend to be the most active and retained, contrary to the assumption that overtime causes burnout-driven attrition.
- Exited employees reported higher satisfaction than Active ones in 4 of 6 departments.
-**The IT Department Paradox:** The IT department receives the highest compensation company-wide. However, it reports the lowest job satisfaction and performance scores (3.4), indicating that financial compensation alone does not drive engagement or productivity

# Notes
- The attrition rate is cumulative not annual
- The sample is small, especially within each department

---
*Developed by Esraa - Junior Data Analyst | 2026*
