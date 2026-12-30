# D-Mart Sales Analysis Dashboard

## Project Overview

This project is an Excel-based sales analysis dashboard built around a D-Mart-style retail order dataset. It organizes transaction-level data into PivotTables and visual summaries to support exploration of sales, profit, discounts, quantities, payment modes, product categories, regions, cities, and monthly sales patterns.

The project files supplied with this README are:

- `Dmart_dataset.xlsx` — the source dataset.
- `dataset.xlsx` — the analysis workbook containing the raw-data sheet, PivotTables, and dashboard charts.

## Project Objectives

- Organize retail order data for analysis in Microsoft Excel.
- Summarize transaction measures such as sales amount, profit, discount, and quantity.
- Compare sales totals across payment modes, product categories, and regions.
- Review profit by city.
- Explore the monthly distribution of sales.
- Present selected summaries in a consolidated dashboard.

## Dataset Description

The source workbook, `Dmart_dataset.xlsx`, contains **15,345 records** and **12 columns**. Each row represents an order record.

| Column | Description |
|---|---|
| `order_id` | Order identifier |
| `region` | Sales region |
| `category` | Product category |
| `sales` | Sales value recorded for the order |
| `discount` | Discount rate/value field as stored in the source |
| `quantity` | Quantity recorded for the order |
| `order_date` | Date the order was placed |
| `delivery_date` | Delivery date |
| `customer_type` | Customer segment/type |
| `payment_mode` | Payment method |
| `profit` | Profit recorded for the order |
| `city` | City associated with the order |

**Date coverage:** order dates range from 1 January 2023 to 31 December 2024. Delivery dates range from 2 January 2023 to 7 January 2025.

**Distinct dimension values present in the source file:**

- **Regions:** East, North, South, West
- **Categories:** Clothing, Electronics, Grocery, Home Care, Personal Care
- **Customer types:** Member, New, Regular
- **Payment modes:** Card, Cash, UPI
- **Cities:** Bangalore, Chennai, Delhi, Hyderabad, Mumbai, Pune

The inspected source columns contain no blank values. The separate analysis workbook also contains a `Raw Data` sheet with additional calculated fields (`discount amt` and `total amt`) alongside the source fields.

## Tools and Techniques Used

The supplied workbooks demonstrate the following:

- **Microsoft Excel (`.xlsx`)** for data organization and analysis.
- **PivotTables** for aggregating and grouping transaction data.
- **Excel formulas** in the analysis workbook for calculated amount fields and summary references.
- **Excel charts** linked to PivotTable summaries.
- **Dashboard layout** to bring multiple visual summaries together.

No other software, programming language, or external data source is evidenced by the supplied files.

## Key Features

- Transaction-level retail order data.
- Calculated `discount amt` and `total amt` fields in the analysis workbook's `Raw Data` sheet.
- PivotTable summaries for overall measures and selected business dimensions.
- Multiple chart types, including bar, doughnut, and line charts.
- Separate source-data and analysis-workbook files.

## Dashboard Highlights

The `Dashboard` sheet in `dataset.xlsx` contains five charts linked to the `Pivot Tables` sheet. Their underlying summaries cover:

1. **Total amount by payment mode** — Card, Cash, and UPI.
2. **Total amount by product category** — Clothing, Electronics, Grocery, Home Care, and Personal Care.
3. **Total amount by region** — East, North, South, and West.
4. **Profit by city** — the city summary present in the PivotTables sheet.
5. **Monthly total amount** — January through December.

The dashboard uses bar charts, a doughnut chart, and a line chart. The workbook's `Pivot Tables` sheet contains the supporting summaries and overall aggregate measures.

## How to Use the Project

1. Download or clone the project repository and keep `dataset.xlsx` and `Dmart_dataset.xlsx` together.
2. Open `dataset.xlsx` in Microsoft Excel.
3. Select the **Dashboard** sheet to view the charts.
4. Select **Pivot Tables** to inspect the aggregated values supporting the charts.
5. Select **Raw Data** to inspect the transaction-level records and calculated amount fields.
6. Open `Dmart_dataset.xlsx` when you need to review the original 12-column source dataset.
7. If you replace or modify the source records, check the workbook's table and PivotTable source ranges, then refresh the PivotTables and verify the charts before using the updated dashboard. The supplied files do not document an automated refresh process.

## Project Structure

```text
.
├── README.md
├── Dmart_dataset.xlsx   # Source dataset
└── dataset.xlsx         # Excel analysis workbook and dashboard
```

## Notes and Scope

This README describes only the structure and analysis elements that are visible in the supplied Excel files. It does not claim business findings, recommendations, automated pipelines, or tools beyond those evidenced in the workbooks. The dashboard's chart summaries should be interpreted using the underlying PivotTable ranges in the workbook.

---

*Portfolio project: Retail Sales Analysis | Tool: Microsoft Excel*
