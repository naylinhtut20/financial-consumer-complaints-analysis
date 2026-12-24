# Financial Consumer Complaints Analysis

## Executive Summary

This project analyzes 62,516 consumer complaints submitted against Bank of America between May 2017 and August 2023.

The analysis identified an overall upward trend in complaint volume, with an 11.34% year-to-date increase in 2023 compared with the same period in 2022. Checking or savings accounts contributed the largest share of this increase.

Although the overall timely response rate was 96.06%, debt collection and credit reporting recorded comparatively high untimely response rates.

An interactive Excel dashboard was developed to help management monitor complaint trends, identify common customer issues, and evaluate response performance.

## Business Objectives

- Identify the most frequently reported customer issues.
- Analyze complaint volume across financial products and geographic locations.
- Evaluate historical complaint trends using YoY and YTD comparisons.
- Assess complaint resolution and timely response performance.
- Identify opportunities for further investigation and service improvement.

## Dataset Overview

- **Company:** Bank of America
- **Source:** CFPB Consumer Complaint Database, provided by Maven Analytics
- **Total records:** 62,516
- **Original columns:** 12
- **Date range:** May 1, 2017 – August 28, 2023
- **Geographic coverage:** 50 U.S. states and the District of Columbia

Dataset: [Financial Consumer Complaints — Maven Analytics](https://mavenanalytics.io/data-playground/financial-consumer-complaints)

## Tools Used

- Microsoft Excel
- Power Query
- Excel formulas
- PivotTables and PivotCharts
- Interactive slicers

## Data Preparation and Validation

The following data quality checks and transformations were performed:

- Checked for duplicate and missing complaint IDs.
- Investigated missing values and their business meaning.
- Identified 1,494 missing timely response statuses, all associated with complaints marked as "In progress."
- Classified missing timely response statuses as "Unknown."
- Converted state abbreviations into full geographic names using a lookup table.
- Created shortened product names to improve dashboard readability.
- Calculated complaint forwarding days and investigated unusual values.
- Created calculated flags for dynamic response performance KPIs.

No negative forwarding periods were identified. Complaints with unusually long forwarding periods were investigated and retained because no clear evidence of invalid records was found.

## Analytical Methodology

The analysis included:

- Complaint volume and percentage distribution
- Year-over-year (YoY) analysis
- Year-to-date (YTD) comparison
- Product contribution to complaint growth
- Complaint issue analysis by product
- Timely and untimely response rate analysis
- Geographic complaint distribution

Timely response rates were calculated using complaints with known response statuses only.

YTD comparisons used January 1 through August 28 for both 2022 and 2023 to ensure equivalent reporting periods.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Complaints | 62,516 |
| Timely Response Rate | 96.06% |
| Untimely Responses | 2,403 |
| Complaints in Progress | 1,494 |
| Complaint Closure Rate | 97.61% |

## Interactive Dashboard

![Financial Consumer Complaints Dashboard](images/financial_consumer_complaints_dashboard.png)

The dashboard includes interactive filters for year, financial product, and state, allowing users to explore complaint trends and response performance across different categories.

## Key Findings

### 1. Complaint Volume Continued to Increase

Following a 10.12% decline in 2019, complaint volume increased continuously through 2022. Although the annual growth rate gradually slowed between 2020 and 2022, total complaint volume continued to increase.

The equivalent-period comparison also revealed an 11.34% increase in 2023 YTD complaints.

### 2. Complaints Were Concentrated in Two Products

Checking or savings accounts and credit or prepaid cards together accounted for 65.60% of all complaints.

This concentration suggests that these product categories deserve particular attention when investigating opportunities to reduce overall complaint volume.

### 3. Checking or Savings Accounts Drove Complaint Growth

Total complaints increased by 930 between the equivalent YTD periods in 2022 and 2023.

Checking or savings accounts recorded an increase of 908 complaints, equivalent to 97.63% of the overall net increase.

### 4. Account Management Was the Most Common Account Issue

Managing an account accounted for 60.89% of checking or savings account complaints.

Account management, account closure, and account opening issues together represented 83.77% of complaints within this product category.

### 5. Response Performance Varied Across Products

Debt collection and credit reporting recorded the highest untimely response rates, at 6.44% and 6.32%, respectively. Both exceeded the overall untimely response rate of 3.94%.

Checking or savings accounts recorded the highest number of untimely responses (867), despite having a comparatively lower untimely response rate of 3.60%.

## Business Recommendations

- Prioritize investigating account management, account closure, and account opening issues to identify opportunities for service improvement.
- Investigate the factors driving complaint growth in checking or savings accounts.
- Prioritize checking or savings accounts when the objective is to reduce the total number of untimely responses.
- Investigate debt collection to improve the weakest response performance.
- Review credit reporting processes because this category recorded both a relatively high untimely response volume and rate.

## Limitations

- Complaint volume does not directly measure service quality because the dataset does not contain customer population or transaction volume by product.
- The actual company response date is unavailable, preventing direct calculation of company response duration.
- Complaint forwarding days measure CFPB forwarding time rather than Bank of America's response time.
- Complaints with unknown timely response status were excluded from response rate calculations.
- The dataset contains incomplete reporting years in 2017 and 2023.
- Complaint closure does not necessarily indicate customer satisfaction.
- Further operational data would be required to establish the underlying causes of the observed patterns.

## Skills Demonstrated

- Data cleaning and validation
- Data quality documentation
- Power Query and lookup tables
- Exploratory data analysis
- KPI development
- Comparative and trend analysis
- YoY and YTD calculations
- Interactive dashboard development
- Business insight communication

## Project Files

- `Financial_Consumer_Complaints_Analysis.xlsx` — Complete Excel analysis and interactive dashboard
- `images/financial_consumer_complaints_dashboard.png` — Dashboard preview
- `README.md` — Project case study
