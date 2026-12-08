[README.md](https://github.com/user-attachments/files/36065519/README.md)
# Retail Customer Behavior & Shopping Trends Analytics

End-to-end analysis of two years (Jan 2024 to Dec 2025) of orders from an Indian retail store (amounts in ₹): data cleaning in Python, SQL queries over the CSVs, exploratory data analysis, an interactive dashboard, and business recommendations.

**Live dashboard:** https://virajgore91.github.io/retail-customer-analytics/

![Dashboard overview](assets/dashboard_overview.png)

## Project brief

- **Tools:** Python (pandas, NumPy, matplotlib, seaborn), SQL (sqlite3 on the CSVs), HTML + Chart.js dashboard
- **Data:** 3 tables (customers, orders, products), about 32,000 orders after cleaning
- **Questions covered:** customer demographics, product and category performance, sales channels, shopping behavior, and the effect of discounts, reviews and delivery, seasonality, and payment methods

## Repository layout

| Folder | Contents |
|---|---|
| `data/raw/` | Original `customers.csv`, `orders.csv`, `products.csv` |
| `data/clean/` | Cleaned files produced by the notebook (`*_clean.csv`) |
| `notebooks/` | `retail_analysis.ipynb`: cleaning, EDA, SQL and charts |
| `reports/` | Insights and recommendations (Markdown and Word) |
| `docs/` | The dashboard (`index.html`, its data and Chart.js), served by GitHub Pages |
| `assets/` | Dashboard screenshots |

## Approach

1. **Data cleaning:** removed duplicate orders, checked missing values, fixed data types (₹ and comma formatted numbers), standardized messy text such as city names, checked invalid values and orphan records, and flagged outliers with the IQR method.
2. **EDA:** customer demographics, product performance, sales channels, customer behavior, discounts, reviews, seasonal trends and payment preferences.
3. **Dashboard:** three pages (Overview & Customers, Products & Behavior, Recommendations) with filters for dates, region, gender and channel.
4. **Recommendations:** five actions for the Marketing and Product teams, each backed by a number from the analysis.

## Key insights

- **Customers:** 35-44 year olds are the biggest group, bringing in 29.8% of revenue from 30.6% of customers.
- **Products:** Accessories brings in the most revenue (28.8%) with one of the lowest return rates (4.9%). Clothing sells the most units but has the highest return rate (12.7%), led by T-Shirts (14.1%).
- **Channels:** In-Store is the biggest channel (38.7% of 2025 revenue), but the Mobile App grew fastest (+14.9% vs 2024), and 18-24 year olds place 44.9% of their orders on the app.
- **Behavior:** the top 10% of customers bring in 31.0% of revenue. Subscribers spend ₹863 per customer vs ₹523 for non-subscribers, because they order more often (8.3 vs 5.0 orders).
- **Discounts:** 30% and 40% discounts have the highest return rates (13.9% and 12.9%) vs at most 8.7% for 0-20%, and discounted orders are worth less (AOV ₹93 vs ₹111).
- **Reviews & delivery:** late deliveries are rated a full star lower (2.85 vs 3.88), and 10.6% of shipped orders arrive late.
- **Seasonality:** Oct-Dec brings in 32.1% of 2025 revenue, with each month earning 41.9% more than the rest of the year. Outerwear peaks in December at 168% above its average month.
- **Payments:** UPI is the top payment method (35.6% of orders). COD is not riskier: its online return rate is 10.1% vs 10.5% for other online payments.

## Recommendations

| # | Team | Action | Supporting number |
|---|---|---|---|
| 1 | Marketing | Cap discounts at 20% and use 10% as the default offer. | 30-40% discounts are returned 13.9% / 12.9% of the time vs 7.5% at 10%. |
| 2 | Product | Bring late deliveries back inside the normal delivery window. | 10.6% of shipped orders are late and rated 2.85 vs 3.88 on time. |
| 3 | Marketing | Launch festive campaigns in late September for the Oct-Dec peak. | Oct-Dec = 32.1% of 2025 revenue. |
| 4 | Product | Build Outerwear stock by November and run it down after February. | Outerwear peaks in December at +168% vs its average month. |
| 5 | Marketing | Keep COD; reduce returns on all online orders (e.g. size guides for Clothing). | Online return rate 10.4% vs In-Store 6.3%; COD is no riskier. |

Full write-up: [reports/insights_and_recommendations.md](reports/insights_and_recommendations.md)

## Dashboard screenshots

**Overview & Customers**
![Overview & Customers](assets/dashboard_overview.png)

**Products & Behavior**
![Products & Behavior](assets/dashboard_products.png)

**Recommendations**
![Recommendations](assets/dashboard_recommendations.png)

## How to run

```bash
pip install pandas numpy matplotlib seaborn jupyter
cd notebooks
# the notebook reads the CSVs from its own folder: copy data/raw/*.csv next to it first
jupyter notebook retail_analysis.ipynb
```

To view the dashboard locally: `python -m http.server --directory docs` and open http://localhost:8000.

> Note: the dataset is synthetic, generated for this portfolio project.
