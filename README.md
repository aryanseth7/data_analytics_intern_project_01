# 📊 Customer Engagement & Retention Analytics (Banking)

## 🚀 Project Overview
This project analyzes customer engagement and product utilization to understand and reduce customer churn in the banking sector.

Traditional churn models rely heavily on financial indicators like balance and salary. However, this project demonstrates that **behavioral factors such as engagement and product usage are stronger predictors of retention**.

The project includes:
- Exploratory Data Analysis (EDA)
- Feature Engineering
- KPI Development
- Streamlit Dashboard for interactive analysis

---

## 🎯 Objectives

### Primary Objectives
- Analyze relationship between customer engagement and churn
- Evaluate impact of product count on retention
- Identify high-value but disengaged customers

### Secondary Objectives
- Improve cross-selling strategies
- Support engagement-driven retention
- Reduce silent churn among premium customers

---

## 📂 Dataset Description

The dataset contains **10,000 banking customers** with the following features:

| Feature | Description |
|--------|------------|
| CreditScore | Customer creditworthiness |
| Geography | France, Spain, Germany |
| Gender | Male / Female |
| Age | Customer age |
| Tenure | Years with bank |
| Balance | Account balance |
| NumOfProducts | Number of bank products |
| HasCrCard | Credit card ownership |
| IsActiveMember | Customer activity |
| EstimatedSalary | Annual salary |
| Exited | Churn indicator |

---

## ⚙️ Tech Stack

- **Python**
- **Pandas, NumPy**
- **Matplotlib, Seaborn**
- **Streamlit**
- **Google Colab**
- **GitHub**

---

## 📊 Key Analysis Performed

### 🔹 1. Churn Analysis
- Identified overall churn rate (~20%)
- Compared retained vs exited customers

### 🔹 2. Engagement Analysis
- Active vs inactive customer behavior
- Found strong correlation between inactivity and churn

### 🔹 3. Product Utilization
- Single-product vs multi-product customers
- Multi-product users show higher retention

### 🔹 4. Financial Behavior
- Identified high-balance but inactive customers
- Flagged as **high-risk segment**

---

## 📈 Key Performance Indicators (KPIs)

- **Engagement Retention Ratio**
- **Product Depth Index**
- **High-Balance Disengagement Rate**
- **Relationship Strength Index**

---

## 🧠 Key Insights

- Engagement is the **strongest driver** of retention  
- Customers with multiple products are **less likely to churn**  
- High-balance inactive customers represent **silent churn risk**  
- Financial metrics alone are **not sufficient** for retention analysis  

---

## 💡 Business Recommendations

- Launch engagement-driven loyalty programs  
- Promote product bundling strategies  
- Target inactive high-value customers  
- Use behavioral analytics for retention  

---

## 📊 Streamlit Dashboard

The project includes an interactive dashboard where users c222222222222an:

- Filter customers by product count and activity
- View churn rate dynamically
- Analyze customer segments
- Explore engagement trends

---

## 🖥️ How to Run Locally

### 1️⃣ Clone Repository
```bash
git clone https://github.com/aryanseth7/customer-retention-streamlit.git
cd customer-retention-streamlit
