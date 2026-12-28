# DAX measures reference

The expressions below are transcribed from the supplied `DAX measures.docx`. They describe the formulas provided for this project; they have not all been independently re-authored or tested in a live Power BI Desktop session.

## Core revenue, order and target measures

```dax
Actual Sales = SUM ( Orders[Order Value] )

Total Orders = DISTINCTCOUNT ( Orders[Order ID] )

Avg Order Value = DIVIDE ( [Actual Sales], [Total Orders], 0 )

Total Target = SUM ( 'Sales Targets'[2023 Sales Target] )

Monthly Target = DIVIDE ( [Total Target], 12, 0 )

Sales Variance = [Actual Sales] - [Total Target]

Target Attainment % = DIVIDE ( [Actual Sales], [Total Target], 0 )
```

`Monthly Target` divides the annual total by 12. This is an equal monthly allocation assumption, not a source-provided monthly target.

## Share and monthly movement

```dax
% of Total Sales =
DIVIDE (
    [Actual Sales],
    CALCULATE ( [Actual Sales], ALLSELECTED () ),
    0
)

MoM Sales Change % =
VAR CurrentSales = [Actual Sales]
VAR PrevMonthSales =
    CALCULATE (
        [Actual Sales],
        DATEADD ( Dim_Date[Date], -1, MONTH )
    )
RETURN
    DIVIDE ( CurrentSales - PrevMonthSales, PrevMonthSales )
```

The month-on-month measure depends on a continuous, correctly related date table. The `% of Total Sales` measure should be tested under the report's slicers and visual groupings to confirm that the denominator reflects the intended selected total.

## Missed-POC shortfall

```dax
Sales Shortfall (Missed POCs Only) =
VAR POCSummary =
    ADDCOLUMNS (
        SUMMARIZE ( 'Sales Targets', 'Sales Targets'[Sales POC] ),
        "@Target", CALCULATE ( SUM ( 'Sales Targets'[2023 Sales Target] ) ),
        "@Actual", CALCULATE ( [Actual Sales] )
    )
VAR MissedOnly =
    FILTER ( POCSummary, [@Actual] < [@Target] )
RETURN
    AVERAGEX ( MissedOnly, [@Target] - [@Actual] )
```

**Important interpretation:** `AVERAGEX` returns the average shortfall among missed POCs, not the combined shortfall. In the supplied dataset, this measure returns approximately **21,703.53**. The sum of shortfalls across all 55 missed POCs is **1,193,694**. Keep the current name only if the KPI is explicitly labelled “Average shortfall per missed POC”; otherwise change the aggregation to a sum.

## Target status

```dax
Target Status Bucket =
VAR ActualVal = [Actual Sales]
VAR TargetVal = [Total Target]
RETURN
    SWITCH (
        TRUE (),
        TargetVal = 0, "No Target",
        ActualVal < TargetVal, "Target Not Met",
        ActualVal = TargetVal, "Target Met",
        "Exceeded Target"
    )
```

The supplied DAX document also references customer measures (for total customers, customers with orders and zero-order customers) in the report, but does not provide their complete expressions. Include their final formulas in a future DAX reference so another analyst can reproduce the full report.
