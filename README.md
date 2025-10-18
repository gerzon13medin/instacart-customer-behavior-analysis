# Instacart Customer Behavior Analysis

![Status](https://img.shields.io/badge/Status-In%20Progress-brightgreen)  
![Python](https://img.shields.io/badge/Python-3.11%2B-blue)  
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-yellow)  
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)  
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-blue)

---

## Project Description

This project analyzes **Instacart customers’ shopping habits** using a modified version of the public 2017 Kaggle dataset.  
Your mission is to **clean the data and produce an exploratory report** with clear visualizations and brief written insights.

The analysis includes:
- Data quality checks and preprocessing (types, missing values, duplicates).  
- Exploratory visualizations of **order hour**, **day of week**, and **reorder intervals**.  
- Comparative analyses and top-N product insights.  
- Computation of **reorder ratios** at the product and user levels.

---

## Dataset

**Files (CSV):**
- `/datasets/instacart_orders.csv`
- `/datasets/order_products.csv`
- `/datasets/products.csv`
- `/datasets/aisles.csv`
- `/datasets/departments.csv`

**Data Dictionary (key columns):**
- **instacart_orders.csv**  
  - `order_id` (unique), `user_id`, `order_number`  
  - `order_dow` *(0=Sunday ... 6=Saturday)*  
  - `order_hour_of_day` *(0–23)*  
  - `days_since_prior_order` *(days since previous order)*  
- **order_products.csv**  
  - `order_id`, `product_id`, `add_to_cart_order`  
  - `reordered` *(0 = first time, 1 = has been ordered before)*  
- **products.csv**  
  - `product_id`, `product_name`, `aisle_id`, `department_id`  
- **aisles.csv**  
  - `aisle_id`, `aisle`  
- **departments.csv**  
  - `department_id`, `department`

> Note: This version is **downsampled** and includes **missing values** and **duplicates** by design.

---

## Methodology

1. **Data Preparation**
   - Robust CSV loading (non-standard separators/encodings).  
   - Type enforcement (IDs as integers where possible).  
   - Missing-value strategy (e.g., `days_since_prior_order` imputation).  
   - Duplicate detection and removal (row-level).

2. **EDA & Core Checks (A)**  
   - Validate ranges: `order_hour_of_day (0–23)`, `order_dow (0–6)`.  
   - Plot: **Orders by hour of day**.  
   - Plot: **Orders by day of week**.  
   - Plot: **Distribution of days since prior order** + report **min/max**.

3. **Comparisons & Top-N (B)**  
   - Plot overlapping histograms: **Wednesday vs Saturday** `order_hour_of_day`.  
   - Distribution of **orders per user**.  
   - **Top-20 most ordered products** (ID + name).

4. **Reorder Behavior (C)**  
   - Distribution: **items per order**.  
   - **Top-20 most re-ordered products** (ID + name).  
   - **Reorder rate by product** = sum(reordered)/count(product).  
   - **Reorder rate by user** = sum(reordered)/count(user).  
   - **Top-20 first-in-cart products** (by `add_to_cart_order == 1`).

---

## Visualization Guidelines

- Every plot must include: **title**, **axis labels**, and **legend** (if applicable).  
- Always call **`plt.show()`** at the end of a plotting cell.  
- Save key figures to `reports/figures/` when needed.

---

## Technologies Used

- **Language:** Python 3.11+  
- **Libraries:**  
  - `pandas` — data wrangling  
  - `numpy` — numerical utilities  
  - `matplotlib` — visualizations  
  - `jupyter` — exploratory notebooks

---

## Conclusion

This project shows how **systematic data cleaning** and **EDA** can reveal customer shopping patterns at scale.  
We validate key temporal behaviors (hour/day ordering), quantify **reorder dynamics** at product and user levels, and surface **top-N products** that dominate baskets.  
These insights support **inventory planning, personalized recommendations, and marketing timing** across the Instacart ecosystem.

---

## Author

**Gerzon Medina Ortiz**  
📧 [gerzon13medin@gmail.com](mailto:gerzon13medin@gmail.com)  
💼 [LinkedIn](https://www.linkedin.com/in/gerzon-medina-robotics-datascience)