# Retail Orders Data Analysis

## 📌 Project Overview

This project performs an end-to-end analysis of retail order data, covering the complete data pipeline from data acquisition to business insights.

The workflow includes data extraction from Kaggle, data cleaning and feature engineering using Python, loading data into SQL Server, and performing analytical SQL queries to answer key business questions related to sales, revenue, and growth trends.

The goal of this project is to demonstrate **data analysis, SQL analytics, and basic data engineering skills** in a real-world business context.

---

## 📊 Dataset

**Source:** Kaggle (Retail Orders Dataset)  
**Format:** CSV file  

### Description
The dataset contains retail order information including order dates, product categories, sub-categories, regions, list prices, discount percentages, quantities, and sales-related attributes.

### Engineered Columns
The following columns were derived during data preprocessing using **pandas**:

- **`discount`** → Calculated using `discount_percent` and `list_price`
- **`sale_price`** → Final selling price after applying the discount
- **`profit`** → Calculated using sale price and cost

All feature engineering and transformations were performed in Python before loading the cleaned data into **SQL Server** for analysis.

---

## 🛠️ Tech Stack & Tools

**Programming Language:**  
- Python  

**Libraries:**  
- pandas  
- numpy  
- matplotlib  
- seaborn  
- sqlalchemy  
- pyodbc  

**Database:**  
- SQL Server  

**Data Source:**  
- Kaggle API  

**Environment:**  
- Jupyter Notebook  

---

## 🔄 Project Workflow

### Data Extraction
- Dataset downloaded using the Kaggle API.

### Data Cleaning & Feature Engineering
- Handled missing values  
- Standardized column names  
- Created calculated fields such as `discount`, `sale_price`, and `profit`

### Data Loading
- Cleaned dataset loaded into SQL Server using SQLAlchemy and pyodbc.

### SQL Analysis
- Analytical SQL queries written to extract business insights.

### Visualization
- Key trends and insights visualized using matplotlib and seaborn.

---

## 📁 Repository Structure

```
retail-orders-analysis/
│
├── README.md                    # Project overview and instructions
├── requirements.txt             # Python dependencies
├── .gitignore                   # Ignored files
│
├── data/                        # Dataset folder
│   └── orders.csv
│
├── retail_orders_analysis.ipynb # Jupyter Notebook
│
├── sql/                         # SQL queries
│   └── analysis_queries.sql
│
└── results/                     # Visualizations and outputs
    └── visualizations.png
```

---

## 🧮 SQL Analysis Performed

The following business questions were answered using SQL queries:

- Top 10 highest revenue-generating products  
- Top 5 best-selling products by region  
- Month-over-month sales comparison for 2022 vs 2023  
- Best sales month for each product category  
- Sub-category with the highest growth across years  

📄 All SQL queries are available in:  
**`sql/analysis_queries.sql`**

---

## 📈 Key Insights

- A small subset of products contributes significantly to total revenue.  
- Certain regions consistently outperform others in sales volume.  
- Seasonal trends strongly affect monthly sales performance.  
- Specific sub-categories show strong year-over-year growth potential.  

---

## ▶️ How to Run This Project

1. **Clone the repository**
```bash
git clone https://github.com/your-username/retail-orders-analysis.git
```

2. **Install required dependencies**
```bash
pip install -r requirements.txt
```

3. **Open the Jupyter Notebook**
```bash
jupyter notebook retail_orders_analysis.ipynb
```

4. **Ensure SQL Server is running**
- Update database connection details in the notebook if needed.

---

## 📌 Notes

- This project focuses on **analysis and SQL querying**, not model building.  
- The notebook contains step-by-step explanations for clarity and reproducibility.  
- The repository follows clean and professional project structuring suitable for portfolios.

---

## 👋 Connect with Me

I’m always happy to discuss data analysis, Python, SQL, or potential collaboration opportunities. Feel free to reach out:

- **LinkedIn:** https://www.linkedin.com/in/maryam-r  
- **Email:** maryam.rashid.da@gmail.com
