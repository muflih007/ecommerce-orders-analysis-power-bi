# Power BI model and dashboard notes

## Report pages verified from the PBIX

The uploaded PBIX contains four visible report pages and one hidden tooltip page.

| Page | Main elements | Main business question |
|---|---|---|
| Executive Overview | Sales, target, attainment, variance and order cards; monthly sales/order trend; team attainment table; country and source mix | What is the overall performance and where does the year look different? |
| Sales Targets/performance | POC target buckets; team actual vs target; manager target, actual and completion; AOV and variance cards | Which teams and POCs need a performance review? |
| Global Sales/manager info | Country/team map; order volume and AOV map; customer-with-orders vs total-orders manager comparison | Where is order value concentrated and how do managers/countries compare? |
| Customer Category/Gender | Customer and zero-order cards; category/gender matrix and charts; category revenue; age/POC comparison | Which segments have no order record and how does purchase activity vary? |
| SM Sales by Country (hidden tooltip) | Country and Sales Manager drillthrough context | Adds manager-by-country detail to tooltip/drill-through interactions. |

## Model tables shown

The model diagram shows these data tables:

- `Orders`
- `Customers`
- `Dim_Date`
- `Sales Targets`
- `Sales Manager Target Completion`

It also shows three measure home tables: `Core Revenue, Order & Target Measures`, `Customer & Zero-Order Measures` and `Advanced Target Gap`.

The intended main joins are Orders to Customers by Customer ID, Orders to Dim_Date by Order Date, and Orders to Sales Targets by Sales POC. Sales Manager Target Completion appears to summarise manager-level sales and target completion.

The screenshot shows bidirectional filter indicators on some relationships. Verify the exact cardinalities and filter directions in Power BI Desktop. Prefer a clear star-schema structure and single-direction filtering from dimensions to fact tables unless a specific calculation requires bidirectional behaviour. Avoid ambiguous filter paths between Orders, Sales Targets and manager summaries.

## Visual and usability review

Strengths:
- Consistent colour palette and page headings.
- Clear page-level separation between executive performance, sales execution, country/manager and customer views.
- Useful slicers for quarter, team, country, manager, target status, gender and customer category.
- Mix of cards, tables, maps, category charts and drill-through/tooltip support.

Improvements before calling the report final:
1. Format exact counts so 2,500 Orders and 2,500 Customers are not rounded to `3K`; customers with orders and zero-order customers should show 1,453 and 1,047 or suitably precise `1.45K` / `1.05K` values.
2. Format the missed-POC shortfall card as a rounded average, or change the measure to the total shortfall and label it accordingly.
3. The Executive Overview heading mentions monthly growth, but its screenshot legend appears to show Actual Sales and Total Orders. Confirm whether `MoM Sales Change %` is actually plotted; otherwise correct the title or add the measure.
4. The customer page combines Average Customer Age with Delta Team POC Count by category. Consider separating these unrelated measures into two visuals or state the business question connecting them.
5. Country labels overlap in the map view, especially across Europe. Consider a sorted country table/bar chart alongside the map for precise comparisons.
6. The Sales Manager performance visual uses many rotated labels. Add a Top/Bottom N filter or a detail table for readable manager comparison.
7. The model appears to use bidirectional filters in places. Validate whether they are needed, particularly for target calculations and customer counts.
