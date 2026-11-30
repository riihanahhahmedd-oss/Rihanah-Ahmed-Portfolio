# Sales Analysis — Tableau & Interactive HTML Dashboard

A sales analytics project using the supplied Excel dataset and the original Tableau workbook. The project includes the original Tableau file, a packaged Tableau workbook, raw and cleaned Excel data, and a companion HTML demo with three interactive dashboard views.

## Business questions

- How do sales value and order activity change over time?
- Which product categories and products contribute the most to sales?
- How do wholesale and retail orders compare?
- Which countries, cities, and customer segments contribute the most to sales?

## Data overview

| Item | Verified value |
|---|---:|
| Source records | 4,976 |
| Fields | 14 |
| Unique order numbers | 4,976 |
| Unique customers | 2,342 |
| Unique products | 66 |
| Customer countries | 7 |
| Product categories | 7 |
| Date range | 1 Sep 2017 – 30 Aug 2019 |
| Total quantity | 55,271 |
| Sum of `Total Cost` | 6,899,236.35 |

The source workbook's `Total Cost` label is retained as provided. The dataset does not specify a currency, so no currency symbol is assumed.

## Data cleaning and validation

- Checked all 14 columns for missing values: none found in the 4,976 data rows.
- Checked full-row duplicates and duplicate `OrderNum` values: none found.
- Trimmed leading/trailing spaces in 24 `CustName` values and 192 `ProdName` values.
- Kept `OrderDate` as a date, `OrderNum` and `Quantity` as integers, and `Price`, `Discount`, and `Total Cost` as numeric fields.
- Replaced Excel formulas in `Discount` and `Total Cost` with calculated numeric values so the packaged data source does not depend on formula recalculation.
- Applied the source rule: wholesale discount = 20% of unit price; retail discount = 0; `Total Cost` = quantity × price − discount.
- Preserved the original field names and `Sheet1`/`Sheet2` sheet names to maintain compatibility with the supplied Tableau workbook.

No rows were removed because the checks found no missing records or duplicate orders. See [Data Quality Audit](./Data_Quality_Audit.md) for the detailed checks.

## Selected findings

- Wholesale represents 2,833 orders (56.9%) and approximately 88.7% of the summed `Total Cost`.
- Retail represents 2,143 orders (43.1%).
- `Robots` is the largest category by summed `Total Cost` (approximately 2,469,966).
- Morocco has the largest order count (2,977) and contributes approximately 57.7% of the summed `Total Cost`.
- These are descriptive observations from the supplied dataset, not causal conclusions.

## Project files

```text
Sales-Analysis/
├── Dataset/
│   ├── Sales_Raw.xlsx
│   └── Sales_Cleaned.xlsx
├── Tableau/
│   ├── Tableau_Project_Original.twb
│   └── Sales_Analysis_Packaged.twbx
├── Live-Demo/
│   └── Sales_Analysis_Live_Demo.html
├── Data_Quality_Audit.md
└── README.md
```

## HTML Live Demo dashboards

The companion HTML demo contains three dashboard views:

1. **Executive Overview** — sales value, orders, units, average order value, monthly trend, category mix, and order channel mix.
2. **Product Performance** — top products, quantity by category, and category scorecard.
3. **Customer & Geography** — country and city performance, customer segment mix, and top customers.

Country, product category, order type, customer type, and month filters update all three views together.

## Tools

Tableau · Microsoft Excel · HTML · JavaScript · Chart.js · Data Cleaning · Exploratory Data Analysis · Business Storytelling

## How to open

- Open `Tableau/Sales_Analysis_Packaged.twbx` in Tableau Desktop to explore the packaged Tableau workbook and its embedded cleaned data.
- The original `Tableau_Project_Original.twb` is also included and has been preserved without changing its design.
- Open `Live-Demo/Sales_Analysis_Live_Demo.html` in a modern web browser to explore the three interactive HTML dashboard views. An internet connection is needed to load Chart.js from its public CDN.

Created by **Rihanah Ahmed**.

---

**Viewing options:** You can either download and open the Tableau workbook file (`.twbx`) in Tableau Desktop, or use the HTML live demo to explore the same sales dataset through three interactive dashboard views in your browser. The HTML demo is a companion option; it does not replace or modify the original Tableau workbook.
