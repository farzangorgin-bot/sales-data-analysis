# 📊 Superstore Sales & Revenue Analysis

An Exploratory Data Analysis (EDA) project on the **Superstore Sales Dataset** to uncover revenue patterns, seasonal trends, and profit margins using **Python**, **Pandas**, and **Matplotlib**.

---

## 📌 Project Overview
This project analyzes transactional retail data to answer key business questions. By transforming raw order records into actionable insights, the analysis identifies high-performing product categories, seasonal purchasing behaviors, and operational risks such as margin loss due to excessive discounting.

---

## 🎯 Key Business Questions Addressed
1. What are the overall sales revenue and net profit numbers?
2. Which product categories (`Technology`, `Furniture`, `Office Supplies`) generate the most revenue?
3. What are the monthly sales patterns and seasonal trends throughout the year?

---

## 📈 Key Findings & Insights

* **Total Performance:** 
  * **Total Revenue:** ~$2.30M
  * **Total Profit:** ~$286K
* **Category Drivers:** **Technology** is the primary revenue driver, followed by **Furniture** and **Office Supplies**.
* **Seasonal Peaks (Q4 Surge):** Revenue hits its peak during November and December due to holiday shopping, while January and February experience the lowest sales volume.
* **Profitability Risk:** High discounts (e.g., above 40%) in certain transactions lead to significant negative profit margins, particularly in freight-heavy items.

---

## 🛠️ Tech Stack & Tools
* **Language:** Python 3.x
* **Data Manipulation:** Pandas
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / VS Code

---

## 📂 Project Structure
```text
├── data/
│   └── data.csv                 # Superstore Sales dataset
├── sales_analysis.ipynb         # Main Jupyter Notebook with code and plots
├── README.md                    # Project documentation