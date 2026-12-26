# 📊 Power BI Sales Data Cleaning & Regional Analysis

## 📌 Project Overview
This project demonstrates an end-to-end data cleaning and visualization workflow using **Power BI** and **Power Query (M)**. The objective was to take a highly messy, raw sales dataset, resolve complex data quality issues, build a reliable data model, and create an interactive dashboard to identify top-performing product categories across different sales regions.

## 🚨 The Data Challenge
The raw dataset contained numerous real-world data quality issues that would break standard reporting if left uncleaned:
* **Broken Identifiers:** Duplicate `OrderID`s that actually represented distinct transactions (different customers/dates).
* **Inconsistent Dates:** A chaotic mix of date formats (`YYYY-MM-DD`, `DD/MM/YYYY`, `MM-DD-YYYY`) and impossible dates (e.g., Feb 30th).
* **Text & Formatting Errors:** Inconsistent casing, trailing spaces, and typos in Regions and Categories (e.g., "Electroncs", "Nroth").
* **Numeric Messiness:** Currency symbols (`$`) mixed into numeric columns, and inconsistent discount formats (percentages vs. decimals).
* **Calculation Errors:** The pre-calculated `TotalSales` column contained `"ERROR"` text values and negative outliers.

## 🛠️ Data Cleaning Steps (Power Query)
To ensure data integrity, I applied the following transformations in Power Query:
1. **Handling Broken IDs:** Instead of dropping rows, I generated a **Composite Key** (`OrderID` + `Date` + `CustomerName`) and an **Index Column** to ensure every distinct transaction had a guaranteed unique identifier.
2. **Standardizing Dates:** Used **Change Type Using Locale** to safely parse mixed date formats, and replaced impossible dates/garbage text with `null` to prevent timeline errors.
3. **Text Normalization:** Applied `Trim`, `Clean`, and `Capitalize Each Word` to customer names and regions. Used `Replace Values` to fix category typos.
4. **Numeric Standardization:** Removed `$` and `%` symbols, converted columns to proper Decimal/Currency data types, and replaced missing discounts with `0`.
5. **Recalculating Totals:** Instead of replacing `"ERROR"` values with `0` (which would skew averages), I removed the flawed `TotalSales` column and created a **Custom Column** to mathematically recalculate `(Quantity * UnitPrice * (1 - Discount))`.

## 📈 Dashboard & Insights
<img width="1474" height="847" alt="image" src="https://github.com/user-attachments/assets/13283706-c9a8-4cf2-a2c8-cefe40929ef4" />

Once the data model was clean, I built an interactive dashboard to answer the business question: *"Which product categories are driving revenue in each region?"*

**Key Visualizations:**
* **Small Multiples Bar Chart:** Used to display the sales breakdown of categories side-by-side for each region, allowing for instant visual comparison.
* **Matrix with Conditional Formatting:** Created an Excel-style grid highlighting the highest-selling category per region using color scales.
* **Top N Filtering:** Applied a "Top 1" filter to isolate and display *only* the single most popular category per region.

## 🛠️ Tools & Technologies
* **Power BI Desktop** (Data Modeling & Visualization)
* **Power Query / M Language** (ETL & Data Transformation)
* **DAX** (Data Analysis Expressions for metrics)

## 📂 Files Included
* `SalesData_Raw.csv` - The original, messy dataset.
* `Sales_Dashboard.pbix` - The complete Power BI file containing the Power Query steps and visualizations.
