# Banking Customer Data Analysis & EDA

This project focuses on exploratory data analysis (EDA) of banking customer data to understand customer financial behavior, account distribution, and relationships between income, age, deposits, loans, and account holdings.  
The analysis combines SQL-based data extraction, Python-driven EDA, and Power BI visualization to derive meaningful insights that support banking and financial decision-making.

---

##  Objectives
- Analyze customer demographic and financial attributes  
- Study relationships between income, age, deposits, loans, and account types  
- Identify patterns in savings, checking, credit card usage, and loan behavior  
- Perform correlation and pairwise analysis for financial indicators  
- Present insights through clear visualizations and dashboards  

---

##  Data Source
- Data stored in a MySQL banking database  
- Extracted using SQL queries from a customer table  
- Customer-level financial attributes including  
- Dataset is used strictly for analytical and educational purposes  

---

##  Tools & Technologies
- MySQL – Data storage and querying  
- Python – Data analysis and visualization  
- Pandas & NumPy – Data manipulation and preprocessing  
- Matplotlib & Seaborn – Statistical and pairwise visualizations  
- Power BI – Interactive dashboard creation  
- Jupyter Notebook – Analysis environment  

---

##  Analysis Workflow

### 1. Data Extraction
- Connected Python to a MySQL database using `mysql.connector`  
- Retrieved customer data using SQL queries (`SELECT * FROM customer`)  

### 2. Data Understanding & Preparation
- Inspected schema using `df.info()` and descriptive statistics  
- Identified numerical and categorical columns  
- Prepared subsets of financial variables for focused analysis  

### 3. Exploratory Data Analysis (EDA)
- Analyzed distributions of age, income, deposits, loans, and balances  
- Studied relationships between:  
  - Bank Deposits vs Saving Accounts  
  - Checking Accounts vs Saving Accounts  
  - Checking Accounts vs Foreign Currency Accounts  
  - Estimated Income vs Checking Accounts  
  - Bank Loans vs Credit Card Balance  
- Used pair plots and correlation-style visual analysis to identify financial behavior patterns  

### 4. Visualization
- Created univariate and bivariate plots using Matplotlib and Seaborn  
- Used pairwise plots to understand dependencies between financial indicators  

### 5. Dashboard Development
- Built a Power BI dashboard to visualize:  
  - Customer financial distribution  
  - Account and deposit trends  
  - Loan and credit balance insights  
- Enabled interactive exploration of customer banking behavior  

---

##  Key Insights
- Estimated income shows strong influence on checking account balances  
- Customers with higher deposits often maintain multiple account types  
- Clear relationships exist between bank loans and credit card balances  
- Pairwise analysis highlights clustering in customer financial behavior  
- Visualization helps identify customer segments based on financial profiles  

---

##  Power BI Dashboard
The Power BI dashboard provides:
- High-level view of customer financial metrics  
- Account-wise and loan-wise distribution  
- Interactive filtering for customer analysis  

*(Power BI `.pbix` file included in the repository)*  
