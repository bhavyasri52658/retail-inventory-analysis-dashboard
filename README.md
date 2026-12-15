# Retail Inventory Analysis Dashboard

An interactive retail inventory analysis project built using **WPS Spreadsheets** to analyze product sales, inventory levels, demand forecasts, regional performance, and stock replenishment requirements.

## 📌 Project Overview

This project analyzes retail inventory data to understand sales performance, monitor stock levels, compare actual demand with forecasts, and identify potential inventory shortages.

The dashboard uses spreadsheet formulas, PivotTables, PivotCharts, and interactive slicers to convert raw inventory data into meaningful business insights.

## 🎯 Project Objectives

- Analyze units sold and units ordered.
- Compare inventory levels with demand forecasts.
- Identify products and records requiring stock replenishment.
- Analyze category-wise and region-wise performance.
- Understand seasonal and weather-related sales patterns.
- Build an interactive dashboard to support inventory planning.

## 🛠️ Tools & Technologies

- **WPS Spreadsheets** – Data analysis and dashboard creation.
- **Spreadsheet Formulas** – Calculations and inventory classification.
- **PivotTables** – Data summarization and analysis.
- **PivotCharts** – Visual representation of business metrics.
- **Slicers** – Interactive dashboard filtering.

## 📂 Dataset Information

- **Dataset:** Retail Store Inventory
- **Total Records:** 73,100
- **Total Columns:** 15

### Dataset Columns

| Column | Description |
|---|---|
| Date | Transaction or observation date |
| Store ID | Unique store identifier |
| Product ID | Unique product identifier |
| Category | Product category |
| Region | Store region |
| Inventory Level | Recorded inventory quantity |
| Units Sold | Number of units sold |
| Units Ordered | Number of units ordered |
| Demand Forecast | Forecasted product demand |
| Price | Product price |
| Discount | Discount applied |
| Weather Condition | Weather during the observation |
| Holiday/Promotion | Holiday or promotional indicator |
| Competitor Pricing | Competitor product price |
| Seasonality | Seasonal classification |

## 🧹 Data Preparation

The project includes a structured data preparation process:

1. Organized the original dataset.
2. Created a separate cleaned data sheet.
3. Added calculated columns for inventory analysis.
4. Prepared the data for PivotTable analysis.

### Calculated Columns

**1. Stock Status**

Formula:

`=IF(F2<I2,"Reorder","Sufficient Stock")`

Classifies records by comparing inventory level with demand forecast.

**2. Inventory Value**

Formula:

`=F2*J2`

Calculates the recorded inventory value using inventory level and product price.

## 📊 Key Performance Indicators (KPIs)

The dashboard includes the following key metrics:

| KPI | Value |
|---|---:|
| Total Units Sold | 9,975,582 |
| Total Units Ordered | 8,041,327 |
| Reorder Records | 2,585 |
| Total Records | 73,100 |

*Note: Reorder Records represents the number of records classified as Reorder, not the number of unique products. Units and inventory values are aggregated across the dataset.*

## 📈 Dashboard Analysis

The project includes the following analytical views:

### 1. Category-wise Analysis
- Units sold by product category.
- Units ordered by product category.
- Inventory levels across categories.

### 2. Region-wise Analysis
- Regional units sold.
- Regional units ordered.
- Regional inventory comparison.

### 3. Stock Status Analysis
- Reorder records.
- Sufficient stock records.
- Inventory replenishment monitoring.

### 4. Store-wise Analysis
- Store-level sales performance.
- Inventory comparison across stores.

### 5. Monthly Sales and Demand Analysis
- Monthly units sold.
- Monthly demand forecast.
- Comparison of actual sales and forecasted demand.

### 6. Seasonal Analysis
- Units sold across seasons.
- Seasonal demand forecasts.
- Seasonal inventory levels.

### 7. Weather Analysis
- Sales performance under different weather conditions.
- Inventory and demand comparisons.

## 💡 Key Business Insights

The dashboard helps answer important business questions:

1. Which product category has the highest sales volume?
2. Which region records the highest units sold?
3. How many records require inventory replenishment?
4. Are actual units sold higher or lower than forecasted demand?
5. How does inventory vary across different seasons?
6. Do sales patterns differ under different weather conditions?
7. Which stores demonstrate stronger sales performance?

### Business Recommendations

- Maintain sufficient inventory for high-demand categories.
- Allocate stock according to regional demand.
- Monitor reorder requirements to reduce potential stock shortages.
- Compare actual sales with demand forecasts to improve inventory planning.
- Consider seasonal and weather-related demand patterns when planning replenishment.

## 🎛️ Interactive Dashboard Features

- Multiple PivotCharts for different business analyses.
- Interactive slicers for filtering dashboard results.
- KPI cards for quick performance monitoring.
- Category, region, store, seasonal, and monthly analysis.
- Dynamic visual analysis through PivotTable-based reports.



## 🚀 What I Learned

Through this project, I gained practical experience in:

- Cleaning and preparing retail datasets.
- Using spreadsheet formulas for inventory calculations.
- Creating calculated columns using IF statements.
- Building and analyzing PivotTables.
- Designing PivotCharts and KPI cards.
- Implementing interactive slicers.
- Comparing sales performance with demand forecasts.
- Translating data analysis into business recommendations.

## 👩‍💻 Author

**P. Bhavya Sri**

Aspiring Data Analyst

GitHub: [bhavyasri52658](https://github.com/bhavyasri52658)

---

⭐ If you find this project useful, feel free to explore the repository!
