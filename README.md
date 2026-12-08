# AdventureWorks Sales & Business Intelligence Dashboard (Power BI)

## Executive Summary:

AdventureWorks needed a centralized, self-service Business Intelligence solution to track company-wide KPIs, evaluate regional and product-level performance, and identify high-value customer segments across multiple years of transactional records. Using **Power Query (M)**, **Relational Data Modeling**, and **DAX** in **Microsoft Power BI Desktop**, I extracted, cleaned, and modeled 2020–2022 sales, returns, product, customer, and territory data into an interactive 8-page dashboard (`AdventureWorks Reports.pbix`). After uncovering that **Bikes generate 94.9% of total revenue (\$23.64M) while carrying the highest return rate (3.08%)**, and that **H1 2022 order volume (11,839 orders) has already surpassed full-year 2021 (10,695 orders)**, I recommend focusing on three strategic initiatives:

1. Prioritize quality assurance and pre-purchase sizing/spec guidance for Bikes to reduce the 3.08% return rate.
2. Leverage high-volume Accessories (16,983 orders) and Clothing through cross-sell bundles with Bike purchases.
3. Target high-value repeat customers and top-performing regions with tailored retention campaigns and dynamic pricing tests.

---

### Business Problem:

Management at AdventureWorks—a global cycling equipment and accessories manufacturer—lacked unified visibility into sales, revenue, profit, and product return metrics. Stakeholders only had access to disconnected raw CSV files covering transactions, returns, products, customers, and sales territories from January 2020 through June 2022. How can we transform these raw operational datasets into an automated, scalable Power BI model that enables leadership to monitor core KPIs, diagnose product return drivers, compare regional performance, and pinpoint top customers?

---

### Dashboard Preview:

**1. Executive Dashboard**
![Exec Dashboard](./Dashboard%20Preview/Exec%20Dashboard.png)
*High-level KPI cards (Revenue, Profit, Orders, Return Rate), weekly revenue trending, category order volume, Top 10 Products with conditional formatting, and monthly performance comparisons.*

**2. Regional Sales Map**
![Sales Map](./Dashboard%20Preview/Map.png)
*Geospatial distribution of sales across North America, Europe, and Pacific territories with interactive continent filters.*

**3. Product Detail (Drillthrough & What-If Analysis)**
![Product Detail](./Dashboard%20Preview/Product%20Detail.png)
*Product-level drillthrough page featuring monthly target gauges, a `Price Adjustment (%)` what-if parameter for profit simulation, dynamic metric selection, and an AI Smart Narrative summary.*

**4. Customer Detail & Segmentation**
![Customer Detail](./Dashboard%20Preview/Customer%20Detail.png)
*Customer KPIs, dynamic trend line (`Total Customers` vs. `Revenue per Customer`), demographic breakdowns by income level and occupation, Top 100 Customers table, and bookmarked insights.*

---

### Methodology:

1. **ETL & Data Shaping in Power Query:** Connected and appended multi-year sales CSV files (`2020–2022`) from a folder source, standardized regional date formats, cleaned and enriched lookup tables (`SKU Type`, customer email domains, conditional columns), and built a dynamic `Rolling Calendar` query.
2. **Relational Data Modeling:** Designed a star/snowflake schema connecting two fact tables (`Sales Data` and `Returns Data`) to shared dimension tables (`Calendar Lookup`, `Customer Lookup`, `Territory Lookup`, and `Product Lookup` -> `Subcategories` -> `Categories`) using one-to-many cardinality, single-direction filter propagation, active/inactive date relationships, date/territory hierarchies, and hidden foreign keys.
3. **DAX Measures & Calculated Columns:** Built a dedicated `Measure Table` with explicit measures using iterators (`SUMX` + `RELATED` for cost and profit), context modifiers (`CALCULATE`, `ALL`), time intelligence (`DATEADD`, `DATESINPERIOD` for MoM comparisons, targets, and 90-day rolling profit), and customer segmentation columns (`IF`, `SWITCH`).
4. **Interactive Dashboard & AI Analytics:** Designed an 8-page Power BI report (`Exec Dashboard`, `Map`, `Product Detail`, `Customer Detail`, `Category Tooltip`, `Q&A`, `Decomposition Tree`, and `Key Influencers`) featuring drillthrough filters, bookmarks, custom report-page tooltips, numeric what-if parameters (`Price Adjustment %`), dynamic field parameters, and Power BI Performance Analyzer optimization.

---

### Skills:

- **Power Query (ETL / M):** Folder append, data profiling & QA, text/date/numerical transformations, conditional columns, rolling calendar generation, query refresh optimization
- **Data Modeling:** Star & snowflake schemas, 1-to-many relationships, filter flow & ambiguity prevention, active/inactive relationships, hierarchies, geospatial data categories
- **DAX:** Explicit measures, iterators (`SUMX`), `CALCULATE`, `ALL`, `RELATED`, `DISTINCTCOUNT`, `DIVIDE`, `SWITCH`, Time Intelligence (`DATEADD`, `DATESINPERIOD`), calculated columns
- **Data Visualization & BI:** KPI cards, trend lines with anomaly detection, conditional formatting, bookmarks, edit interactions, drill-up/drill-down, drillthrough pages, custom tooltips, numeric & field parameters, Q&A, Decomposition Tree, Key Influencers

---

### Results & Business Recommendation:

Delivering an interactive self-service Power BI workbook gives executive, product, and regional stakeholders immediate access to consolidated metrics across **56,046 sales line items (25,164 distinct orders)**, **84,174 units sold**, **\$24.91M in revenue**, **\$10.46M in profit (42.0% margin)**, and **1,828 returns (2.17% overall return rate)** spanning **17,416 active customers**. By centralizing these calculations in a governed semantic model with drillthrough and natural-language Q&A capabilities, business users can answer ad hoc questions independently without relying on manual spreadsheet pulls.

Key insights from the analysis include:
- **Rapid Growth Trajectory:** Order volume accelerated from **2,630 orders (\$6.40M revenue)** in 2020 to **10,695 orders (\$9.32M revenue)** in 2021, and reached **11,839 orders (\$9.19M revenue)** in just the first six months of 2022.
- **Category Revenue vs. Volume Split:** **Bikes** drive **94.9% of total revenue (\$23.64M)** across 13,929 orders, whereas **Accessories** lead order volume (**16,983 orders**, 3.6% of revenue) and **Clothing** accounts for 6,976 orders (1.5% of revenue).
- **Return Rate Drivers:** While Accessories account for **61.82% of total return volume** (1,130 units, 1.95% return rate), **Bikes have the highest category return rate at 3.08%** (429 units), followed by Clothing at **2.16%** (269 units).
- **Balanced Global Footprint:** Revenue is distributed across **North America (\$9.71M / 39.0%)**, **Europe (\$7.79M / 31.3%)**, and **Pacific (\$7.42M / 29.8%)** across 10 sales territories.

Because the largest financial upside lies in protecting high-ticket Bike margins and maximizing customer lifetime value, I recommend the following actions:

1. **Reduce Bike Return Rates (3.08%):** Investigate high-return bike models (e.g., *Touring Bikes*) using the `Product Detail` drillthrough page and improve pre-purchase frame sizing guides, assembly documentation, and quality checks.
2. **Bundle High-Frequency Accessories with Bikes:** Capitalize on the 16,983 Accessory orders (such as water bottles, patch kits, tires, and helmets) by introducing checkout bundles and post-purchase cross-sell campaigns for Bike buyers.
3. **Run Pricing & Margin Scenarios:** Use the `Price Adjustment (%)` what-if parameter on the `Product Detail` page to model margin impact before rolling out targeted promotional discounts on high-return or slow-moving SKUs.
4. **Segment-Specific Retention Campaigns:** Leverage the `Customer Detail` and `Key Influencers` insights (income level, occupation, parent/homeowner profile, and Top 100 customer rankings) to tailor loyalty offers for repeat, high-revenue customers.

---

### Next Steps:

1. Publish the report to **Power BI Service** and configure Row-Level Security (RLS) roles for regional managers (`North America`, `Europe`, `Pacific`).
2. Optimize and deploy custom **Mobile Layouts** for executive KPI tracking on the Power BI mobile app.
3. Set up scheduled data refreshes and validate ongoing 2022 H2+ sales and return trends against monthly order and profit targets.

---

### Author:

Project developed by **Giovany César** as part of the **Microsoft Power BI Desktop for Business Intelligence** course by Maven Analytics (Chris Dutton & Aaron Parry).
