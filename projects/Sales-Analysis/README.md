# Sales Analysis — Tableau Dashboard

A Tableau workbook exploring order patterns, product categories, customer markets, wholesale vs. retail activity, and the supplied `Total Cost` measure.

## Business questions

- How do wholesale and retail orders compare?
- Which product categories contribute the most to the `Total Cost` measure?
- Which customer countries account for the largest share of orders and `Total Cost`?
- How does order activity vary across the available date range?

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

No rows were removed because the checks found no missing records or duplicate orders.

See [Data Quality Audit](./Data_Quality_Audit.md) for the detailed checks.

## Selected findings

- Wholesale represents 2,833 orders (56.9%) and approximately 88.7% of the summed `Total Cost`.
- Retail represents 2,143 orders (43.1%).
- `Robots` is the largest category by summed `Total Cost` (approximately 2,469,966).
- Morocco has the largest order count (2,977) and contributes approximately 57.7% of the summed `Total Cost`.
- These are descriptive observations from the supplied dataset, not causal conclusions.

## Project files

The packaged workbook and cleaned/raw Excel files have been prepared as a separate project handoff package. The GitHub copy currently contains the project documentation; the binary workbook and Excel assets still need to be added under `Tableau/` and `Dataset/`.

```text
Sales-Analysis/
├── Dataset/
│   ├── Sales_Raw.xlsx
│   └── Sales_Cleaned.xlsx
├── Tableau/
│   └── Sales_Analysis.twbx
├── Data_Quality_Audit.md
└── README.md
```

## Tools

Tableau · Microsoft Excel · Data Cleaning · Exploratory Data Analysis · Business Storytelling

## How to open

1. Add or download `Tableau/Sales_Analysis.twbx` from the project asset package.
2. Open Tableau Desktop or Tableau Public (desktop app).
3. Open the downloaded `.twbx` file.
4. If Tableau asks to refresh the data source, allow it to use the packaged `Data/Sales_Cleaned.xlsx` file.

A browser-based interactive Tableau view has not been published yet. This project uses the actual Tableau workbook, not an HTML recreation.

Created by **Rihanah Ahmed**.
