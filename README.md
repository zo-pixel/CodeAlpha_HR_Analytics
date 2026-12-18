# CodeAlpha_HR_Analytics
Power BI HR Analytics Dashboard, CodeAlpha Internship.
# CodeAlpha HR Analytics Dashboard

An interactive Power BI report built for the **CodeAlpha Power BI Internship (Task 2: Human Resources Analytics)**. It tracks employee turnover, satisfaction, performance and recruitment, and forecasts hiring for the next 12 months.

## Objective
Help HR make data-driven decisions by analyzing workforce data, finding why employees leave, and predicting future hiring needs.

## Tools Used
- Power BI Desktop
- Power Query (data cleaning)
- DAX (measures and calculated columns)

## Dataset
- `HR_Employee_Data.csv`: 1,000 employees (department, job role, gender, age, income, satisfaction, performance, tenure, attrition)
- `Monthly_Hires.csv`: monthly hiring data from 2019 to 2026

## Report Pages

### 1. Overview
- KPI cards: Total Employees, Attrition Count, Turnover Rate, Avg Satisfaction
- Charts: Attrition Count by Department, Avg Satisfaction by Job Role
- Slicers: Department, Gender, Age

### 2. Satisfaction and Performance
- Scatter chart: average income vs average performance by department
- Column chart: employees by years at company
- Table: satisfaction, performance and turnover rate by department

### 3. Recruitment and Forecast
- Line chart of monthly hires with a 12-month forecast (95% confidence interval)
- Cards: Total Hires and Turnover Rate

## DAX Measures
See `HR_DAX_Measures.txt` for all measures (Total Employees, Attrition Count, Turnover Rate, Avg Satisfaction, Avg Performance, Total Hires).

## Key Insights
- Overall turnover rate is **15.30%** (153 of 1,000 employees), and average satisfaction is **2.82 out of 5**.
- **Finance** has the lowest satisfaction (2.67) and the highest turnover rate (19.61%), so it needs priority attention.
- **HR** has the highest satisfaction (3.01), and **Operations** has the lowest turnover rate (11.17%).
- **Sales** has the highest attrition count.
- Employee tenure is spread fairly evenly across 1 to 7 years, with the most employees at 1 year.
- The 12-month forecast shows hiring staying roughly steady, so HR should plan hiring mainly to replace employees who leave.

## Screenshots
![Overview](Overview.png)
![Satisfaction](Satisfaction.png)
![Recruitment](Recruitment.png)

## Files in this Repository
- `CodeAlpha_HR_Analytics.pbix`: Power BI report
- `HR_Employee_Data.csv`, `Monthly_Hires.csv`: datasets
- `HR_DAX_Measures.txt`: DAX formulas
- Screenshots of each report page

## Author
ZOHA MOHAMMED RAFI MULLA
Built during the CodeAlpha Power BI Internship
