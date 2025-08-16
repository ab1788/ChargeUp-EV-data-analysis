Customer Segmentation & Subscription Recommendation

This project performs Exploratory Data Analysis (EDA) and Customer Segmentation using an EV charging dataset (monthly_usage_sessions and monthly_kwh_consumed).
It maps each customer to a recommended subscription model (Lite, Pro, Premium) or Pay-Per-Use (PPU) based on their usage and cost savings.

📂 Project Workflow
1. Data Loading & Cleaning

Load the dataset (pay per use dataset.xlsx) using pandas.

Inspect missing values, outliers, and ensure correct data types.

2. Exploratory Data Analysis (EDA)

Generate descriptive statistics (mean, median, standard deviation).

Plot histograms, scatter plots, and boxplots to understand customer usage behavior.

3. Customer Segmentation

Use KMeans clustering on:

monthly_usage_sessions

monthly_kwh_consumed

Each cluster represents a usage profile:

Low-frequency / low kWh → Lite

Medium-frequency / medium kWh → Pro

High-frequency / high kWh → Premium

4. Subscription Model Design

Based on business assumptions:

Lite

~2–3 free sessions / month

Limit: 60 kWh

Price: Dynamically calculated from average cluster cost

Pro

~10–15 sessions / month

Limit: 300 kWh

Price: Data-driven

Premium

Commercial/power users

Limit: 600 kWh

Price: Data-driven

5. Cost Calculation

For each customer:

Pay-Per-Use (PPU):

ppu_cost = monthly_kwh_consumed * 5


(₹5 per kWh)

Subscription:

base_cost = subscription_price
overage = max(0, monthly_kwh_consumed - kWh_limit)
overage_cost = overage * 5
total_sub_cost = base_cost + overage_cost

6. Recommendation Logic

Compare PPU cost vs Subscription cost.

Recommend whichever is cheaper.

Calculate monthly savings for each customer.

7. Visualization

Bar chart 1: % of customers better off with Subscription vs PPU.

Bar chart 2: Average monthly savings per recommendation.

Optional: Chart showing % of customers exceeding their subscription limit.

Example Outputs

Customer-wise recommendation (Lite, Pro, Premium, or PPU).

Savings in ₹ for each customer.

Distribution of customers across tiers.

🔧 Tech Stack

Python

Pandas / NumPy → Data handling

Matplotlib / Seaborn → Visualization

Scikit-learn → Clustering (KMeans)

How to Run

Clone this repository

Install dependencies:

pip install pandas numpy matplotlib seaborn scikit-learn


Place your dataset as pay per use dataset.xlsx

Run the notebook:

jupyter notebook subscription_analysis.ipynb

Business Insights

Helps classify customers into usage-based tiers.

Subscription pricing is dynamic, based on real consumption data.

Tracks savings for each customer, improving transparency.

Allows business to tune kWh limits to balance profitability and customer retention.
