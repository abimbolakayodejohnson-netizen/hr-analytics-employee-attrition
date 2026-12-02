# HR Analytics and Employee Attrition

## Project Overview

This project uses Microsoft Excel to explore a small employee dataset
and present key human-resources measures in a dashboard. The analysis
focuses on employee headcount, retention, departures, salary categories,
and department-level salary patterns.

The project demonstrates practical spreadsheet skills, including data
preparation, formulas, summary tables, PivotTables, charts, conditional
formatting, and dashboard design.

> **Data note:** This is a small practice dataset of 15 employee
> records. The employment statuses are used for learning and
> demonstration; the findings should not be interpreted as verified
> results from a real organisation.

## Business Questions

-   How many employees are currently marked Active, and how many are
    marked Left?
-   What are the retention and leaver proportions in the dataset?
-   Do departure rates differ across departments?
-   Do departure rates differ across salary categories?
-   How do average monthly salaries compare across departments?

## Tools and Excel Skills

-   Microsoft Excel
-   Excel formulas, including `COUNTIF`, `COUNTIFS`, and `ROWS`
-   Conditional calculations and percentage formatting
-   Summary tables and PivotTables
-   Charts and dashboard layout
-   Currency and percentage number formatting

Additional functions and techniques were practised during the lessons,
including logical functions, text-cleaning functions, conditional
aggregation, date calculations, absolute references, and conditional
formatting.

## Key Findings

### Workforce Summary

  Measure                    Result
  ------------------------ --------
  Total employee records         15
  Active employees               12
  Employees marked Left           3
  Retention proportion       80.00%
  Leaver proportion          20.00%

### Department Departure Analysis

  -----------------------------------------------------------------------
  Department     Employees who left         Department     Departure rate
                                             headcount 
  -------------- ------------------ ------------------ ------------------
  Finance                         1                  3             33.33%

  HR                              0                  3              0.00%

  IT                              1                  3             33.33%

  Marketing                       1                  3             33.33%

  Operations                      0                  3              0.00%
  -----------------------------------------------------------------------

Finance, IT, and Marketing each have a departure rate of 33.33% in this
dataset. HR and Operations each have a departure rate of 0.00%.

### Salary Category Departure Analysis

  -----------------------------------------------------------------------
  Salary         Employees who left Category headcount     Departure rate
  category                                             
  -------------- ------------------ ------------------ ------------------
  Low                             0                  4              0.00%

  Medium                          2                  6             33.33%

  High                            1                  5             20.00%
  -----------------------------------------------------------------------

The Medium salary category has the highest observed departure rate at
33.33%. This is a descriptive pattern in the practice dataset and does
not establish that salary category caused employees to leave.

### Average Monthly Salary by Department

  Department     Average monthly salary
  ------------ ------------------------
  Finance                   ₦333,333.33
  HR                        ₦270,000.00
  IT                        ₦473,333.33
  Marketing                 ₦296,666.67
  Operations                ₦400,000.00

IT has the highest average monthly salary in the dataset, while HR has
the lowest.

## Business Insights and Recommendations

The dataset shows relatively higher departure rates in Finance, IT, and
Marketing, while the Medium salary category has the highest departure
rate among the three salary groups.

Management should investigate factors that may contribute to these
patterns, including:

-   Competitiveness of salary packages and benefits
-   Employee workload and work-life balance
-   Career development and promotion opportunities
-   Job satisfaction and employee engagement
-   Management practices and workplace conditions

The organisation should use evidence from a larger, more comprehensive
employee dataset before deciding on retention interventions. The
observed patterns alone do not establish the causes of employee
departures.

## Dashboard Preview

The dashboard screenshot is saved in the `dashboard` folder.

![HR Analytics and Employee Attrition
Dashboard](dashboard/HR_Analytics_Dashboard.png)

## Project Structure

``` text
HR-Analytics-Employee-Attrition/
│
├── workbook/
│   └── HR_Analytics_Practice.xlsx
│
├── dashboard/
│   └── HR_Analytics_Dashboard.png
│
├── documentation/
│   └── Excel_Formula_Log.docx
│
└── README.md
```

## Limitations

1.  **Small sample size:** The analysis contains only 15 employee
    records and is not representative of a larger workforce.
2.  **Limited variables:** The dataset does not include employee
    satisfaction, workload, management feedback, career progression, or
    recorded reasons for leaving.
3.  **No defined observation period:** The dataset does not establish a
    clear reporting period. Therefore, the 20.00% leaver proportion
    should not be presented as an annual attrition rate.
4.  **Practice data:** The employee records and statuses are used for
    training and demonstration and are not verified historical company
    records.
5.  **No causal conclusion:** Differences in departure rates across
    departments or salary categories do not prove that department or
    salary caused an employee to leave.

## Conclusion

This project demonstrates how Excel can be used to organise employee
information, calculate workforce indicators, compare groups, and
communicate findings through a dashboard. The analysis identifies
patterns worth investigating while recognising the limits of a small
practice dataset.

------------------------------------------------------------------------

*Prepared as an Excel data analytics portfolio project.*
