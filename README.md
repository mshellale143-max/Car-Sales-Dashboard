# Car Sales Dashboard (Power BI)

An interactive two-page **Power BI** analytics solution for tracking multi-region automotive sales performance across **India**, **UK**, and **USA** (2023–2024), covering **7 vehicle brands**, **3 vehicle categories**, and **B2B / B2C** customer segments across **Dealer**, **Retail**, and **Corporate** channels.

---

## Dashboard Overview

### Page 1 — Executive Sales & Mix Overview
Designed for high-level filtering and cross-dimensional comparison using slicers for **Country**, **Year**, and **Quarter**:
* **KPI Cards:** **Sum of Sales** (`11bn`) and **Sum of Quantity** (`1,784`) in the filtered executive view (**UK**, **2023**, **Qtr 1–Qtr 3**).
* **Total Sales by Brand:** Vertical bar chart comparing revenue across **Honda** (`2.7bn`), **Tata** (`2.1bn`), **Hyundai** (`1.6bn`), **Mahindra** (`1.5bn`), **Kia** (`1.4bn`), **Toyota** (`1.3bn`), and **Maruti** (`0.9bn`).
* **Total Sales by Category:** Pie chart breaking down revenue across **Hatchback** (`4bn` / `35.48%`), **SUV** (`4bn` / `32.67%`), and **Sedan** (`4bn` / `31.85%`).
* **Sum of Quantity by State:** Donut chart showing unit distribution across **State_B** (`708` / `39.69%`), **State_C** (`595` / `33.35%`), and **State_A** (`481` / `26.96%`).
* **Total Sales by Segment and Customer Type:** Clustered horizontal bar chart comparing **Dealer**, **Retail**, and **Corporate** segments across **B2B** and **B2C** customer types.

### Page 2 — Brand, Trend & Geographic Drill-Down
Designed for brand-level inspection and granular location analysis using a **Brand** selector (**Honda**, **Hyundai**, **Kia**, **Mahindra**, **Maruti**, **Tata**, **Toyota**):
* **Sum of Sales by Quarter and Month:** Line chart tracking monthly revenue fluctuations across **Qtr 1–Qtr 4** (peaking in **September** at `0.34bn` following `0.29bn` in **August**, with lower troughs in **February** at `0.03bn` and **December** at `0.04bn`).
* **Total Sales and Sum of Quantity by Country:** World map visual for global regional context.
* **Country / State / City Detail Table:** Granular tabular breakdown showing **Country**, **State**, **City**, **Sum of Quantity**, and **Sum of Sales** (e.g., `318` total units and `2,110,840,716` in sales in the **Tata** view).

---

## Key Insights

* **Brand Leadership:** **Honda** (`2.7bn`), **Tata** (`2.1bn`), and **Hyundai** (`1.6bn`) lead the executive brand comparison, followed by a closely grouped mid-tier of **Mahindra** (`1.5bn`), **Kia** (`1.4bn`), and **Toyota** (`1.3bn`), with **Maruti** at `0.9bn` in that view.
* **Balanced Category Mix:** Sales across **Hatchback** (`35.48%`), **SUV** (`32.67%`), and **Sedan** (`31.85%`) are nearly evenly split, indicating broad demand across body styles.
* **Regional & Channel Concentration:** **State_B** drives the largest share of unit volume (`39.69%`) among the three state groups, while **Dealer** leads segment sales across **B2B** and **B2C** alongside **Retail** and **Corporate**.
* **Intra-Quarter Seasonality:** Monthly sales exhibit distinct quarter-to-quarter swings, reaching a monthly high of `0.34bn` in **September**.

---

## Tech Stack & Data Modeling

* **BI & Visualization:** Microsoft Power BI Desktop
* **Data Preparation & Modeling:** [Power Query / SQL / Excel — list your actual ETL & star-schema steps]
* **DAX Measures:** [List key measures such as `Total Sales`, `Sum of Quantity`, YoY/QoQ or share calculations]
* **Dataset:** [Specify source format, refresh cadence, currency unit, and note whether `State_A/B/C` and `City_#` are anonymized/synthetic fields]

---
