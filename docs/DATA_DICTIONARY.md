# Data dictionary

The source workbook `data/source/E_Commerce_Orders.xlsx` contains three worksheets. The file is an order-header dataset: one row per unique order, not one row per product or order line.

## Orders (2,500 rows)

| Field | Meaning | Notes |
|---|---|---|
| Order ID | Unique order identifier | 2,500 unique values in the supplied file. |
| Customer ID | Customer linked to the order | All values matched the Customers table. |
| Customer Country | Country recorded on the order | Matched the Customers table country for all inspected orders. |
| Order Datetime | Date and time the order was recorded | Coverage: 2023-01-01 to 2023-12-31. |
| Order Source | Recorded order channel | App, Website, Whatsapp, Other; 8 missing values. |
| Sales POC | Sales point of contact assigned to the order | Matched all 92 Sales POCs in the target table. |
| Order Value | Monetary value associated with the order | Source workbook does not provide currency-code metadata. |

## Customers (2,500 rows)

| Field | Meaning | Notes |
|---|---|---|
| Customer ID | Unique customer identifier | 2,500 unique values. |
| Customer Country | Customer's country | 14 countries represented. |
| Gender | Gender field in source | Values: F and M. |
| Age | Customer age | Range: 18–90 in the supplied records. |
| Category | Customer segment label | Values A–E; 500 customer records per category. The business definition of each category was not supplied. |

## Sales Targets (92 rows)

| Field | Meaning | Notes |
|---|---|---|
| Sales POC | Sales representative / point of contact | 92 unique values. |
| Sales Manager First Name | Manager first name | Combined with last name in the report preparation. |
| Sales Manager Last Name | Manager last name | Combined with first name in the report preparation. |
| Sales Team | Assigned sales team | Alpha, Beta, Gamma, Delta and Epsilon. |
| 2023 Sales Target | Annual target for the Sales POC | Total across all POCs: 12,810,000. No monthly target allocation is provided. |

## Grain and relationships

- Orders grain: one row per Order ID.
- Customers grain: one row per Customer ID.
- Sales Targets grain: one row per Sales POC.
- Intended joins: Orders.Customer ID to Customers.Customer ID; Orders.Sales POC to Sales Targets.Sales POC; Orders.Order Date to Dim_Date.Date in the PBIX.
- Sales POC and Customer ID must not be counted as order counts. Use distinct Order ID for order volume.

## Data limitations

No product, SKU, product category, units, cost, discount, profit, payment, shipment, delivery or inventory columns are included. The currency code is not specified in the Excel source. Customer categories A–E are not defined in the source files.
