# Amazon India E-commerce Sales & Fulfilment Analysis

An Excel-based data analytics project examining sales performance,
product categories, regional trends, fulfilment channels and
cancellation patterns using Power Query, PivotTables and Excel formulas.

## Dashboard

![Dashboard](Screenshots/dashboard.png)

## Dataset

- Period: 31 March – 29 June 2022
- Market: India
- Records: 128,975 line items
- Distinct orders: 120,378
- Currency: INR

[Dataset – Kaggle](https://www.kaggle.com/datasets/thedevastator/unlock-profits-with-e-commerce-sales-data)

## Key performance indicators

| Metric | Value |
|---|---:|
| Gross Order Value | ₹70,296,130 |
| Units in GOV Population | 108,872 |
| Confirmed Delivered Units | 28,886 |
| Average Order Value | ₹694.54 |
| Average Selling Price | ₹645.68 |
| Cancellation Rate | 14.28% |

## Tools and techniques

- Microsoft Excel
- Power Query
- PivotTables and PivotCharts
- SUMIFS, FILTER, UNIQUE and dynamic array formulas
- Geographic data standardization
- Distinct-order analysis
- Interactive Excel reporting

## Analytical workflow

1. Inspect data quality and missing values.
2. Clean and standardize fields using Power Query.
3. Validate geographic information.
4. Define status-based business metrics.
5. Analyse sales, product categories and regional performance.
6. Compare fulfilment channels and cancellation rates.
7. Develop a consolidated Excel dashboard.

## Key findings

- Recorded GOV declined by 17.97% between April and June.
- Set accounted for approximately 85.29% of the net GOV decline.
- Maharashtra recorded the highest GOV at approximately ₹12.06 million.
- Amazon fulfilment contributed 71.97% of total GOV.
- Merchant fulfilment recorded a cancellation rate of 17.54%,
  compared with 12.86% for Amazon fulfilment.

## Limitations

- March contains only one day of data, and June excludes 30 June.
- GOV excludes cancelled and return-related records but does
  not represent confirmed revenue or profit.
- Generic "Shipped" status does not establish successful delivery.
- Observed relationships do not establish causation.
- Raw transaction data is not redistributed in this repository.

## Detailed analysis

[Read the complete analysis report](Documentation/analysis_report.pdf)