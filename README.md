# Superstore Sales Analysis with Excel Pivot Tables
## Key takeaway:

Discounts above 20% are linked to about $135K in losses, and two product groups, Tables and Bookcases, lose money outright. Technology products (Copiers, Phones, Accessories) drive most of the profit, and the West and East regions together earn about 70% of the total $286K.

## Project Overview
The goal of this project is to answer five business questions with pivot tables and turn the results into practical recommendations.

- **Tool used:** Microsoft Excel (Pivot Tables, Value Field Settings, Grouping)
- **Dataset:** Superstore sales data (9,994 order lines, United States)
- **Total sales:** about $2.30M
- **Total profit:** about $286K

## Dataset
Data Preparation and Quality Checks

Before analysis, I checked the dataset for common quality problems:

| Check |	Result
|---|---|
| Duplicate rows |	None found |
| Blank cells |	None found |
| Inconsistent text (Segment, Region, Category, State) |	None found |
| Data types (Sales, Quantity, Discount, Profit) |	All numeric, no errors

No values were changed. The dataset contains 9,994 order lines.

## Workbook preparation

1. Converted the data range to an Excel Table (Ctrl+T).
2. Adjusted column widths so all names and values are fully visible.
3. Added a “Superstore” page header and set the print area so all columns fit one page width.

Each row is one order line. The dataset has 14 columns:

| Column | Description |
|---|---|
| S/N | Row number |
| Ship Mode | Shipping method (Standard, Second Class, First Class, Same Day) |
| Segment | Customer segment (Consumer, Corporate, Home Office) |
| Country, City, State, Postal Code | Delivery location |
| Region | East, West, Central or South |
| Category, Sub-Category | Product group (Furniture, Office Supplies, Technology) and its sub-types |
| Sales | Sales amount in USD |
| Quantity | Units sold |
| Discount | Discount applied (0 = none, 0.2 = 20%) |
| Profit | Profit in USD (negative = a loss) |

**Note:** The dataset has no order date, so no time-based trends were analysed.

## Questions and Findings

### 1. Which region generates the most sales and profit?

| Region | Sales | Profit |
|---|---|---|
| West | $725K | $108K |
| East | $679K | $92K |
| Central | $501K | $40K |
| South | $392K | $47K |

![Sales and Profit by region](https://github.com/bolaworld/Superstore/blob/main/images/Capture.JPG)

**Finding:** The West leads on both sales and profit. Central sells more than South but earns less profit.

### 2. Which categories and sub-categories are most and least profitable?

- **Most profitable:** Copiers ($55.6K), Phones ($44.5K) and Accessories ($41.9K).
- **Loss-making:** Tables (-$17.7K), Bookcases (-$3.5K) and Supplies (-$1.2K).

![Category and Sub-Category that are the most profitable, and the ones that lose money](https://github.com/bolaworld/Superstore/blob/main/images/Capture1.JPG)

**Finding:** Technology products drive most of the profit, while Tables and Bookcases lose money.

### 3. Which customer segment buys the most?

| Segment | Sales | Profit | Average sale per order line |
|---|---|---|---|
| Consumer | $1.16M | $134K | $224 |
| Corporate | $706K | $92K | $234 |
| Home Office | $430K | $60K | $241 |

![Customer Segment (Consumer, Corporate, Home Office) that buys the most, 
and the average sale per order line](https://github.com/bolaworld/Superstore/blob/main/images/Capture2.JPG)

**Finding:** Consumers bring in the most revenue overall, but Home Office and Corporate customers spend more per order line.

### 4. How does discount level affect profit?

| Discount band | Order lines | Profit |
|---|---|---|
| No discount | 4,798 | $321.0K |
| Up to 20% | 3,803 | $100.8K |
| 21% to 40% | 460 | -$35.8K |
| Over 40% | 933 | -$99.6K |

**Finding:** Heavy discounts are linked to the largest losses. Orders discounted by more than 20% lost about $135K in total.

### 5. Which states have the highest sales, and are they profitable?

| State | Sales | Profit |
|---|---|---|
| California | $455K | $75.4K |
| New York | $311K | $74.0K |
| Texas | $170K | -$25.7K |
| Washington | $139K | $33.4K |
| Pennsylvania | $117K | -$15.6K |
| Florida | $89K | -$3.4K |

**Finding:** California and New York are strong on both sales and profit. Texas, Pennsylvania and Florida sell a lot but lose money.

## Recommendations

1. **Cap discounts at around 20%.** Deeper discounts turn profitable sales into losses.
2. **As an illustration, if orders discounted above 20% had at least broken even, total profit would have been roughly $135K higher, which is about a 47% increase.**
3. **Check whether discounting is behind the losses on Tables and Bookcases.** 
4. **Grow Technology sales.** Copiers, phones, and Accessories are the main profit drivers.
5. **Focus on the West and East regions,** which earn the most profit.
6. **Investigate Texas, Pennsylvania, and Florida.** Check whether heavy discounting or product mix is causing the losses there.

## How to Use This Workbook

1. Download the Excel file from this repository.
2. Open it in Microsoft Excel.
3. Go to the pivot table sheets to see the analysis for each question.

## Repository Contents

```
├── Superstore_Dataset.xlsx   # Data and pivot tables
└── README.md                        # Project description
```

## Author

Bola Davies John, aspiring data analyst. Feedback and suggestions are welcome.

bolaworld@gmail.com
