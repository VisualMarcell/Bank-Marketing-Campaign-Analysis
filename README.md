# Bank Marketing Campaign Analysis

## Project Overview
This project analyzes a bank's marketing campaign dataset to understand customer behavior and optimize campaign efficiency. By using **SQL** for data extraction and **Python** for visualization, I identified key factors that contribute to successful term deposit subscriptions.

**Data Source:** This dataset is based on the work of **Moro et al. (2014)** in the paper *"A Data-Driven Approach to Predict the Success of Bank Telemarketing"*.

The goal is to provide actionable insights for the marketing team to improve their targeting strategy and operational efficiency.

---

## Project Structure
```text
Bank-Marketing-Analysis/
├── data/               # Raw dataset (bank-full.csv)
├── notebooks/          # Jupyter Notebook for visualization
├── result/             # Processed data exported from SQL
├── sql_scripts/        # SQL queries for business analysis
└── README.md           # Project documentation

---

## Tech Stack
* **Database**: PostgreSQL (Data Processing)
* **Language**: Python (Data Visualization)
* **Libraries**: Pandas, Seaborn, Matplotlib
* **Tools**: VS Code & pgAdmin4

---

## Business Analysis & Insights

### 1. Operational Efficiency (Call Duration)
Analyzed the correlation between call duration and conversion rates.
* **Insight**: Successful conversions average around **9 minutes**, while unsuccessful calls usually end within 3-4 minutes.
* **Recommendation**: Focus on quality engagement; if a prospect isn't interested within the first few minutes, consider moving to the next lead.

### 2. High-Value Customer Segmentation
Filtered prospects with high balances and zero existing debt (no housing/personal loans).
* **Insight**: The "Golden Segment" consists primarily of **Management** and **Retired** professionals with tertiary education.

### 3. Campaign Seasonality
Identified the most effective timing and contact channels.
* **Insight**: Success rates fluctuate significantly by month and channel (Cellular vs. Telephone).

### 4. Customer Fatigue Analysis
Measured the impact of repeated contacts on success rates.
* **Insight**: Conversion rates drop significantly after the **3rd contact**.
* **Recommendation**: Implement a "Maximum 3-Contact Policy" to avoid customer annoyance and save operational costs.

---

## Executive Summary
Through this analysis, I demonstrated how data-driven decisions can optimize marketing operations. By focusing on high-value segments and limiting contact frequency, the bank can achieve higher conversion rates with lower operational costs.

---

## How to Run
1. Run the scripts in `sql_scripts/` using PostgreSQL.
2. Export the results to the `result/` folder.
3. Open `notebooks/visualization.ipynb` to view the graphical analysis.