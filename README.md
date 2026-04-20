# Superstore Dashboard Project

> A Power BI dashboard project built with `.pbip` structure for version control and collaboration.

Video Demo:

[![Watch Demo](https://img.youtube.com/vi/PjAXkZimNTo/1.jpg)](https://www.youtube.com/watch?v=PjAXkZimNTo)

[Watch demo video](https://youtu.be/PjAXkZimNTo) (59 seconds)



---

## 1. Project Overview

This project delivers executive-level insights **into quarterly sales performance**, designed to support data-driven decision-making across key business dimensions, including regional performance, product categories, customer segmentation, and financial strategy.

The underlying dataset is the well-known **Superstore** dataset, a fictional retail company's transactional sales data. It covers revenue, quantity, profit, and shipping across multiple regions, categories, and customer segments.

> You can find the dataset on platforms like [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

---

## 2. Dashboard Snapshot

| Field | Value |
|---|---|
| **Report Name** | `superstore_dashboard_project` |
| **Current Version** | `v1.0.0` |
| **Status** | `Published` |

### Preview

**Executive Overview** — Quarterly Sales Performance

![Executive Overview](./assets/preview_executive_overview.png)

**Regional Sales** — West Region Breakdown

![Regional Sales](./assets/preview_regional_sales.png)

---

## 3. Report Pages & Navigation

| # | Page | Purpose |
|---|---|---|
| 1 | **Executive Overview** | Top-level KPIs: total sales, profit, and a Sales × Profitability matrix across segments and categories |
| 2 | **Regional Breakdown** | Drill-down by region — sales, profit, order count, AOV, and top cities |


*Other pages (not included in v1.0.0) will cover:*
*- Product category performance*
*- Customer segmentation analysis*
*- Strategic & financial insights (margin analysis, growth trends, etc.)*

<!-- | 3 | **Category Breakdown** | Product category and sub-category performance analysis |
| 4 | **Customer Segmentation** | Behavior and value analysis across Consumer, Corporate, and Home Office segments |
| 5 | **Strategic & Financial** | Margin analysis, growth trends, and forward-looking financial insights | -->

### Global Filters / Slicers

- **Quarter** — Filter all pages by quarter (e.g. `2026-Q3`)
- **Country/Market** — Filter by geography (e.g. `US` or `CA`)
- **Region** — Available on the Regional Sales page (e.g. `West`, `East`, `Central`, `South`)

---

## 4. Data Sources

The project uses the **Superstore** dataset. A flat, single-table CSV source containing transactional sales records for a fictional US-based retail company.

| Field Group | Examples |
|---|---|
| Order info | `Order ID`, `Order Date`, `Ship Date`, `Ship Mode` |
| Geography | `Region`, `State`, `City` |
| Product | `Category`, `Sub-Category`, `Product Name` |
| Financials | `Sales`, `Quantity`, `Discount`, `Profit` |
| Customer | `Customer ID`, `Customer Name`, `Segment` |

---

## 5. Semantic Model

As the source is a single flat table, no complex relational model was designed. Data is imported directly into Power BI with minimal transformation — the primary addition being a dedicated **Date dimension** for time-based analysis.

### Fact Table

- **`Sales`** — Core transactional table containing revenue, quantity, discount, and profit at the order-line level.

### Dimension Tables

- **`Date`** — Generated date dimension enabling quarter, month, and year slicing.

### Key Measures

All DAX measures are defined in:
    [DAX Measures](./superstore_dashboard_project.SemanticModel/definition/tables/_measures.tmdl)


---

## 6. Design & Theme

The visual theme is defined in `Superstore_Theme_Jandaghian_final.json` and applied consistently across all report pages.

**Theme Colors (Core):**

- <span style="display:inline-block;width:14px;height:14px;background:#F5F7FA;border:1px solid #ccc;border-radius:3px;vertical-align:middle;"></span> Page Background (`#F5F7FA`)
- <span style="display:inline-block;width:14px;height:14px;background:#E6E6E6;border:1px solid #ccc;border-radius:3px;vertical-align:middle;"></span> Page Outspace (`#E6E6E6`)
- <span style="display:inline-block;width:14px;height:14px;background:#1A1A1A;border:1px solid #ccc;border-radius:3px;vertical-align:middle;"></span> Primary Text (`#1A1A1A`)
- <span style="display:inline-block;width:14px;height:14px;background:#38B64B;border-radius:3px;vertical-align:middle;"></span> Good / Positive (`#38B64B`)
- <span style="display:inline-block;width:14px;height:14px;background:#EE1C25;border-radius:3px;vertical-align:middle;"></span> Bad / Negative (`#EE1C25`)
- <span style="display:inline-block;width:14px;height:14px;background:#949599;border-radius:3px;vertical-align:middle;"></span> Neutral (`#949599`)
- <span style="display:inline-block;width:14px;height:14px;background:#0052CC;border-radius:3px;vertical-align:middle;"></span> Table Accent (`#0052CC`)
- <span style="display:inline-block;width:14px;height:14px;background:#0B31A5;border-radius:3px;vertical-align:middle;"></span> Center / Highlight (`#0B31A5`)

**Data Colors (Primary Palette):**

- <span style="display:inline-block;width:14px;height:14px;background:#3366CC;border-radius:3px;vertical-align:middle;"></span> Blue (`#3366CC`) · <span style="display:inline-block;width:14px;height:14px;background:#DC3912;border-radius:3px;vertical-align:middle;"></span> Red (`#DC3912`) · <span style="display:inline-block;width:14px;height:14px;background:#FF9900;border-radius:3px;vertical-align:middle;"></span> Orange (`#FF9900`) · <span style="display:inline-block;width:14px;height:14px;background:#109618;border-radius:3px;vertical-align:middle;"></span> Green (`#109618`)
- <span style="display:inline-block;width:14px;height:14px;background:#990099;border-radius:3px;vertical-align:middle;"></span> Purple (`#990099`) · <span style="display:inline-block;width:14px;height:14px;background:#0099C6;border-radius:3px;vertical-align:middle;"></span> Cyan (`#0099C6`) · <span style="display:inline-block;width:14px;height:14px;background:#4AC5BB;border-radius:3px;vertical-align:middle;"></span> Teal (`#4AC5BB`) · <span style="display:inline-block;width:14px;height:14px;background:#F4D25A;border-radius:3px;vertical-align:middle;"></span> Yellow (`#F4D25A`)

**Typography:** `Segoe UI` — applied to all callout and title text classes.

**Visual Borders:** Rounded corners with transparent backgrounds for a clean card aesthetic.

---

## Contact

**👓 Am. Jandaghian**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amirh-jandaghian/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ajandaghian)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:amirh.jandaghian@gmail.com)
[![Website](https://img.shields.io/badge/Website-000000?style=for-the-badge&logo=About.me&logoColor=white)](https://jandaghian.me)
