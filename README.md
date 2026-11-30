# 📊 Sales Dashboard — Power BI

An interactive **Power BI** sales dashboard built on a **3M+ row** sales dataset stored in **SQL Server**. It tracks gross sales, discounts, net sales and quantity sold across product categories, years and cities in Egypt.

![Sales Dashboard](images/dashboard.png)

---

## 📌 Headline Numbers (full dataset)

| Gross Sales | Discount Value | Net Sales | Quantity Sold |
|:---:|:---:|:---:|:---:|
| **$217.6M** | **$27.2M** | **$190.4M** | **6M** |

---

## 🔎 What the Dashboard Shows

| Visual | Type | Purpose |
|---|---|---|
| KPI cards | Card | Gross Sales, Discount Value, Net Sales, Quantity |
| Net Sales by Category | Funnel | Which product categories drive revenue |
| Net Sales by Year | Line chart | Yearly sales trend (2016 – 2018) |
| Net Sales by City | Map | Geographic distribution of sales across 7 cities |
| Net Sales by Year and City | Ribbon chart | How each city's rank changes year over year |
| Year range slicer | Slicer (Between) | Filter the whole report by year range |
| Category slicer | Slicer (Dropdown) | Filter the whole report by product category |

### Key findings

- **Bikes dominate**: $148.1M of $190.4M net sales (~78%), followed by Clothing ($22.6M), Accessories ($12.1M) and Components ($7.5M).
- **Sales are flat year over year**: $63.38M (2016), $63.55M (2017), $63.47M (2018).
- **Discounts cost ~12.5%** of gross sales ($27.2M of $217.6M).

---

## 🗂️ Data Model

Star schema with one fact table and two dimension tables, plus a measures table.

```
        Product (dim)                Location (dim)
        ProductID  ──┐          ┌──  CityCode
        ProductName  │          │    City
        Category     ▼          ▼
        Price      SalesT (fact)
                   ProductID · CityCode · Date · Quantity · Discount
```

**Relationships** (many-to-one, single direction):

- `SalesT[ProductID]` → `Product[ProductID]`
- `SalesT[CityCode]` → `Location[CityCode]`

### Tables

| Table | Rows | Columns |
|---|---|---|
| `SalesT` | 3M+ | `ProductID`, `CityCode`, `Date`, `Quantity`, `Discount` |
| `Product` | 25 | `ProductID`, `ProductName`, `Category`, `Price` |
| `Location` | 7 | `City`, `CityCode` |

- **Categories:** Accessories, Bikes, Clothing, Components
- **Cities:** Alexandria, Cairo, Giza, Ismailia, Luxor, Port Said, Sharm El Sheikh

---

## 🧮 DAX Measures

```DAX
Gross Sales = SUMX(SalesT, SalesT[Quantity] * RELATED('Product'[Price]))

Dic Value   = SUMX(SalesT, SalesT[Discount] * SalesT[Quantity] * RELATED('Product'[Price]))

Net Sales   = [Gross Sales] - [Dic Value]

Quantity_   = SUM(SalesT[Quantity])
```

---

## 🧹 Data Preparation (Power Query)

Data is loaded from SQL Server (`localhost` / `SalesDB`, schema `dbo`) and cleaned in Power Query:

- **Location** — trimmed and cleaned `City`, proper-cased it, and removed duplicate `CityCode` rows.
- **Product** — trimmed, cleaned and proper-cased `ProductName` and `Category`, and set `Price` to a currency type.
- **SalesT** — removed unused navigation columns and set proper types (`Date` → date, `Quantity` → whole number, `Discount` → percentage).

---

## 📁 Repository Contents

```
├── Sales_Dashboard.pbix     # Power BI report
├── Sample_Data.xlsx         # Sample of the data (see note below)
├── images/
│   └── dashboard.png        # Dashboard screenshot
└── README.md
```

> ### ⚠️ About the sample data
> The original dataset has **3M+ rows** and lives in a SQL Server database, which is too large for GitHub.
> `Sample_Data.xlsx` contains **~1M rows** (the Excel row limit) and covers **2017 only**, so totals computed from it will **not** match the dashboard numbers above, which come from the full data (2016 – 2018).
> The workbook has three sheets: `SalesT`, `Product`, `Location`.

---

## 🚀 How to Use

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open `Sales_Dashboard.pbix`. The report opens with the data already loaded, so you can explore it right away.
3. **Don't click Refresh** unless you have the `SalesDB` database on `localhost`, because the report is connected to it and the refresh will fail otherwise.

**To rebuild the report on the sample data instead:**

1. Go to **Transform data → Data source settings** (or edit each query's `Source` step).
2. Point the `SalesT`, `Product` and `Location` queries to the matching sheets in `Sample_Data.xlsx`.
3. Keep the relationships and DAX measures as they are, then click **Close & Apply**.

---

## 🛠️ Tools & Skills

`Power BI` · `DAX` · `Power Query (M)` · `SQL Server` · `Data Modeling (Star Schema)` · `Data Cleaning` · `Data Visualization`

---

## 👤 Author

**Hassan**
