# Interactive Sales & Operations Dashboard

A clean, single-page interactive dashboard that brings together KPIs, a monthly trend, a category comparison and a regional breakdown, with filters so anyone can explore the data for quick decision-making.

**Author:** Ayotomide Gbadamosi
**Tool:** _Power BI / Tableau (keep the one you used)_
**Data:** Superstore sales, 2015 to 2018

---

## Dashboard preview
![Dashboard overview](Images/Interactive%20Dashboard.jpeg) 


## What the dashboard shows
**KPI cards**

| KPI | Value (all data) | How it is calculated |
|---|---|---|
| Total Sales | **$795,066** | Sum of `Sales` |
| Total Profit | **$104,313** | Sum of `Profit` |
| Total Orders | **2,290** | Distinct count of `Order ID` |
| Average Order Value | **$347.19** | Total Sales / Total Orders |

**Visuals**
- **Monthly trend line:** sales over time, showing growth and seasonality.
- **Category bar chart:** sales and profit for Furniture, Office Supplies and Technology.
- **Regional breakdown:** Central, East, South and West compared.

**Interactive filters (slicers)**
- **Date** (year / month range)
- **Region** (Central, East, South, West)
- **Category** (Furniture, Office Supplies, Technology)

Every KPI card and chart updates when a filter is changed.

### Filter examples
| Screenshot | What it shows |
|---|---|
| ![](screenshots/02_filter_year_2018.png) | Date filter set to 2018 |
| ![](screenshots/03_filter_region_west.png) | Region filter set to West |
| ![](screenshots/04_filter_west_technology.png) | Region West and Category Technology together |

## Key takeaways
1. **Healthy overall performance:** $795,066 in sales and $104,313 in profit, a **13.1% profit margin**, across 2,290 orders.
2. **Strong recent growth:** 2018 sales were **$263,161, up 33% on 2017**. 2016 was the only year that fell (about -11%).
3. **Growth is coming from more orders, not bigger ones:** orders rose from 462 (2015) to 791 (2018), while the average order value slipped from **$382 to $333** and the margin from **13.8% to 12.3%**.
4. **Sales are seasonal:** **51% of sales fall between September and December**. November is the peak month ($145,554 across all years) and February the weakest ($21,968).
5. **Technology is the profit engine:** 41% of sales but **57% of profit**, at an 18.1% margin. **Furniture** is the weak spot: the second-largest category by sales but only a **4.7% margin**.
6. **East sells the most but keeps the least:** East has the highest sales ($247,521, 31% of the total) but the lowest margin (**11.3%**). **South** has the best margin (**16.7%**) and a high average order value ($435). **West** has the most orders (753).
7. **Operations:** orders take **4.0 days on average** to ship. Standard Class makes up about 61% of order lines and takes about 5 days.

## Recommendations
- Review pricing and discounts on **Furniture** to lift its margin.
- Prepare stock and campaigns ahead of the **September to December** peak.
- Investigate **East region** costs and discounting.
- Work to raise **average order value** (bundles and upsells) now that order volume is growing.

## Dataset
`data/Superstore_Sales_Dashboard_Data.csv` holds **2,985 rows** with no missing values, covering **4 Jan 2015 to 30 Dec 2018**.

| Field | Description |
|---|---|
| Order Date, Ship Date | Dates the order was placed and shipped |
| Region, State, City | Where the order was shipped |
| Category, Sub-Category | Product grouping |
| Order ID | Order number (one order can have several rows) |
| Quantity, Sales, Profit | Units sold, revenue and profit in US dollars |
| Customer, Segment, Product | Who bought what |
| Order Year, Quarter, Month, Days to Ship | Helper columns built from the dates |

## Repository structure
```
superstore-sales-operations-dashboard/
|-- README.md
|-- data/
|   `-- Superstore_Sales_Dashboard_Data.csv
|-- dashboard/
|   `-- (your dashboard file: .pbix for Power BI or .twbx for Tableau)
`-- screenshots/
    |-- 01_dashboard_overview.png
    |-- 02_filter_year_2018.png
    |-- 03_filter_region_west.png
    `-- 04_filter_west_technology.png
```

## How to open it
1. Download the dashboard file from the `dashboard` folder.
2. Open it in **Power BI Desktop** (`.pbix`) or **Tableau Desktop / Tableau Public** (`.twbx`).
3. Use the **Date, Region and Category** slicers to explore the data.

## Author
Ayotomide Gbadamosi
