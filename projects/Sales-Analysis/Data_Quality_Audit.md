# Data Quality Audit — Sales Dataset

## Scope

- Source file: `Sales.xlsx`
- Data sheet: `Sheet1`
- Rows: 4,976
- Columns: 14

## Checks and outcomes

| Check | Result | Action |
|---|---|---|
| Missing values | 0 across all 14 fields | No row imputation required |
| Exact duplicate rows | 0 | No rows removed |
| Duplicate `OrderNum` values | 0 | Order key retained |
| Leading/trailing spaces in `CustName` | 24 values | Trimmed |
| Leading/trailing spaces in `ProdName` | 192 values | Trimmed |
| Invalid order types | 0 | No category mapping required |
| Negative quantity or price | 0 | No numeric correction required |
| Date field | Valid Excel dates | Preserved as date |
| `Discount` and `Total Cost` | Formula-derived | Converted to numeric values |

## Calculation logic

- Wholesale discount: `Price * 0.20`
- Retail discount: `0`
- `Total Cost`: `Quantity * Price - Discount`

The calculations retain full numeric precision in the cleaned workbook; the Excel display format shows two decimal places.

## Important interpretation notes

- The source does not state a currency. Do not attach a currency symbol without confirming it.
- The field name `Total Cost` is preserved as supplied; do not relabel it as revenue or profit without a verified business definition.
- The date coverage is 1 September 2017 through 30 August 2019.
- The source includes an auxiliary `Sheet2` with only column headers; it is retained to preserve the supplied workbook's sheet structure.
