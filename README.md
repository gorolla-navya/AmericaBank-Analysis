# AmericaBank – Banking Customer Analysis Dashboard

## Project Overview

The AmericaBank Analysis Dashboard is a data analytics project developed using Microsoft Power BI. The project focuses on analyzing banking customer information, account balances, customer demographics, and job classifications through interactive visualizations.

The dashboard helps users explore customer-related information and understand different patterns in the banking dataset.

## Project Objectives

- Analyze banking customer information.
- Calculate the total number of customers.
- Understand the total customer balance.
- Analyze customer distribution by state.
- Compare customers based on gender.
- Explore customer distribution by job classification.
- Identify the top 10 names by total balance.
- Provide interactive filtering for better data exploration.

## Tools & Technologies Used

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Cleaning
- Data Transformation
- Data Visualization

## Dataset Overview

The dataset contains 3,994 customer records and 16 columns.

Important fields include:

- Customer ID
- Full Name
- Gender
- Age
- State
- Job Classification
- Date Joined
- Balance
- Marital Status
- Education
- Housing Loan
- Other Loan
- Contact
- Previous Campaign Outcome
- Loan Default

## Data Cleaning and Transformation

Data preparation was performed using Power Query.

The following transformations were applied:

- Converted Balance into Decimal Number format.
- Changed Date Joined into Date format.
- Cleaned the Full Name column.
- Created a new column named StateCountry by combining State with ", USA".
- Applied the transformations using Close & Apply.

## DAX Measures

### 1. Total Customers

```dax
Total Customers = DISTINCTCOUNT(AmericaBank[Customer ID])
```

This measure calculates the unique number of customers.

**Result:** 3,994 customers.

### 2. Total Balance

```dax
Total Balance = SUM(AmericaBank[Balance])
```

This measure calculates the total balance of all customers.

**Result:** Approximately $236.93 Million.

## Dashboard Features

The dashboard includes:

- KPI Card – Total Customers.
- KPI Card – Total Balance.
- USA Shape Map – Customers by State.
- Clustered Bar Chart – Top 10 Names by Balance.
- Pie Chart – Customers by Gender.
- Donut Chart – Customers by Job Classification.

### Interactive Slicers

The dashboard provides three slicers:

- State
- Gender
- Job Classification

These slicers allow users to filter and explore customer information interactively.

## Key Insights

- Total customer records: 3,994.
- Male customers: 2,152.
- Female customers: 1,842.
- Total recorded customer balance: $236.93 Million.
- Customers are distributed across different US states.
- Customer information can be explored by gender and job classification.

## Conclusion

This project provided practical experience in data cleaning, data transformation, DAX calculations, and interactive dashboard development using Microsoft Power BI.

The dashboard presents banking customer information in an organized and visual format, making it easier to explore customer demographics and account balances.

## Author

**Navya Gorolla**

B.Tech – Data Science

Aspiring Data Analyst

**Skills:** Power BI | Excel | SQL | Python | Data Analytics
