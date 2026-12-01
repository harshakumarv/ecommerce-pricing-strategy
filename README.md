# E-commerce Pricing & Discount Strategy

## Business Problem
A category manager on an Indian e-commerce marketplace needs to **cut the discount budget without losing sales volume**. This analysis evaluates **1,348 unique Amazon India product listings** (cleaned from ~1,465 raw rows) to answer four core questions:
1. Which categories run the deepest discounts, and do they actually generate higher demand?
2. Is there a discount "sweet spot" where demand jumps—and a ceiling where extra discounting stops helping?
3. Do heavily discounted products receive lower customer ratings (a low-quality signal)?
4. Which specific SKUs are **over-discounted** (deep discount, low demand, low rating) and should be cut first?

---

## Dashboard Preview
![E-commerce Pricing Strategy Dashboard](dashboard/dashboard_preview.png)

---

## Key Findings

* **The Sweet Spot Is 20–40% Off:** Median demand (`rating_count`) peaks in the **20–40% discount band (7,241 median ratings)** and drops by more than half in the **40–60% band (3,025)**. Even at 60–80%+ off, median demand never recovers to the 20–40% level—meaning deep discounting is largely eroding margin without driving proportional volume.
* **Deeper Discounts Signal Lower Quality:** Discount percentage and product rating show a negative correlation (**Pearson r = -0.162, Spearman r = -0.150**). Average ratings steadily decline from **4.17** (0–20% off) down to **3.97** (80%+ off).
* **Immediate Budget Recovery:** **73 products (5.4% of the catalog)** were flagged as over-discounted (`>60%` off, `<4.0` rating, and below-category-median demand). Cutting discounts on these SKUs (`outputs/over_discounted_products.csv`) is the fastest, lowest-risk way to recover margin.

---

## Recommended Discount Ceilings by Category
*(Focused on the 4 core categories with statistically meaningful sample sizes; categories with ≤2 products were excluded from ceiling targets.)*

| Main Category | Products | Current Median Discount | Median Demand (`rating_count`) | Avg Rating | Recommended Ceiling | Rationale |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Computers & Accessories** | 373 | 56.0% | 7,317 | 4.15 | **40%** | Currently over-indexed on 50%+ discounts; pulling back to the 20–40% demand sweet spot protects margin. |
| **Electronics** | 490 | 52.0% | 9,130 | 4.08 | **40%** | Highest-volume category; test capping standard promos at 40% to eliminate diminishing-return spend. |
| **Home & Kitchen** | 447 | 42.0% | 2,311 | 4.04 | **35%** | Lowest median demand among major categories despite 42% median discounts; deeper cuts aren't lifting volume. |
| **Office Products** | 31 | 5.0% | 4,426 | 4.31 | **15%** | Strong demand and highest rating (4.31) with minimal discounting—maintain price discipline. |

---

## Data Limitations & Next Steps
* **Demand Proxy:** The dataset does not contain actual `units_sold` or `revenue`. **`rating_count` is used as a proxy for demand**, which has known biases (only a fraction of buyers leave reviews, and older listings accumulate more ratings over time).
* **Correlation vs. Causation:** Because this is a point-in-time snapshot without COGS/margin data or historical price changes, deeper discounts cannot be proven to *cause* lower demand or ratings.
* **Validation Experiment:** Before rolling out permanent ceilings, run a 2–4 week **A/B price test** on matched SKUs in Electronics and Computers & Accessories (Control: current 50–60% off vs. Treatment: 35–40% off) and measure **gross profit per impression**.

---

## Project Structure
```text
ecommerce-pricing-strategy/
├── data/
│   └── amazon.csv                     # Raw Kaggle dataset
├── notebooks/
│   └── pricing_analysis.ipynb         # Data cleaning, EDA, charts & takeaways
├── outputs/
│   ├── amazon_cleaned.csv             # Cleaned dataset powering the dashboard
│   └── over_discounted_products.csv   # 73 flagged SKUs to cut discounts first
├── dashboard/
│   ├── pricing_dashboard.pbix         # Power BI interactive dashboard
│   └── dashboard_preview.png          # Executive summary screenshot
└── README.md