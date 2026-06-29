# ITC 6050 Week 4 Lab - Warehousing ELT

## Grain of `fct_orders`

One row in `analytics.fct_orders` represents one order line item, matching the grain of `shop.order_item`.

## `dim_date` Concept Check

A pre-built date dimension is often better than computing date parts in every query because it centralizes calendar logic once and makes all downstream reporting use the same definitions. It also lets analysts join to ready-made attributes like month name, quarter, weekday, weekend flag, and future fiscal or holiday logic without repeating date expressions in every query.

## Degenerate Dimension Concept Check

Keeping `order_status` directly in `fct_orders` is valid when the value is a small, simple business label with no extra descriptive attributes and no separate lifecycle metadata. I would move it to its own dimension table if statuses needed attributes such as sort order, terminal flag, workflow group, translations, audit rules, or a controlled status hierarchy.

## Q1-Q3 Output

```text
Q1 first 5 rows:
 year | month | month_name | orders |  revenue   
------+-------+------------+--------+------------
 2024 |     6 | June       |   3790 | 5990190.46
 2024 |     7 | July       |   4275 | 6679063.40
 2024 |     8 | August     |   4379 | 6909319.89
 2024 |     9 | September  |   4002 | 6357329.07
 2024 |    10 | October    |   4135 | 6481561.66
(5 rows)

Q2 full results:
  category   | total_units |  revenue   
-------------+-------------+------------
 Category 44 |       30388 | 3229547.81
 Category 36 |       30300 | 3210293.16
 Category 1  |       30069 | 3207132.25
 Category 34 |       30116 | 3193065.28
 Category 40 |       30052 | 3189487.09
 Category 50 |       29920 | 3180570.32
 Category 17 |       30072 | 3178061.26
 Category 8  |       30066 | 3177827.13
 Category 18 |       30086 | 3175533.11
 Category 4  |       29973 | 3172924.91
(10 rows)

Q3 full results:
 is_weekend | orders |   revenue    |    avg_line_value    
------------+--------+--------------+----------------------
 f          |  71610 | 112987410.40 | 315.5632185448959643
 t          |  28390 |  44759319.02 | 315.3174992603029236
(2 rows)
```

## OLTP vs. OLAP Query Comparison

The star-schema Q1 query is clearer than the equivalent OLTP query because the fact table already contains line-level revenue and the date table already exposes year, month, and month name. Analytical schemas trade more write-time transformation work for simpler read-time queries, so recurring business questions can be answered with fewer joins, fewer repeated calculations, and more consistent definitions.

## dbt Materialization Trade-Off

For a staging model on 500K rows, `materialized: view` keeps storage usage low and always reflects the latest source data, but each query has to recompute the staging transformation. `materialized: table` uses more storage and must be rebuilt, but downstream queries can be faster because casts, filters, and derived columns are already persisted. I would switch staging to a table if the model became a repeated performance bottleneck, if many downstream models depended on it, or if source data changed on a predictable batch schedule.

## dbt Run and Test Summary

```text
dbt run:
Completed successfully
Done. PASS=1 WARN=0 ERROR=0 SKIP=0 NO-OP=0 REUSED=0 TOTAL=1

dbt test:
Completed successfully
Done. PASS=5 WARN=0 ERROR=0 SKIP=0 NO-OP=0 REUSED=0 TOTAL=5
```
