# E-Commerce Orders & Sales Performance Analysis | Power BI

> A 2023 global e-commerce case study focused on sales target attainment, monthly revenue movement, country and channel mix, and customer purchase activity.

## Table of contents

- [Project overview](#project-overview)
- [Business problem](#business-problem)
- [Business questions](#business-questions)
- [Dataset overview](#dataset-overview)
- [Analytical approach](#analytical-approach)
- [Dashboard walkthrough](#dashboard-walkthrough)
- [Key findings and what they mean](#key-findings-and-what-they-mean)
- [Connected business insights](#connected-business-insights)
- [Business recommendations](#business-recommendations)
- [KPI definitions](#kpi-definitions)
- [Tools and technologies](#tools-and-technologies)
- [Repository structure](#repository-structure)
- [How to use the project](#how-to-use-the-project)
- [Limitations and future improvements](#limitations-and-future-improvements)
- [Author](#author)

## Project overview

This project analyses 2,500 order records, 2,500 customer records and 92 individual sales targets for an e-commerce case study covering 14 countries. The project brief describes a mobile-accessories seller. An earlier saved presentation for this project described the data as simulated, while the latest presentation uploaded for this review does not state its provenance. Until that is confirmed, this repository describes it as a case study dataset rather than verified records from a named operating company.

The analysis was built in Power BI using an Excel source workbook, Power Query preparation, a relational model and DAX measures. It looks at four connected management questions: how close the business came to its annual sales target, where sales execution was strongest or weakest, how performance varied by country and order source, and which customer groups had no recorded order during 2023.

**The central business question:** Where is the gap between actual sales and target coming from, and which teams, markets, channels or customer groups should management investigate first?

## Business problem

The business generated substantial order value in 2023 but finished below its assigned annual target. Performance was not even across teams or months. A large group of customer records also had no matching transaction in the year.

Management needs a joined-up view of sales performance, sales-team execution, customer purchasing activity and market mix before deciding where to focus coaching, campaign tests or market reviews. The analysis is descriptive: it identifies patterns and areas for investigation, but does not prove why a team or customer group behaved in a particular way.

## Business questions

### Revenue and target performance
- How much order value was recorded in 2023, and how did it compare with the sum of assigned sales targets?
- Which sales teams and Sales POCs met or missed their targets?
- How many Sales POCs were below target, and how large were their shortfalls?

### Monthly performance
- How did order value and order count change month by month?
- Which month had the highest order value and order volume?
- What changed between November and December?

### Country and channel mix
- Which countries generated the most order value and orders?
- How did average order value differ across countries?
- Which recorded order sources were most frequently used, and which generated the highest order value?

### Customer purchase activity
- How many customer records had at least one order in 2023?
- Which customer categories had the highest share of records without an order?
- Did the zero-order share differ by gender or country?

## Dataset overview

> **Data publication warning:** This public repository contains customer-level IDs and demographic attributes in the Excel workbook and embedded PBIX. The dataset provenance and public-release authorisation have not been independently confirmed. Keep the repository private, or remove/sanitise the raw workbook and PBIX, unless you have confirmed that the data is synthetic, already public, or explicitly authorised for public release.

**Public-release check:** the source workbook and embedded PBIX model contain customer-level IDs, country, gender and age. They do not show emails or phone numbers, and a basic scan found no obvious credential patterns, but these demographic records should only be published if the dataset is synthetic, already public, or explicitly authorised for public release. If that cannot be confirmed, publish a sanitized/aggregated version and keep the raw workbook and PBIX private.

The source workbook contains three worksheets:

| Table | Rows (excluding header) | Fields | Role |
|---|---:|---:|---|
| Orders | 2,500 | 7 | One row per order; includes date/time, customer, country, source, Sales POC and order value |
| Customers | 2,500 | 5 | Customer attributes: country, gender, age and category |
| Sales Targets | 92 | 5 | One annual target per Sales POC, with manager and team mapping |

**Time coverage:** 1 January 2023 to 31 December 2023.  
**Geographic coverage:** 14 countries.  
**Order grain:** one row per unique Order ID. This is an order-level file, not a product-line or SKU-level dataset.

The project brief describes the business as a mobile-accessories seller, but the supplied tables contain no product names, SKUs or product categories. This analysis therefore cannot support product-level sales, stock, margin or inventory conclusions.

### Data quality checks

- 2,500 unique Order IDs; no duplicate order records found.
- 2,500 unique Customer IDs; no duplicate customer records found.
- 92 unique Sales POCs in the target table.
- Eight missing Order Source values (0.32% of orders); retained as missing rather than assigned to a channel without evidence.
- No missing values were found in the other inspected fields.
- All order Customer IDs matched a customer record.
- All order Sales POCs matched a Sales Targets record.
- The order-level Customer Country matched the corresponding customer-table country for all inspected orders.

## Analytical approach

1. **Data understanding:** reviewed the three worksheets, field meanings, row grain, date coverage and identifier uniqueness.
2. **Data quality:** checked missing values, duplicate keys and the Orders-to-Customers and Orders-to-Targets matches.
3. **Power Query preparation:** the supplied presentation documents removal of empty rows, data-type setting, handling of missing Order Source values, and combining manager first and last names.
4. **Data modelling:** the PBIX shows Orders connected to Customers, Dim_Date and Sales Targets, with a manager target-completion table and separate measure tables.
5. **DAX:** created reusable measures for sales, order count, average order value, target, target attainment, variance, month-on-month change, target status and customer activity.
6. **Reporting:** built four visible Power BI pages, with an additional hidden tooltip page for manager-by-country drill-through.

The Power BI model screenshot is in [`assets/data_model/`](assets/data_model/). Relationship cardinalities and filter directions should be reviewed in Power BI Desktop before treating the model screenshot as full technical documentation.

## Dashboard walkthrough

### 1. Executive Overview

Answers: How is the business performing against its annual target, how do sales and order counts move by month, and how do orders split by country and source?

The page combines sales and target KPIs, a monthly sales/order trend, team attainment and country/channel mix. It surfaces the overall sales gap and makes the November peak and December pullback visible.

![Executive Overview](assets/dashboard/executive_overview.webp)

### 2. Sales Targets & POC Performance

Answers: Which teams and Sales POCs are above or below their assigned targets?

The page compares actual sales with targets by team, counts POCs by target-status bucket and shows manager-level target and sales performance. This page is useful for directing a focused performance review rather than treating the company-wide gap as if it were evenly distributed.

![Sales Targets and POC Performance](assets/dashboard/sales_targets_poc_performance.webp)

### 3. Global Sales & Manager Drill-Through

Answers: Where is order value concentrated, how do order volume and average order value vary by country, and how do customer/order counts compare by Sales Manager?

The page uses maps and a manager-level comparison to support country and manager exploration. Country order count and country order value should be read together; one does not substitute for the other.

![Global Sales and Manager Drill-Through](assets/dashboard/global_sales_manager_drillthrough.webp)

### 4. Customer Categories & Dormancy Analysis

Answers: How many customer records have no matched order in 2023, and how does that pattern vary by category, gender and country?

The page compares customer counts, zero-order counts and zero-order percentages. “Zero-order” means no order was found in this 2023 file; it does not establish churn, lost customers or marketing-funnel conversion because prior purchase history, site visits and acquisition funnel data are not supplied.

![Customer Categories and Dormancy](assets/dashboard/customer_categories_dormancy.webp)

## Key findings and what they mean

| Finding | Evidence from the supplied data | Business interpretation |
|---|---|---|
| The business finished below its annual target. | Order value: **12,275,890**; assigned target: **12,810,000**; attainment: **95.83%**; net gap: **534,110**. | The business was close to plan, but still missed its assigned goal. Management should locate the specific team and POC shortfalls before applying a broad sales intervention. |
| The net gap hides a larger pool of missed-POC shortfalls. | **55 of 92** POCs were below target. Their combined shortfalls total **1,193,694**; their average shortfall was **21,703.53**. Surpluses from above-target POCs offset part of those missed amounts. | Averages and totals tell different stories. The report's “Sales Shortfall (Missed POCs Only)” measure currently uses `AVERAGEX`, so the displayed value is the average shortfall per missed POC, not the combined shortfall. |
| Team performance is uneven. | Alpha attained **104.72%**. Delta attained **86.55%** and had the largest team-level gap (**310,586**), followed by Beta (**202,863**). | Alpha's over-target result partly offsets gaps elsewhere. Delta and Beta merit the first diagnostic review, followed by checking the drivers for the other below-target teams. |
| November was the strongest month, while December was the weakest by order value. | November: **1,199,069** from 229 orders. December: **915,904** from 208 orders. December order value fell **23.6%** month on month; order count fell **9.2%**. | The order-count fall does not explain the whole revenue decline. Average order value also fell from **5,236.11** to **4,403.38** (about **15.9%**). Review order mix, offer activity and source mix before assigning a cause. |
| Sales are concentrated in the USA. | USA: **4,274,438** from 888 orders, about **34.8%** of total order value. France was next at **1,640,341**. | The USA is the largest market in this dataset. Management can monitor concentration risk while comparing country order value, volume and AOV before allocating resources. |
| Channel order counts are close, but value differs. | Website: 639 orders; WhatsApp: 635; App: 626; Other: 592; Missing: 8. App generated the highest recorded source value (**3,208,935**) and AOV (**5,126.09**). | Website was marginally the most frequent recorded source, but App had higher order value and AOV. Channel decisions should use value and order metrics together, not order count alone. |
| A large group of customer records had no order in 2023. | **1,047 of 2,500** customers had no matched order (**41.88%**). All **500 Category E** customer records had no order. | Category E is the clearest segment for a data-definition and first-purchase investigation. Confirm how Category E was assigned and whether those records represent acquired prospects, eligible customers or another population before proposing a campaign. |
| Zero-order rates differ by gender. | Female: **501 / 1,257 = 39.86%**. Male: **546 / 1,243 = 43.93%**. | The observed zero-order share is lower among female records by about 4.1 percentage points. This is a descriptive difference, not evidence that gender caused purchase behaviour. |

*Monetary amounts are shown as they appear in the supplied report. The source workbook has no currency-code field. Monetary values are therefore shown without asserting that they are USD or another specific currency.*

## Connected business insights

### 1. The sales gap is concentrated, not uniform

The overall 534,110 shortfall is a net result. Missed-POC shortfalls total 1,193,694, while POCs above target provide offsetting surplus. Delta has the lowest team attainment and the largest team-level deficit, with Beta next. This supports a targeted performance review, but not an assumption that coaching alone will solve the gap. Pipeline, territory, lead allocation and target-setting should be examined.

### 2. December's revenue decline has both volume and order-value components

December had fewer orders than November, but the average value per order also declined. A useful follow-up is to decompose the month-over-month change by customer country, order source and team, then test whether a product/offer mix explanation is supported by additional transaction detail. The current workbook does not contain product or promotion fields.

### 3. Country and channel rankings depend on the chosen KPI

The USA leads by both order count and order value. For channels, Website has the most recorded orders by a small margin, while App produces the highest order value and AOV. The best-performing channel depends on whether management values reach, order count or value; profitability and acquisition cost are not available to judge channel efficiency.

### 4. Category E requires definition before action

All 500 Category E customer records are zero-order records. This could represent a genuine first-purchase opportunity, but it could also reflect how the source categories were assigned or how the customer file was assembled. Validate the segment definition and customer eligibility before running campaigns.

## Business recommendations

| Identified issue or opportunity | Recommended action | Expected benefit | How to measure it |
|---|---|---|---|
| Delta and Beta account for large team-level gaps. | Review target gap by Sales POC, manager, country coverage and available pipeline information; agree on targeted coaching or territory actions. | Better focus for sales-management time and clearer accountability. | Team and POC target attainment, absolute target gap and order value trend. |
| December order value declined more than order volume. | Break down monthly AOV and order count by country, Sales POC and order source; compare campaign and offer calendars if available. | A better-supported explanation of the revenue decline and more informed year-end planning. | Monthly sales, order count, AOV and segment-level month-over-month change. |
| Category E has no recorded orders. | Confirm the Category E definition and record eligibility; then test an onboarding or first-order pilot if it is an intended prospect segment. | Evidence on whether a first-purchase intervention is appropriate. | Eligible customer count, first-order rate and cost per converted customer (requires campaign-cost data). |
| The USA contributes the largest share of order value. | Monitor concentration and compare country-level order value, order count and AOV before shifting resources. | More informed market prioritisation. | Country revenue share, orders, AOV and target coverage where targets exist. |
| Eight orders have no order source. | Keep the unknown source explicit; trace the source system and correct upstream capture rather than imputing a channel by default. | More reliable channel reporting. | Missing-source rate and channel-mix stability after correction. |

These are proposed actions, not measured outcomes. The project contains no profit, margin, promotion-cost, campaign-spend, inventory, payment-failure or delivery data, so recommendations should not promise profit increases or operational savings.

## KPI definitions

| KPI | Definition used | Why it matters |
|---|---|---|
| Actual Sales | `SUM(Orders[Order Value])` | Total order value recorded in the file. |
| Total Orders | `DISTINCTCOUNT(Orders[Order ID])` | Counts unique orders, not customer records or product lines. |
| Average Order Value | Actual Sales ÷ Total Orders | Average recorded order value. |
| Total Target | Sum of `Sales Targets[2023 Sales Target]` | Total assigned annual target across the 92 POCs. |
| Target Attainment % | Actual Sales ÷ Total Target | Shows progress against the assigned annual target. |
| Sales Variance | Actual Sales − Total Target | Negative values indicate performance below target. |
| MoM Sales Change % | (Current month sales − prior month sales) ÷ prior month sales | Tracks monthly change; requires a correctly related continuous date table. |
| Zero-Order Customer % | Customer records without a matching 2023 order ÷ total customer records | Describes non-purchase in the supplied year only; it is not a churn rate. |
| Sales Shortfall (Missed POCs Only) | Average of each below-target POC's target minus actual sales in the supplied DAX | The formula in the source document is an **average**, not a total shortfall. Rename the KPI or change the formula if a total is intended. |

## Tools and technologies

- **Microsoft Excel:** source tables for Orders, Customers and Sales Targets.
- **Power Query:** documented preparation steps for empty rows, missing Order Source, manager-name combination and data types.
- **Power BI:** data model, interactive report pages, slicers, maps and KPI visualisations.
- **DAX:** reusable sales, order, target, month-on-month and customer measures.

## Repository structure

```text
ecommerce-orders-analysis-power-bi/
├── README.md
├── data/
│   └── source/
│       └── E_Commerce_Orders.xlsx
├── powerbi/
│   └── E_Commerce_Orders.pbix
├── assets/
│   ├── dashboard/
│   │   ├── executive_overview.webp
│   │   ├── sales_targets_poc_performance.webp
│   │   ├── global_sales_manager_drillthrough.webp
│   │   └── customer_categories_dormancy.webp
│   └── data_model/
│       └── powerbi_relationship_model.webp
├── presentation/
│   └── E_Commerce_Orders_Stakeholder_Presentation.pptx
└── docs/
    ├── DATA_DICTIONARY.md
    ├── DAX_MEASURES.md
    ├── DAX_Measures_Source.docx
    ├── POWER_BI_MODEL_AND_DASHBOARD.md
    └── VALIDATION_AND_LIMITATIONS.md
```

## How to use the project

1. Download the repository or clone it locally.
2. Open `powerbi/E_Commerce_Orders.pbix` in Power BI Desktop.
3. If Power BI asks for a source path, point it to `data/source/E_Commerce_Orders.xlsx` and confirm the three worksheet names: `Orders`, `Customers` and `Sales Targets`.
4. Refresh the model and check that the date table, relationships and slicers behave as expected.
5. Open the screenshots and the stakeholder presentation for a static walkthrough of the report.

The PBIX includes its model data, but a refresh may require the workbook to be available at the expected path.

## Limitations and future improvements

- The source is labelled as a simulated business case in the stakeholder presentation; do not present it as verified company data.
- The workbook does not specify an ISO currency code, even though the dashboard and presentation use `$` formatting.
- There are no product/SKU, product category, quantity, cost, discount, profit, payment, shipping, delivery or inventory fields.
- The one-year window supports within-year purchasing observations, not lifetime value or long-term customer retention analysis.
- Zero-order customers are not necessarily churned or abandoned customers; the dataset has no prior purchase, site-visit or acquisition-funnel history.
- Eight Order Source values are missing and should remain explicitly unknown until the source system is checked.
- The annual target table has no monthly target allocation. Dividing the annual target by 12 assumes an even monthly allocation and should be labelled as an analytical assumption.
- The DAX file's `Sales Shortfall (Missed POCs Only)` uses `AVERAGEX`; the name can be mistaken for a combined shortfall.
- The model diagram appears to use some bidirectional relationships. Review cardinality and filter direction in Power BI Desktop; prefer a clear star-schema design and single-direction dimension-to-fact filtering unless a specific requirement justifies otherwise.
- The visual page titled “Executive Overview (KPIs, Monthly Growth & Channel Mix)” appears to show sales and order count in its monthly combo chart; confirm whether the MoM sales measure is actually plotted or adjust the title/legend.
- The customer page combines average customer age with Delta-team POC count in one visual. Consider separating these unrelated measures or explaining the business question that connects them.

## Author

**Mohammed Muflih PM**  
BBA with Computer Applications, 2024  
GitHub: [muflih007](https://github.com/muflih007)

This is an individual portfolio case study. The dataset provenance has not been independently established, so the findings are presented as analysis of the supplied case study data rather than claims about a named employer or verified operating company.
