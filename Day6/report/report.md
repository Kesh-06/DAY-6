# DAY 6 — ADVANCED ANALYTICS PROJECT REPORT

## Data Analyst Track

### Submitted By
Keshav Soni

---

# Project Title

Advanced Analytics: Forecasting, Outliers, Correlations & Dashboarding

---

# Objective

The objective of this project is to perform advanced business analytics using Python libraries such as Pandas, NumPy, Matplotlib, Seaborn, and Scikit-Learn.

The project focuses on:

- Predicting future sales trends
- Detecting anomalies and outliers
- Performing correlation analysis
- Building executive dashboards
- Visualizing business insights

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Analysis |
| NumPy | Numerical Computation |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-Learn | Machine Learning |

---

# Dataset Information

The dataset contains:

- Sales Records
- Product Categories
- Regions
- Prices
- Discounts
- Dates

The dataset was used to analyze business performance and predict future trends.

---

# SECTION 1 — SALES FORECASTING

## Objective

To predict future sales trends using Linear Regression.

---

## Steps Performed

1. Loaded the dataset using Pandas
2. Converted Date column into DateTime format
3. Converted dates into Ordinal values
4. Trained a Linear Regression model
5. Predicted sales for the next 30 days
6. Visualized forecast using Matplotlib

---

## Key Concepts

### Date Ordinal Conversion

Machine Learning models cannot understand raw date values directly.

Dates were converted into ordinal numbers using:

```python
df['Date_Ordinal'] = df['Date'].map(dt.datetime.toordinal)
```

---

## Linear Regression

The model identifies the relationship between time and sales.

The trend coefficient helps determine whether sales are increasing or decreasing.

### Trend Formula


::contentReference[oaicite:0]{index=0}


Where:

- y = Predicted Sales
- m = Trend Coefficient
- x = Time
- b = Intercept

---

## Observation

The forecasting graph showed a positive sales trend over time.

---

# SECTION 2 — OUTLIER DETECTION

## Objective

To identify anomalies in sales data using Z-Score analysis.

---

## Z-Score Formula


::contentReference[oaicite:1]{index=1}


Where:

- X = Current Value
- μ = Mean
- σ = Standard Deviation

---

## Steps Performed

1. Calculated mean and standard deviation
2. Computed Z-Scores for all sales values
3. Identified extreme values
4. Created pivot tables for comparison
5. Generated clustered bar charts

---

## Observation

Outliers were successfully detected.

Extreme sales values significantly affected the forecasting trend.

---

# SECTION 3 — CORRELATION ANALYSIS

## Objective

To identify hidden relationships between business variables.

---

## Pearson Correlation Formula

:contentReference[oaicite:2]{index=2}

---

## Steps Performed

1. Selected numeric columns
2. Generated correlation matrix
3. Created heatmap visualization
4. Identified strongest positive relationships
5. Built regression scatter plots

---

## Observation

A strong positive correlation was observed between Discount and Sales.

---

# SECTION 4 — EXECUTIVE DASHBOARD

## Objective

To combine multiple business insights into a single dashboard.

---

## Dashboard Components

The dashboard included:

1. Sales Trend Line Chart
2. Regional Revenue Bar Chart
3. Category Distribution Pie Chart
4. Price vs Sales Scatter Plot

---

## Features

- 2x2 subplot layout
- Proper titles and labels
- Multiple chart types
- Business-focused visualizations

---

# TASKS COMPLETED

## Accuracy Check

The dataset was split into training and testing data to evaluate forecasting performance.

---

## Cleaned Forecast

Outliers were removed and forecasting was performed again to compare results.

---

## Hidden Driver Search

Correlation analysis was used to identify variables most strongly connected to sales.

---

## Regional Dashboard

A separate dashboard was created for a specific region to provide focused stakeholder insights.

---

# Reflection Answers

## Reflection 1

Linear forecasting may fail during holidays or seasonal events because it only follows a straight trend and cannot detect seasonal patterns.

---

## Reflection 2

Outliers should only be removed if they are caused by errors. Real spikes in sales may represent important business opportunities.

---

## Reflection 3

Correlation does not prove causation. Even if discount and sales are strongly related, other factors may influence sales growth.

---

## Reflection 4

Dashboards are more effective because they combine multiple insights into one screen, improving decision-making speed.

---

# Challenges Faced

- Converting dates into machine-readable format
- Understanding correlation values
- Managing subplot layouts
- Identifying meaningful outliers

---

# Learning Outcomes

Through this project, I learned:

- Time-series forecasting
- Machine learning basics
- Statistical analysis
- Correlation interpretation
- Dashboard creation
- Business data visualization

---

# Conclusion

This project successfully demonstrated advanced analytics techniques using Python.

The project provided hands-on experience in:

- Forecasting
- Outlier Detection
- Correlation Analysis
- Executive Dashboarding

These techniques are highly useful for real-world business intelligence and decision-making systems.

---

# Screenshots Included

- Sales Forecast Graph
- Outlier Detection Output
- Heatmap Visualization
- Regression Plot
- Executive Dashboard


