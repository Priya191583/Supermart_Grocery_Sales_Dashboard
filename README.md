# Supermart Grocery Sales Dashboard
**Name:** V Priya

**Tool Used:** Microsoft Excel  
**Project Type:** Data Analytics Dashboard

## 1. Project Overview

The Supermart Grocery Sales Dashboard is an Excel-based data analysis project designed to understand the supermarket's sales and profit performance. It helps analyse product categories, subcategories, regional performance, discounts and sales trends through interactive charts, KPI cards and slicers.

## 2. Dataset

The project uses the Supermart Grocery Sales Retail Analytics Dataset.

- **Total Records:** 9,994
- **Total Columns:** 11
- **Date Range:** 2 January 2015 – 30 December 2018
- **Tool Used:** Microsoft Excel

The dataset contains Order ID, Customer Name, Category, Sub Category, City, Order Date, Region, Sales, Discount, Profit and State.

The analysis covers:
- Overall sales and profit performance.
- Category and subcategory performance.
- Profit and discount analysis.
- Geographic performance by region, city and state.

## 3. Data Preparation

The original dataset was preserved without modifying the source file.

Data checks performed:
- Checked for missing values.
- Checked for duplicate records.
- Reviewed column names and data types.
- Reviewed the Order Date formats for monthly trend analysis.

No missing values or exact duplicate rows were found.

The original Order Date values were retained. Any date helper used for grouping was kept separate from the original source data.

The dataset does not contain cancelled orders, returned orders or order status information. Therefore, these records and rates could not be analysed.

## 4. KPI Definitions

- **Total Sales:** Sum of all values in the Sales column.
- **Total Profit:** Sum of all values in the Profit column.
- **Total Orders:** Count of unique Order IDs.
- **Profit Margin (%):** (Total Profit / Total Sales) × 100.

### Main KPI Results

| KPI | Result |
|---|---:|
| Total Sales | ₹1,49,56,982 |
| Total Profit | ₹37,47,121.20 |
| Total Orders | 9,994 |
| Profit Margin | 25.05% |

## 5. Dashboard Preview

![Supermart Grocery Sales Dashboard](screenshots/dashboard.png)

## 6. Key Findings

1. Total sales were ₹1.50 crore, with a total profit of ₹37.47 lakh.
2. Eggs, Meat & Fish recorded the highest category sales.
3. Snacks generated the highest category profit.
4. West was the highest-performing region in sales and profit.
5. Sales increased every year and reached their highest level in 2018.

## 7. Recommendations

1. Maintain sufficient stock of high-performing categories such as Eggs, Meat & Fish and Snacks.
2. Review pricing and costs for lower-margin subcategories such as Spices and Chicken.
3. Focus on improving sales in regions with lower performance.
4. Monitor monthly sales and profit to understand business growth.
5. Review discount strategies to improve profitability.

## 8. How to Use the Dashboard

The dashboard includes interactive slicers to filter the analysis.

- **Year:** View performance for a selected year, if included in the dashboard.
- **Category:** Filter sales and profit by product category.
- **Region:** Compare performance across regions.
- **City:** Analyse sales and profit for selected cities.

Select a slicer option to filter the connected PivotTables and charts. Use the clear-filter option to reset the selection.

## 9. Limitations

- The dataset contains only Tamil Nadu in the State column.
- Individual product names are not available; product analysis is limited to subcategories.
- Payment method information is not available.
- Order status, returns and cancellations are not available.
- Fulfilment information is not available.
- Discount analysis does not establish a cause-and-effect relationship with profit.

## 10. Conclusion

The Supermart Grocery Sales Dashboard provides a clear view of supermarket sales, profit, category performance and regional trends. The analysis identifies strong-performing categories and regions while highlighting areas that may need improvement. It helps management understand business performance and make better decisions using the available sales data.
