# Bank-Customer-Churn-Analysis-Retention-Strategy
# 🏦 Bank Customer Churn Analysis

## 📌 Project Overview

Customer churn is one of the most critical challenges faced by banks. Understanding why customers leave helps organizations improve retention strategies, enhance customer satisfaction, and reduce revenue loss.

This project performs an in-depth analysis of bank customer churn data using Python and data visualization techniques. The objective is to identify key factors influencing customer attrition and provide actionable business insights to improve customer retention.

---

## 🎯 Objectives

- Analyze customer demographics and banking behavior.
- Identify factors contributing to customer churn.
- Explore relationships between customer attributes and churn.
- Perform correlation analysis on key variables.
- Visualize churn patterns using statistical charts.
- Generate business recommendations for customer retention.

---

## 📂 Dataset Information

The dataset contains customer information collected from a banking institution.

### Features Included

| Feature | Description |
|----------|------------|
| CreditScore | Customer credit score |
| Geography | Customer country |
| Gender | Customer gender |
| Age | Customer age |
| Tenure | Years with the bank |
| Balance | Account balance |
| NumOfProducts | Number of bank products used |
| HasCrCard | Credit card ownership |
| IsActiveMember | Customer activity status |
| EstimatedSalary | Estimated annual salary |
| Exited | Churn status (1 = Left Bank, 0 = Retained) |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🧹 Data Cleaning & Preprocessing

The following preprocessing steps were performed:

- Loaded dataset using Pandas
- Inspected data structure and data types
- Checked for missing values
- Removed duplicate records
- Dropped irrelevant columns
- Verified numerical and categorical variables
- Prepared data for exploratory analysis

---

## 📊 Key Performance Indicators (KPIs)

The following KPIs were calculated:

- Total Customers
- Churned Customers
- Retained Customers
- Customer Churn Rate
- Customer Retention Rate
- Active Members Percentage

---

## 🔍 Exploratory Data Analysis (EDA)

### Customer Demographics Analysis

- Age Distribution
- Gender Distribution
- Geography Distribution

### Financial Analysis

- Credit Score Distribution
- Balance Distribution
- Estimated Salary Distribution

### Customer Behavior Analysis

- Tenure Analysis
- Active Member Analysis
- Number of Products Analysis
- Credit Card Ownership Analysis

---

## 📈 Visualizations

### Churn Distribution
- Count Plot
- Pie Chart

### Age vs Churn
- Histogram
- Box Plot

### Credit Score vs Churn
- Box Plot

### Balance vs Churn
- Box Plot

### Geography vs Churn
- Grouped Bar Chart

### Gender vs Churn
- Count Plot

### Active Membership vs Churn
- Count Plot

### Products vs Churn
- Bar Chart

### Correlation Analysis
- Correlation Matrix
- Heatmap

---

## 🔥 Key Insights

The analysis revealed several important churn patterns:

- Older customers exhibit a higher probability of churn.
- Inactive members are significantly more likely to leave the bank.
- Customers with only one product show higher churn rates.
- Certain geographical regions demonstrate higher customer attrition.
- Customers with higher account balances may still churn, indicating retention challenges beyond financial value.
- Customer engagement plays a crucial role in reducing churn.

---

## 💡 Business Recommendations

Based on the analysis, the following recommendations can help reduce customer churn:

1. Improve engagement programs for inactive customers.
2. Introduce loyalty benefits for long-term customers.
3. Promote cross-selling to increase product adoption.
4. Develop targeted retention campaigns for high-risk customer segments.
5. Monitor high-balance customers closely to prevent revenue loss.
6. Implement personalized customer experience strategies.

---

## 📁 Project Structure

```text
Bank-Customer-Churn-Analysis/
│
├── data/
│   └── Churn_Modelling.csv
│
├── notebooks/
│   └── Bank_Customer_Churn_Analysis.ipynb
│
├── images/
│   └── visualizations/
│
├── README.md
│
└── requirements.txt
```

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/yourusername/Bank-Customer-Churn-Analysis.git
```

### Navigate to Project Directory

```bash
cd Bank-Customer-Churn-Analysis
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

---

## 📋 Requirements

```txt
pandas
numpy
matplotlib
seaborn
jupyter
```

---

## 🎓 Skills Demonstrated

This project showcases the following data analytics skills:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Customer Analytics
- Business Intelligence
- Data Visualization
- Correlation Analysis
- Insight Generation
- Banking Domain Analytics

---

## 📷 Dashboard & Visualizations

Add screenshots of your charts, analysis outputs, and dashboards here.

Example:

```md
![Churn Distribution](images/churn_distribution.png)

![Correlation Heatmap](images/correlation_heatmap.png)

![Age vs Churn](images/age_vs_churn.png)
```

---

## 📈 Project Outcome

This project successfully identified customer characteristics and behavioral patterns associated with churn, enabling data-driven decision-making for customer retention strategies and business growth.

---

## 👨‍💻 Author

**Rushikesh Patil**

Aspiring Data Analyst skilled in:

- Python
- SQL
- Excel
- Power BI
- Tableau
- Machine Learning

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.
