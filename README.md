<div align="center">

# 📊 E-Commerce Revenue Leakage & Order Risk Analysis

### End-to-end analytics project: **Python ETL → SQLite Star Schema → Excel Audit Tool & Dashboard → Power BI Dashboard**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Star_Schema-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-PivotCharts_%7C_VLOOKUP-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-DAX_%7C_Data_Modeling-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-ETL-150458?style=for-the-badge&logo=pandas&logoColor=white)

**99,441 orders · 6 relational datasets · R$15.84M analyzed · R$108K leakage identified**

[📓 ETL Notebook](ETL_Pipeline_and_SQL_Analysis.ipynb) • [📗 Excel Workbook](Ecommerce_Revenue_Leakage_Analysis.xlsx) • [📊 Power BI Report](E-Commerce_Revenue_Leakage.pbix)

</div>

---

## 📌 Table of Contents
1. [Business Problem](#-business-problem)
2. [Key Results at a Glance](#-key-results-at-a-glance)
3. [Architecture](#-architecture)
4. [Project Walkthrough](#-project-walkthrough)
5. [Key Insights](#-key-insights)
6. [Business Recommendations](#-business-recommendations)
7. [Tech Stack & Skills Demonstrated](#-tech-stack--skills-demonstrated)
8. [Repository Structure](#-repository-structure)
9. [How to Run](#-how-to-run)
10. [About the Author](#-about-the-author)

---

## 🎯 Business Problem

In high-volume e-commerce marketplaces, **cancellations, stock unavailability and payment mismatches silently erode profit margins**. Finance and operations teams rarely have a single view of *how much* revenue is lost, *where*, and *why*.

**This project answers three questions:**
- 💸 How much revenue is lost to unfulfilled and canceled orders?
- 📍 Which statuses, regions and payment methods drive the loss?
- ✅ Can finance verify any single order's financials instantly?

**Dataset:** [Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce): 99,441+ orders across 6 relational tables.

---

## 📈 Key Results at a Glance

| Metric | Value | Why it matters |
| :--- | :---: | :--- |
| 💰 **Total Expected Revenue** | **R$15.84M** | Gross order value (items + freight) |
| 🔻 **Net Revenue Leakage** | **R$108.03K** | Loss from unfulfilled & canceled orders |
| 📉 **Leakage Rate** | **0.68%** | Share of expected revenue lost |
| 📦 **Affected Orders** | **1,234** | Unique orders impacted |
| 🎯 **Top Risk Drivers** | **Canceled + Unavailable** | **80%+** of total leakage |

> 💡 **Takeaway:** Two order statuses explain over 80% of the loss, so a small, targeted fix recovers most of the leakage.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[(6 Raw CSVs)] --> B[Python ETL<br/>Pandas]
    B --> C[(SQLite<br/>Star Schema)]
    C --> D[Excel<br/>Audit + Dashboard]
    C --> E[Power BI<br/>Executive Dashboard]
    D --> F[Business<br/>Insights]
    E --> F
```

---

## 🔍 Project Walkthrough

### 🐍 Step 1: Python ETL & SQLite Star Schema
📓 **[ETL_Pipeline_and_SQL_Analysis.ipynb](ETL_Pipeline_and_SQL_Analysis.ipynb)**

- Cleaned and merged **6 datasets**: `orders`, `order_items`, `order_payments`, `products`, `customers`, `category_translation`
- Handled missing values and engineered `total_item_value = price + freight_value`
- Designed a **6-table Star Schema** in SQLite with **Primary/Foreign key constraints**
- Wrote multi-table SQL `JOIN` queries and **fixed one-to-many join duplication**, achieving **100% financial reconciliation**

### 📗 Step 2: Excel Dashboard & Order Audit Tool
📗 **[Ecommerce_Revenue_Leakage_Analysis.xlsx](Ecommerce_Revenue_Leakage_Analysis.xlsx)**

- Interactive **PivotChart dashboard** with live KPI cards and **Slicers** (`State`, `Payment Method`, `Order Status`)
- Built an **`IFERROR + VLOOKUP` Order Audit tool** (`Order_Audit_Lookup` sheet) for instant order-level verification by `Order ID`

<div align="center">

![Excel Interactive Dashboard](Excel_Dashboard.png.png)

</div>

### 📊 Step 3: Power BI Executive Dashboard
📊 **[E-Commerce_Revenue_Leakage.pbix](E-Commerce_Revenue_Leakage.pbix)**

- **Star Schema model** with single-direction, many-to-one (`*:1`) relationships
- Custom **DAX measures** using `CALCULATE`, `DIVIDE`, `DISTINCTCOUNT`
- One-page executive report: **Brazil geo-map, Treemap, Waterfall, Donut charts, Slicers**

<div align="center">

![Power BI Executive Dashboard](powerbi_dashboard.png.png)

</div>

---

## 🧠 Key Insights

- **Two statuses, 80%+ of the loss:** `canceled` and `unavailable` orders dominate leakage.
- **Concentrated geography:** metropolitan hubs such as **São Paulo (SP)** and **Rio de Janeiro (RJ)** lead in absolute leakage.
- **Payment-stage friction:** `boleto` and `credit_card` orders show drop-off between placement and payment approval.
- **Small rate, large base:** a 0.68% leakage rate is small, but on a high-volume marketplace even small gains scale quickly.

---

## 🚀 Business Recommendations

| # | Recommendation | Expected Impact |
| :-: | :--- | :--- |
| 1 | **Real-time inventory locking** at checkout | Cuts `unavailable` cancellations, the largest preventable cause |
| 2 | **Automated verification** for high-ticket orders in SP and RJ | Protects the highest-value revenue pools |
| 3 | **Payment gateway reconciliation** for `boleto` / `credit_card` | Reduces drop-offs before payment approval |

---

## 🛠️ Tech Stack & Skills Demonstrated

| Area | Tools / Skills |
| :--- | :--- |
| **Programming** | Python, Pandas, Jupyter Notebook |
| **Database & SQL** | SQLite, Star Schema, PK/FK constraints, multi-table JOINs, data reconciliation |
| **Excel** | PivotTables, PivotCharts, Slicers, `VLOOKUP`, `IFERROR` |
| **BI & Visualization** | Power BI, Data Modeling, DAX, Geo-mapping, Waterfall/Treemap |
| **Business Skills** | Revenue analysis, risk analysis, KPI design, stakeholder-ready storytelling |

---

## 📁 Repository Structure

```text
├── ETL_Pipeline_and_SQL_Analysis.ipynb      # Python ETL + SQL analysis
├── Ecommerce_Revenue_Leakage_Analysis.xlsx  # Excel dashboard + audit tool
├── E-Commerce_Revenue_Leakage.pbix          # Power BI report
├── Excel_Dashboard.png                      # Excel dashboard preview
├── powerbi_dashboard.png                    # Power BI dashboard preview
└── README.md
```

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com
cd Ecommerce-Revenue-Leakage-Analysis


# 2. Install dependencies
pip install pandas jupyter

# 3. Download the Olist dataset from Kaggle and place the CSVs in a /data folder

# 4. Run the ETL notebook
jupyter notebook ETL_Pipeline_and_SQL_Analysis.ipynb
```

Open the `.xlsx` in Excel and the `.pbix` in Power BI Desktop to explore the dashboards.

---

## 👨‍💻 About the Author

**Jaypal Prajapati**  
*Data Analyst | Data Engineering | PGCP-DBDA (CDAC Noida) | M.Sc. Mathematics*

* **LinkedIn:** [linkedin.com/in/jaypal-prajapati](https://linkedin.com)
* **GitHub:** [github.com/jaypalprajapati532](https://github.com/jaypalprajapati532)
* **Email:** [jaypalprajapati532@gmail.com](jaypalprajapati532@gmail.com)
* **Mobile:** [08934885558](08934885558)

⭐ *If you found this project useful, please star the repository!*

