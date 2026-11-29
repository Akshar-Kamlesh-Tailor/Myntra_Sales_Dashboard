<div align="center">

<img src="Assets/Myntra-Logo-Eye-Catching-Design-PNG.png" alt="Myntra" width="220">

# 🛍️ Myntra Sales Dashboard

### Product, Brand, City-Tier & Order-Status Analytics — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Cleaning-0078D4)
![DAX](https://img.shields.io/badge/DAX-Measures-742774)
![Data](https://img.shields.io/badge/Data-180K%20Orders-success)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

*Which brands, categories and cities drive Myntra's orders and revenue, and how much of that revenue actually sticks?*

</div>

---

## 📌 Table of Contents

- [🎯 Project Overview](#-project-overview)
- [✨ Features](#-features)
- [🧰 Tech Stack](#-tech-stack)
- [🗂️ Dataset at a Glance](#️-dataset-at-a-glance)
- [🔄 Workflow](#-workflow)
- [🧹 Data Cleaning & Transformation](#-data-cleaning--transformation)
- [🗄️ Data Model](#️-data-model)
- [🖼️ Dashboard Walkthrough](#️-dashboard-walkthrough)
- [🔑 Key Findings](#-key-findings)
- [🚧 Limitations & Honest Notes](#-limitations--honest-notes)
- [🚀 How to Run](#-how-to-run)
- [📂 Repository Structure](#-repository-structure)
- [🔭 Future Improvements](#-future-improvements)
- [👨‍💻 Author](#-author)

---

## 🎯 Project Overview

**Problem:** An e-commerce fashion and beauty retailer needs a quick view of *what sells, where it sells and what happens to the orders*: by brand, category, city tier, product and order status.

**Solution:** A two-page, interactive **Power BI** dashboard built on **180,000 orders (2023–2025)** across **10 brands, 13 categories and 8 cities**, backed by a 2,500-SKU product catalog. Messy source data is cleaned in Power Query before it is modelled and visualised.

> **Net Revenue** = `Gross Merchandise Value − Discount`
> **Total Orders** = `COUNT(Order_ID)`

---

## ✨ Features

- 🧮 **KPI Cards with Trend Sparklines**: Total Orders (**180K**) and Total Revenue (**₹1.19bn**) with area-chart trends
- 🏙️ **City-Tier Analysis**: share of orders and revenue across Tier 1, Tier 2 and Tier 3 cities
- 🏷️ **Brand Performance**: orders and revenue ranking for 10 brands
- 📦 **Category Analysis**: order volume across 13 categories
- 📏 **Size-wise Inventory**: stock distribution across XS, S, M, L and XL
- 🏆 **Top 10 Products by Revenue**: product, brand, category, quantity and net revenue
- 🚚 **Order Status Distribution**: Delivered, Shipped, Cancelled and Returned
- 🎛️ **Interactive Slicers**: filter by Brand, Category and City Tier with *Apply* buttons
- 🧭 **Page Navigation**: custom side-panel buttons to switch pages
- 🎨 **Branded Design**: Myntra logo, custom icons and a consistent purple theme

---

## 🧰 Tech Stack

| Layer | Tools |
|---|---|
| 📊 BI & Visualisation | Microsoft **Power BI Desktop** |
| 🧹 Data Preparation | **Power Query (M)** |
| 🧮 Calculations | **DAX** |
| 📁 Source Data | CSV files (orders, product catalog, web catalog) |
| 🎨 Design Assets | PNG icons and logo |

---

## 🗂️ Dataset at a Glance

| File | Rows | Description |
|---|---|---|
| 📄 `myntra_orders_master.csv` | **180,000** | Master order table; every dashboard KPI reconciles to it |
| ❄️ `myntra_winter_orders.csv` | 45,000 | Seasonal order extract |
| ☀️ `myntra_summer_orders.csv` | 45,000 | Seasonal order extract |
| 🎉 `myntra_festive_orders.csv` | 45,000 | Seasonal order extract |
| 📦 `myntra_product_catalog.csv` | 2,500 | SKU, brand, gender, category, base price, size-wise stock (XS–XL), season |
| 🌐 `myntra_web_catalog.csv` | 2,500 | SKU, web rating and review count |

**Order table columns:** `Order_ID`, `SKU`, `Brand_Name`, `Product_Name`, `Category`, `Gender`, `Order_Date`, `Delivered_Date`, `City`, `City_Tier`, `Order_Status`, `Return_Flag`, `Quantity`, `Selling_Price`, `Gross_Merchandise_Value`, `Discount`, `Net_Revenue`, `Payment_Mode`

---

## 🔄 Workflow

### 1️⃣ End-to-end pipeline

```mermaid
flowchart LR
    A[("📁 CSV files<br/>orders · catalog")] --> B["📥 Power BI<br/>Get Data"]
    B --> C["🧹 Power Query<br/>clean & transform"]
    C --> D["🗄️ Data model<br/>relationships on SKU"]
    D --> E["🧮 DAX & aggregations<br/>orders · revenue"]
    E --> F["📊 Visuals<br/>2-page dashboard"]
    F --> G["🎛️ Slicers & navigation<br/>interactivity"]
    G --> H["🖼️ Screenshots<br/>& README"]

    style A fill:#fde68a,stroke:#b45309,color:#000
    style C fill:#bbf7d0,stroke:#15803d,color:#000
    style D fill:#bfdbfe,stroke:#1d4ed8,color:#000
    style F fill:#fbcfe8,stroke:#be185d,color:#000
```

### 2️⃣ Dashboard design flow

```mermaid
flowchart TD
    S([🚀 Start]) --> L["📥 Load 180K orders<br/>+ product catalog"]
    L --> Q{"❓ Business questions"}
    Q --> Q1["🛒 How many orders?"]
    Q --> Q2["💰 How much revenue?"]
    Q --> Q3["🏙️ Which city tiers lead?"]
    Q --> Q4["🏷️ Which brands & categories sell?"]
    Q --> Q5["🏆 Which products earn most?"]
    Q --> Q6["🚚 What happens to orders?"]
    Q1 & Q2 --> P1["📄 Page 1<br/>Overview"]
    Q3 & Q4 --> P1
    Q5 & Q6 --> P2["📄 Page 2<br/>Product Analysis"]
    P1 & P2 --> R(["✅ Insights"])
```

### 3️⃣ Workflow steps

| Step | Task | Output |
|---|---|---|
| 1️⃣ | Import CSVs with *Get Data → Text/CSV* | Raw tables loaded |
| 2️⃣ | Profile and clean data in Power Query | Standardised brands, typed dates and numbers |
| 3️⃣ | Build relationships between orders and catalog tables | Connected data model |
| 4️⃣ | Create measures and aggregates | Orders, revenue and share calculations |
| 5️⃣ | Design KPI cards and charts | Page 1 and Page 2 visuals |
| 6️⃣ | Add slicers, *Apply* buttons and page navigation | Interactive dashboard |
| 7️⃣ | Export screenshots and document | This README |

---

## 🧹 Data Cleaning & Transformation

Profiling the master order file surfaced a few issues that were handled before reporting:

| 🔍 Issue found | Detail | 🛠️ Fix |
|---|---|---|
| 🏷️ **Inconsistent brand names** | 28 spellings for 10 brands (`" Nike "`, `NIKE`, `Nike`, `US POLO`…): about **4,780 rows** affected | Trim whitespace and standardise casing → **10 clean brands** |
| 📅 **Mixed date formats** | `Order_Date` mixes `YYYY-MM-DD`, `DD-MM-YYYY` and `MM/DD/YYYY` | Parse each format and convert the column to the *Date* type |
| 🔢 **Data types** | Quantities, prices and revenue arrive as text | Convert to *Whole Number* and *Decimal* |
| ✅ **Completeness** | No nulls and no duplicate `Order_ID` in the master file | No row removal needed |
| 🧮 **Revenue integrity** | `Net_Revenue = GMV − Discount` holds for every row (± ₹0.01) | Used as-is |

---

## 🗄️ Data Model

```mermaid
erDiagram
    ORDERS_MASTER }o--|| PRODUCT_CATALOG : "SKU"
    PRODUCT_CATALOG ||--|| WEB_CATALOG : "SKU"

    ORDERS_MASTER {
        string Order_ID PK
        string SKU FK
        string Brand_Name
        string Category
        string City_Tier
        string Order_Status
        int Quantity
        decimal Net_Revenue
    }
    PRODUCT_CATALOG {
        string SKU PK
        string Brand_Name
        string Category
        int XS
        int S
        int M
        int L
        int XL
        string Season
    }
    WEB_CATALOG {
        string SKU PK
        decimal Web_Rating
        int Review_Count
    }
```

---

## 🖼️ Dashboard Walkthrough

### 📄 Page 1 — Overview

<div align="center">
<img src="Screenshots/dashboard_page1_overview.png" alt="Page 1: KPI cards, orders by city tier, category and brand" width="900">
<br><sub><i>KPI cards with trends, Orders by City Tier, Orders by Category, Orders by Brand and Brand / Category / City-Tier slicers</i></sub>
</div>

| Visual | What it shows |
|---|---|
| 🛒 **Total Order** | **180K** orders, with an area-chart trend |
| 💰 **Total Revenue** | **₹1.19bn**, with an area-chart trend |
| 🍩 **Orders by City Tier** | Tier 2 **49.97%** · Tier 1 **37.46%** · Tier 3 **12.57%** |
| 📊 **Orders by Category** | Kids Wear (24K) and School Shoes (22K) lead; Handbags (9K) is lowest |
| 📊 **Orders by Brand** | Nike (19.6K) leads; Levis (17.0K) is lowest, so the range is narrow |
| 🎛️ **Slicers** | Brand · Category · City Tier |

### 📄 Page 2 — Product Analysis

<div align="center">
<img src="Screenshots/dashboard_page2_products.png" alt="Page 2: product distribution, size-wise inventory, brand and city-tier revenue, top products, order status" width="900">
<br><sub><i>Product Distribution, Size-wise Inventory, Brand Performance, City Tier Revenue, Top 10 Products and Order Status</i></sub>
</div>

| Visual | What it shows |
|---|---|
| 🍩 **Product Distribution** | Total products by category (**1,589** products in view) |
| 📏 **Size-wise Inventory** | Stock by size; **M** is highest (≈ 0.50M units), **XL** and **XS** lowest (≈ 0.25M) |
| 🏷️ **Brand Performance (Revenue)** | Nike ≈ ₹0.13bn, followed by Puma, HRX, US Polo and H&M |
| 🏙️ **City Tier Analysis (Revenue)** | Tier 2 ₹0.59bn · Tier 1 ₹0.45bn · Tier 3 ₹0.15bn |
| 🏆 **Top 10 Products by Revenue** | Led by *Heels Product 174* (Campus) at ≈ ₹22.95 lakh |
| 🚚 **Order Status Distribution** | Cancelled 25.05% · Shipped 25% · Returned 24.97% · Delivered 24.97% |

---

## 🔑 Key Findings

| 🏆 Insight | Result |
|---|---|
| Total orders | **180,000** |
| Total net revenue | **≈ ₹1.19 billion** (gross ≈ ₹1.44bn; discounts ≈ ₹253M, about **17.5%** of GMV) |
| Strongest city tier | **Tier 2**: ~50% of orders and ≈ ₹0.59bn revenue |
| Weakest city tier | **Tier 3**: ~12.6% of orders and ≈ ₹0.15bn revenue |
| Top categories by orders | **Kids Wear** (24K) and **School Shoes** (22K) |
| Lowest category by orders | **Handbags** (9K) |
| Top brand | **Nike**: ≈ 19.6K orders and the highest revenue (≈ ₹0.13bn) |
| Brand spread | All 10 brands fall within ~17.0K–19.6K orders, so there is **no dominant brand** |
| Order outcomes | Orders split almost evenly across all four statuses, **~25% each** |
| Payment mix | Evenly split across Debit Card, Credit Card, Wallet, COD and UPI (~20% each) |

---

## 🚧 Limitations & Honest Notes

Good analysis states what it *doesn't* show:

- 🔸 **Revenue includes cancelled and returned orders.** Cancelled (~₹298M) and Returned (~₹297M) orders account for roughly **half of the ₹1.19bn**. Revenue from Delivered orders alone is about ₹297M, so *realised* revenue is far lower than the headline figure.
- 🔸 **Mixed date formats can distort time trends.** The raw `Order_Date` column mixes three formats. Confirm the column is typed as *Date* before reading the sharp step-down in the Page 1 trend lines as a business decline.
- 🔸 **A small number of date anomalies.** Roughly 500 rows have a delivery date earlier than the order date once dates are parsed.
- 🔸 **Evenly distributed categories** (statuses, payment modes, brands) suggest the data is **synthetic**, so treat findings as a demonstration of method rather than real market behaviour.
- 🔸 **Currency** is displayed in ₹ using Indian digit grouping on the table visual (lakh / crore style).

---

## 🚀 How to Run

1. 📥 Clone or download this repository.
2. 📂 Keep the folder structure unchanged (`Data/`, `Assets/`, `Screenshots/`).
3. 🖱️ Open `Myntra_Sales_Dashboard.pbix` in **Power BI Desktop**.
4. 🔗 If prompted, update the data source path: **Home → Transform data → Data source settings → Change Source**, and point to the `Data/` folder.
5. 🔄 Click **Refresh** to reload the data.
6. 🎛️ Use the slicers, then click **Apply**, to explore the dashboard.

---

## 📂 Repository Structure

```text
📦 Myntra-Sales-Dashboard
 ┣ 📊 Myntra_Sales_Dashboard.pbix             # Power BI report (2 pages)
 ┣ 📘 README.md                               # Project documentation
 ┣ 📁 Data/
 ┃  ┣ myntra_orders_master.csv                # 180,000 orders
 ┃  ┣ myntra_winter_orders.csv                # 45,000 rows
 ┃  ┣ myntra_summer_orders.csv                # 45,000 rows
 ┃  ┣ myntra_festive_orders.csv               # 45,000 rows
 ┃  ┣ myntra_product_catalog.csv              # 2,500 SKUs
 ┃  ┗ myntra_web_catalog.csv                  # ratings & reviews
 ┣ 📁 Assets/
 ┃  ┣ Myntra-Logo-Eye-Catching-Design-PNG.png
 ┃  ┣ delivery-box.png
 ┃  ┣ rupee.png
 ┃  ┗ shopping-cart.png
 ┗ 📁 Screenshots/
    ┣ dashboard_page1_overview.png            # Page 1
    ┗ dashboard_page2_products.png            # Page 2
```

---

## 🔭 Future Improvements

- [ ] 💸 Add a **Realised Revenue** measure (Delivered + Shipped only) beside the headline revenue
- [ ] 🔁 Add **Return Rate** and **Cancellation Rate** KPIs
- [ ] 📅 Add a proper **Date table** with Year / Quarter / Month slicers
- [ ] 🌦️ Compare **seasonal performance** (Winter, Summer, Festive)
- [ ] ⭐ Join `myntra_web_catalog` to analyse **ratings vs. revenue**
- [ ] 💳 Add a **Payment Mode** analysis page
- [ ] 🔎 Add drill-through from product to order level

---

## 👨‍💻 Author

**Akshar Tailor**

---

<div align="center">

⭐ *If you found this project useful, consider giving it a star!*

</div>
