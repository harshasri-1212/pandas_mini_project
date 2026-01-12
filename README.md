#🐼 Pandas Mini Project – Customer Purchase Behaviour Analysis

📖 Overview
This project analyzes customer purchasing behaviour for an e‑commerce company using Pandas.  
The workflow includes data cleaning, feature engineering, aggregations, and generating business insights.

🎯 Business Problem
- Understand customer purchasing behaviour  
- Identify demographic and spending patterns  
- Generate actionable insights for marketing and product strategies  
- Ensure clean, reliable datasets for decision‑making  
 
 📊 Dataset
**Source:** Shopping Trends And Customer Behaviour Dataset  

# Attributes
- customer_id  
- age  
- gender  
- city (Location)  
- signup_date  
- Purchase Amount (USD)  
- purchased_or_not (engineered feature)  

 🛠️ Methodology
1. Data understanding & inspection  
2. Data cleaning (missing values, duplicates, formatting)  
3. Feature engineering (signup month, signup week, encoding)  
4. Aggregations (average purchase by city, purchase count by gender, monthly revenue trend)  
5. Business insights (customers who signed up but never purchased, cities with highest revenue, age group with highest purchase)  
6. Final clean dataset with no missing values and numeric encoded variables  

 📈 Insights
- Monthly revenue fluctuations highlight seasonal demand  
- Gender and age groups show distinct purchasing patterns  
- Percentage of customers spending ≤ 20 helps identify low‑value segments  
- Cities contributing the highest revenue can be targeted for campaigns  

 ⚙️ Installation
```bash
git clone https://github.com/harshasri-1212/pandas_mini_project.git
pip install -r requirements.txt
