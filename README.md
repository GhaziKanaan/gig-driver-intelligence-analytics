# Orange County Gig Driver Intelligence Dashboard

## Project Overview

This project analyzes real-world Uber Eats delivery data collected across Orange County, California. The objective is to identify profitability drivers, earnings patterns, restaurant performance, delivery efficiency, and geographic opportunities through advanced analytics and interactive business intelligence dashboards.

The project combines data cleaning, feature engineering, exploratory data analysis (EDA), and Tableau dashboard development to transform raw delivery records into actionable business insights.

---

## Live Interactive Dashboard

Explore the fully interactive Tableau dashboard:

Tableau Public Dashboard:

https://public.tableau.com/views/OrangeCountyGigDriverIntelligenceDashboard/Executive?:language=en-GB&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

---

## Business Problem

Gig economy drivers often struggle to understand:

* Which delivery areas generate the highest earnings
* Which restaurants consistently produce profitable orders
* How customer tipping behavior impacts income
* Which delivery routes provide the best returns
* What trip characteristics lead to higher profitability

This project addresses those questions using real-world Uber Eats delivery data and business intelligence analytics.

---

## Dataset Information

**Location:** Orange County, California

**Platform:** Uber Eats

**Total Trips:** 446

### Key Fields

* Restaurant Name
* Pickup Area
* Dropoff Area
* Order Type
* Payout Total
* Base Pay
* Tip Amount
* Miles
* Duration Minutes
* Payout Per Mile
* Payout Per Hour
* Restaurant Category
* Premium Area Flag

---

## Data Processing

### Data Cleaning

* Removed duplicate records
* Standardized restaurant names
* Standardized pickup and dropoff locations
* Corrected category inconsistencies
* Validated payout calculations
* Improved data quality and consistency

### Feature Engineering

Additional business metrics were created to support profitability analysis:

* Tip Percentage
* Earnings Per Minute
* High Tip Flag
* Trip Length Category
* Profitability Tier
* Earnings Efficiency Metrics

---

## Key Performance Indicators (KPIs)

| KPI                       |  Value |
| ------------------------- | -----: |
| Total Trips               |    446 |
| Average Earnings Per Trip | $12.91 |
| Average Earnings Per Hour | $27.97 |
| Average Earnings Per Mile |  $2.98 |
| Average Tip Rate          | 39.80% |

---

## Dashboard Sections

### Executive Performance Dashboard

Provides a high-level overview of overall driver performance:

* Total Trips
* Average Earnings Per Trip
* Average Earnings Per Hour
* Average Earnings Per Mile
* Tip Rate
* Premium vs Non-Premium Area Analysis
* High Tip vs Normal Tip Analysis

### Restaurant Performance Dashboard

Evaluates restaurant profitability:

* Top Restaurants by Average Earnings
* Restaurant Category Performance
* Trip Count by Category

### Geographic Performance Dashboard

Analyzes delivery geography:

* Top Pickup Areas
* Top Dropoff Areas
* Driver Hot Zones

### Route Intelligence Dashboard

Identifies profitable delivery routes:

* Route Profitability Analysis
* Pickup-to-Dropoff Performance Matrix
* Route Efficiency Insights

### Driver Segmentation Dashboard

Examines profitability segments:

* Profitability Tier Analysis
* Short vs Long Trip Comparison
* Earnings Distribution Insights

---

## Key Insights

### Premium Areas Generate Higher Earnings

Premium delivery zones consistently outperform non-premium areas in average earnings per trip.

### High-Tip Orders Drive Profitability

Orders with strong tipping behavior contribute significantly to overall driver income.

### Restaurant Selection Matters

Certain restaurants consistently produce higher average payouts than others.

### Route Choice Impacts Earnings

Strategic route selection can improve both hourly earnings and earnings per mile.

---

## Business Recommendations

Based on the analysis, the following strategies can improve driver profitability:

* Prioritize deliveries originating from premium service areas.
* Focus on restaurants with consistently high average payouts.
* Target customer segments associated with higher tipping behavior.
* Optimize route selection to maximize earnings per mile.
* Monitor profitability tiers to identify the most efficient delivery opportunities.

---

## Analytics Workflow

```text
Raw Delivery Data
        ↓
Data Cleaning
        ↓
Feature Engineering
        ↓
Exploratory Data Analysis
        ↓
Tableau Dashboard Development
        ↓
Business Insights & Recommendations
```

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Jupyter Notebook
* Microsoft Excel
* Tableau Public
* Git & GitHub

---

## Project Structure

```text
gig_driver_analytics_project/
│
├── dashboards/
│   └── Gig_Driver_Intelligence_Dashboard_Orange_County.twbx
│
├── data/
│   ├── raw/
│   │   └── UBER.xlsx
│   │
│   └── cleaned/
│       └── UBER_CLENED_3.xlsx
│
├── images/
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 01_data_cleaning.html
│
├── outputs/
│   ├── charts/
│   └── reports/
│
└── README.md
```

---

## Future Improvements

* ZIP-code level geographic analysis
* Time-of-day profitability analysis
* Day-of-week performance analysis
* Predictive earnings forecasting
* Route optimization modeling
* Machine learning profitability prediction

---

## Author

**Ghazi Kanaan**

M.S. Business Analytics

Orange County, California

GitHub:
https://github.com/GhaziKanaan

Tableau Public:
https://public.tableau.com/views/OrangeCountyGigDriverIntelligenceDashboard/Executive?:language=en-GB&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

---

## License

This project is intended for educational, analytical, and portfolio purposes.
