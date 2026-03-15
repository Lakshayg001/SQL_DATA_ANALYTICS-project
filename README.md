# Comprehensive SQL Data Analytics Portfolio Project

## 📌 Project Overview
A comprehensive suite of SQL scripts developed for exploratory data analysis (EDA), advanced analytics, and business reporting. The queries in this project aim to extract meaningful insights from raw datasets, transforming them into structured, actionable intelligence. It covers a wide range of analytical themes, making it robust for business intelligence operations.

This analytical workflow is segmented into logical steps—from initial database setup and dimension exploration to complex cumulative, ranked, and segmented performance metrics.

## 🎯 Key Analytical Themes Covered
- **Database & Dimension Exploration**: Validating structures, understanding schemas, and mapping out the data dictionary.
- **Measures & Magnitude Analysis**: Aggregating key volume metrics, assessing data distribution, and understanding the significance of the datasets.
- **Change Over Time & Date Range Exploration**: Time-series analytics comparing historical trends, calculating Year-over-Year (YoY) and Month-over-Month (MoM) variances.
- **Cumulative Analysis**: Running totals and cumulative aggregations to see progressive growth trends.
- **Ranking & Segmentation**: Segmenting customers and products, evaluating the "top N" performers, categorizing groups (e.g., ABC analysis, cohorts).
- **Part-to-Whole & Performance Analysis**: Percentage contribution of elements to the total, calculating profit margins, cost analysis, and goal tracking.

## 📂 Project Structure

- **`datasets/`**: Includes historical data, CSVs of dimensions and fact tables, and Database backups (`.bak`).
- **`scripts/`**: The core SQL logic, numbered intentionally to reflect a standard analytical pipeline workflow:
  - `00_init_database.sql`: Initial DB provisioning and structure.
  - `01_database_exploration.sql` - `04_measures_exploration.sql`: Data health checks and fundamental EDA.
  - `05_magnitude_analysis.sql` - `07_change_over_time_analysis.sql`: Deep-dive quantitative metrics and trends over time.
  - `08_cumulative_analysis.sql` - `11_part_to_whole_analysis.sql`: Window functions, percentiles, cumulative sums, and logical categorizations.
  - `12_report_customers.sql` & `13_report_products.sql`: Final materialized views / comprehensive reports ready for BI dashboards.

## 🛠️ Tools & Technologies
- **SQL Dialect**: T-SQL / Standard SQL (can be adapted to PostgreSQL, MySQL, etc.)
- **Techniques**: Window Functions (ROW_NUMBER(), RANK(), SUM() OVER), CTEs (Common Table Expressions), Subqueries, Aggregate Functions, CASE statements, Date Functions.

## 🚀 How to Run the Project
1. **Initialize the Database**: Run `scripts/00_init_database.sql` to reconstruct the foundational schema.
2. **Import Data**: Ensure the data from the `datasets/` folder is loaded into your database engine.
3. **Execute Analytics**: Walk through the serialized scripts from `01` to `11` to replicate the sequential data discovery and analytical steps.
4. **Generate Reports**: Run `12_report_customers.sql` and `13_report_products.sql` to generate the final analytical outputs that summarize customer and product success metrics.

## 📬 Contact and Follow-up
Feel free to examine the source code, open issues for suggestions, or reach out to me directly regarding the insights discovered in this project.
