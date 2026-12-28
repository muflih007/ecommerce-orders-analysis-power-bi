# Validation and limitations

## Reconciled headline figures

| Metric | Recalculated from source workbook |
|---|---:|
| Order rows | 2,500 |
| Distinct orders | 2,500 |
| Customers | 2,500 |
| Sales POCs / targets | 92 |
| Countries | 14 |
| Actual order value | 12,275,890 |
| Sum of 2023 Sales Targets | 12,810,000 |
| Target attainment | 95.83% |
| Net sales variance | -534,110 |
| Average order value | 4,910.356 |
| Customers with at least one order | 1,453 |
| Customers with no 2023 order | 1,047 (41.88%) |

## Source data checks

- No duplicate Order IDs, Customer IDs or Sales POC rows in their respective tables.
- Eight missing Order Source values; all other inspected fields had no missing values.
- No unmatched Customer IDs or Sales POCs on the Orders table.
- No Customer Country mismatch between the Orders and Customers tables.
- 14 distinct order countries and four populated order-source labels: App, Website, Whatsapp and Other.

## Sales target breakdown

| Team | Actual order value | Target | Attainment | Variance |
|---|---:|---:|---:|---:|
| Alpha | 3,864,300 | 3,690,000 | 104.72% | +174,300 |
| Beta | 2,717,137 | 2,920,000 | 93.05% | -202,863 |
| Gamma | 2,334,975 | 2,410,000 | 96.89% | -75,025 |
| Delta | 1,999,414 | 2,310,000 | 86.55% | -310,586 |
| Epsilon | 1,360,064 | 1,480,000 | 91.90% | -119,936 |

55 of 92 POCs were below target and 37 exceeded target. Combined missed-POC shortfalls: 1,193,694. Average shortfall among missed POCs: 21,703.53. The sum of surpluses among above-target POCs offsets part of the missed shortfalls, resulting in a net company-level deficit of 534,110.

## Monthly performance notes

- November: 1,199,069 order value and 229 orders (highest month by both metrics).
- December: 915,904 order value and 208 orders.
- December order value was down approximately 23.6% vs November; order count was down approximately 9.2%; average order value declined from 5,236.11 to 4,403.38 (about 15.9%).
- September had the lowest monthly order count (195); December had the lowest order value (915,904).

## Customer and source notes

- 1,453 customers placed at least one order; 1,047 had no matching order in the 2023 order file.
- All 500 Category E customer records had no order. The meaning and eligibility rules for Category E are not supplied.
- Female zero-order rate: 39.86% (501 / 1,257); male zero-order rate: 43.93% (546 / 1,243). These are descriptive differences only.
- Website had the most recorded orders (639), closely followed by WhatsApp (635) and App (626). App had the highest order value (3,208,935) and AOV (5,126.09). Eight source values are missing.
- USA led order value with 4,274,438 across 888 orders (about 34.8% of total order value); France was next with 1,640,341.

## Limitations and items to confirm

- **Public-release authorization:** the source workbook and PBIX contain customer-level IDs, country, gender and age. Publish these files publicly only if the data is synthetic, already public, or explicitly authorised for release. Otherwise exclude or sanitize the raw records and embedded PBIX data. A basic scan found no obvious email, password/API-key or private-key patterns, but that is not a substitute for data-owner approval.
1. The supplied stakeholder presentation calls this a simulated business case. Do not describe it as verified real company data unless that provenance can be substantiated.
2. The business brief describes mobile accessories, but no product/SKU/category fields are included in the workbook.
3. The source workbook has no currency-code field. The presentation uses `$`; confirm whether this is USD or a display convention before labelling it USD.
4. No costs, profits, margins, discounts, payments, fulfilment, shipping, delivery or stock fields are supplied.
5. One year of transactions cannot establish customer lifetime value or long-term retention/churn.
6. The zero-order customer metric means no matched 2023 order, not actual churn or marketing conversion.
7. Eight missing order source entries remain unknown.
8. The annual target table has no monthly target. `Monthly Target = Total Target / 12` assumes equal monthly allocation.
9. The documented Sales Shortfall measure uses `AVERAGEX`, so it returns average shortfall per missed POC, not sum of missed-POC shortfalls.
10. The DAX reference does not include full formulas for every customer measure visible in the dashboard.
11. Recheck target calculation behaviour under slicers, especially because the model diagram appears to show bidirectional filters on some relationships.
