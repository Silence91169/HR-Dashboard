# HR Analytics Dashboard

An HR analytics project built in Tableau to track employee attrition, workforce composition, age distribution, and job satisfaction patterns from a single dashboard.

Live dashboard: [Tableau Public - HR Analytics Dashboard](https://public.tableau.com/app/profile/shitanshu.singh/viz/HRAnalyticsDashboard_17772861860100/Dashboard1?publish=yes)

## Dashboard Preview

![Overview](./overveiw.png)

## Project Overview

This dashboard is designed to help HR teams and business stakeholders monitor workforce health and identify attrition trends across departments, gender, age groups, education, and job roles.

The workbook uses an Excel data source and a packaged Tableau workbook so the project can be opened locally or explored through Tableau Public.

## Key KPIs

- Employee Count: `1,470`
- Attrition Count: `237`
- Attrition Rate: `16.12%`
- Active Employees: `1,233`
- Average Age: `37`

## Dashboard Views

### 1. Departmental Attrition Analysis

Pie chart showing attrition distribution by department:

- R&D: `133` (`56.12%`)
- Sales: `92` (`38.82%`)
- HR: `12` (`5.06%`)

### 2. Employee Age Demographics

Histogram showing employee distribution by age bins. In the current view, the bin size is set to `3`.

Visible age-bin counts:

- 18: `28`
- 21: `43`
- 24: `91`
- 27: `164`
- 30: `190`
- 33: `213`
- 36: `177`
- 39: `139`
- 42: `111`
- 45: `98`
- 48: `73`
- 51: `56`
- 54: `54`
- 57: `28`
- 60: `5`

### 3. Attrition by Gender

Bar chart showing attrition count by gender:

- Male: `150`
- Female: `87`

### 4. Job Satisfaction Assessment

Heatmap showing employee counts by job role and satisfaction score (`1` to `4`), plus totals.

Grand totals visible in the dashboard:

- Sales Executive: `326`
- Research Scientist: `292`
- Laboratory Technician: `259`
- Manufacturing Director: `145`
- Healthcare Representative: `131`
- Manager: `102`
- Sales Representative: `83`
- Research Director: `80`
- Human Resources: `52`

Column totals:

- Satisfaction 1: `289`
- Satisfaction 2: `280`
- Satisfaction 3: `442`
- Satisfaction 4: `459`
- Grand Total: `1,470`

## Filters and Interactivity

The dashboard includes interactive controls for:

- Education
- Department
- Age bin size parameter

These filters let users slice attrition and workforce metrics for deeper analysis.

## Calculated Metrics Used in Tableau

The workbook defines the main calculations as:

- Attrition Count: `IF [Attrition] = 'Yes' THEN 1 ELSE 0 END`
- Attrition Rate: `SUM([Attrition Count]) / SUM([Employee Count])`
- Active Employees: `SUM([Employee Count]) - SUM([Attrition Count])`
- Age Bins: built from `[Age]` using a configurable bin-size parameter

## Data Source

Primary source file:

- `HR Data.xlsx`

Main dataset fields available in the workbook include:

- Attrition
- Business Travel
- Department
- Education
- Education Field
- Gender
- Job Role
- Marital Status
- Over Time
- Age
- Employee Count
- Employee Number
- Job Satisfaction
- Monthly Income
- Performance Rating
- Total Working Years
- Years At Company
- Years In Current Role
- Years Since Last Promotion
- Years With Curr Manager

## Repository Contents

- `HR Analytics Dashboard.twbx`: Packaged Tableau workbook
- `HR Data.xlsx`: Source dataset
- `overveiw.png`: Dashboard screenshot used in this README

## How to Use

1. Open `HR Analytics Dashboard.twbx` in Tableau Desktop or Tableau Public.
2. Explore the dashboard locally with filters and parameter controls.
3. Use `HR Data.xlsx` if you want to inspect or refresh the underlying source data.
4. Open the published version on Tableau Public for interactive online viewing.

## Tools Used

- Tableau
- Microsoft Excel

## Use Cases

- HR attrition monitoring
- Department-level workforce analysis
- Employee demographic analysis
- Job satisfaction reporting
- Executive HR reporting and dashboarding
