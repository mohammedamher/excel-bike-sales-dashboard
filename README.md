# Bike Sales Dashboard (Excel)

Data cleaning, pivot table analysis and an interactive dashboard on customer data, exploring who buys bikes. Built as a guided project from the **Data Analyst Bootcamp** by Alex Freberg (Alex The Analyst) on YouTube.

![Dashboard](images/dashboard.png)

## Workbook structure
| Sheet | Contents |
|---|---|
| `bike_buyers` | Raw data: 1,026 rows, 13 columns |
| `Working Sheet` | Cleaned data: 1,000 rows, 14 columns |
| `Pivot Table` | Pivot tables and their charts |
| `Dashboard` | Three charts with slicers |

## Data cleaning
1. Removed 26 duplicate rows.
2. Used Find and Replace, column by column: `M`/`F` to `Male`/`Female`, and `M`/`S` to `Married`/`Single`.
3. Relabelled `10+ Miles` as `More than 10 Miles` in Commute Distance.
4. Added an `Age Brackets` column with a nested `IF`:

```excel
=IF(L2>54,"Old",IF(L2>=31,"Middle Age",IF(L2<31,"Adolescent","Invalid")))
```

| Bracket | Ages |
|---|---|
| Adolescent | under 31 (youngest in the data is 25) |
| Middle Age | 31 to 54 |
| Old | 55 and over |

## Analysis
- Average income by gender and bike purchase
- Bike purchases by commute distance
- Bike purchases by age bracket

The dashboard slicers filter by **Marital Status**, **Region** and **Education**.

## Key findings
Overall, 481 of 1,000 customers (48.1%) bought a bike.

**Income:** buyers earn more on average than non-buyers.

| Gender | Did not buy | Bought |
|---|---|---|
| Female | 53,440 | 55,774 |
| Male | 56,208 | 60,124 |

**Commute distance:**

| Commute | Buyers / customers | Purchase rate |
|---|---|---|
| 0-1 Miles | 200 / 366 | 54.6% |
| 1-2 Miles | 77 / 169 | 45.6% |
| 2-5 Miles | 95 / 162 | 58.6% |
| 5-10 Miles | 76 / 192 | 39.6% |
| More than 10 Miles | 33 / 111 | 29.7% |

**Age:**

| Bracket | Buyers / customers | Purchase rate |
|---|---|---|
| Adolescent | 39 / 110 | 35.5% |
| Middle Age | 383 / 701 | 54.6% |
| Old | 59 / 189 | 31.2% |

These are associations in this dataset and do not show what causes a purchase.

## Skills used
Remove Duplicates, Find and Replace, nested IF, pivot tables, pivot charts, slicers, dashboard layout.

## How to use
Download `Bike_Sales_Dashboard.xlsx`, open it in desktop Excel, go to the `Dashboard` sheet and click the slicers.

## Credit
Project and dataset from Alex Freberg's Data Analyst Bootcamp.
