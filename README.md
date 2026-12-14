# Power BI Week 3 – Retail Sales KPI Dashboard

## 📊 Project Overview

This project is part of my **Power BI Developer Internship – Week 3 Assignment**. The main objective is to analyze retail sales performance using DAX functions, KPI cards, interactive slicers, charts, and conditional formatting.

The dashboard provides insights into sales, profit, profit margin, regional performance, and monthly sales trends.

## 🎯 Project Objectives

- Create calculated measures using DAX.
- Calculate Total Sales, Total Profit, and Profit Margin.
- Build KPI cards to monitor business performance.
- Create interactive Region, Year, and Category slicers.
- Analyze sales performance across regions.
- Visualize monthly sales trends.
- Highlight negative profits using conditional formatting.

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query
- Excel Dataset

## 📁 Dataset Details

**Dataset:** Global Superstore 2016

**Sheet Used:** Orders

**Key Columns:**
- Order Date
- Region
- Category
- Sales
- Profit
- Quantity
- Discount

## 🧮 DAX Measures

**1. Total Sales**
```DAX
Total Sales = SUM(Orders[Sales])
```

**2. Total Profit**
```DAX
Total Profit = SUM(Orders[Profit])
```

**3. Profit Margin**
```DAX
Profit Margin =
DIVIDE([Total Profit], [Total Sales])
```

**4. Year Column**
```DAX
Year = YEAR(Orders[Order Date])
```

## 📈 Dashboard Components

### KPI Cards
- Total Sales
- Total Profit
- Profit Margin

### Interactive Filters
- Region
- Year
- Category

### Visualizations
- Total Sales by Region – Bar Chart
- Monthly Sales Trend – Area Chart
- Profit Analysis – Table with Conditional Formatting

### Conditional Formatting
Negative profit values are highlighted in red, while positive profit values are highlighted in green.

## 📌 Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Sales | 12.64M |
| Total Profit | 1.47M |
| Profit Margin | 11.61% |

## 💡 Key Insights

- The dashboard provides an overview of total sales and profit performance.
- Regional sales performance can be compared using the bar chart.
- Monthly sales trends can be explored through the area chart.
- Region, Year, and Category filters allow interactive data exploration.
- Conditional formatting makes negative-profit values easy to identify.

## 📂 Project Files

- `Retail_Sales_Dashboard_Week3.pbix` – Power BI dashboard file.
- `Retail_Sales_Dashboard_Screenshot.png` – Final dashboard screenshot.

## 🚀 Learning Outcomes

Through this assignment, I gained practical experience in:

- Creating DAX calculated measures.
- Using SUM(), DIVIDE(), and YEAR() functions.
- Designing KPI dashboards.
- Applying conditional formatting.
- Building interactive Power BI reports.
- Analyzing retail sales data.

---

**Project:** Week 3 – DAX Functions & KPI Visuals  
**Domain:** Data Analytics  
**Tool:** Microsoft Power BI Desktop
