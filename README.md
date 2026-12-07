# ShopSmart Retail Data Warehouse & BI Dashboard

## Project Overview

ShopSmart is an end-to-end retail data warehousing and business intelligence project developed to demonstrate how data can be collected, cleaned, transformed, stored and analysed to support business decision-making.

The project integrates data from 7 source datasets containing over 74,000 records into a centralised retail data warehouse using AWS RDS and PostgreSQL.

The solution includes data profiling, ETL processes, dimensional modelling, SQL analysis and an interactive Power BI dashboard.

## Project Objectives

- Integrate multiple retail datasets into a centralised data warehouse.
- Perform data profiling and identify data quality issues.
- Clean and transform data through ETL processes.
- Design and implement a dimensional data warehouse.
- Develop SQL queries to answer business-related questions.
- Build an interactive Power BI dashboard for business insights.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS RDS | Cloud database hosting |
| PostgreSQL | Relational database management |
| DBeaver | SQL development and database management |
| SQL | Data transformation and analysis |
| Power BI | Data visualisation and dashboard development |

## Project Dataset

The project integrates 7 source datasets with more than 74,000 records.

Data profiling was performed to identify:
- Missing values
- Duplicate records
- Inconsistent data formats
- Data quality issues

## Data Warehouse Design

A star schema was implemented to support analytical reporting.

The warehouse consists of:

- 5 Dimension Tables
- 2 Fact Tables

Surrogate keys and natural keys were applied as part of the dimensional modelling process.

## ETL Process

The ETL process involved:

1. Extracting data from the source datasets.
2. Profiling and assessing data quality.
3. Cleaning and transforming the datasets.
4. Loading the processed data into the PostgreSQL data warehouse.
5. Validating the loaded data.

## SQL Analysis

More than 15 analytical SQL queries were written and validated to answer business-related questions.

The analysis focused on retail business areas including:

- Sales performance
- Product performance
- Store performance
- Customer analysis
- Promotions
- Inventory

## Power BI Dashboard

An interactive two-page Power BI dashboard was developed to present business insights.

The dashboard covers:
- Sales performance
- Product analysis
- Store analysis
- Customer insights
- Promotions
- Inventory

## Data Validation

Validation activities included:

- Row-count reconciliation
- Referential integrity checks
- Financial reconciliation

These checks helped ensure consistency between the source data and the data warehouse.

## Key Project Outcomes

- Integrated 7 source datasets containing 74,000+ records.
- Implemented a cloud-based PostgreSQL data warehouse on AWS RDS.
- Designed a star schema containing 5 dimensions and 2 fact tables.
- Developed and validated more than 15 analytical SQL queries.
- Created an interactive two-page Power BI dashboard.
- Applied data quality and reconciliation techniques.

## Project Structure

The repository is organised into folders covering the different stages of the project:

- Data profiling
- Data cleaning and ETL
- Data warehouse development
- SQL analytical queries
- Data validation
- Power BI dashboard
- Project documentation

## Author

**Sphesihle Gift Lunga**

Junior Data Analyst | Business Intelligence

GitHub: https://github.com/infolungah-create

LinkedIn: https://www.linkedin.com/in/sphesihle-lunga

---

*This project was developed as a practical demonstration of data warehousing, SQL development, cloud database management and business intelligence skills.*
