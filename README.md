# Customer Shopping Behaviour Analysis

An end-to-end Data Analytics project focused on understanding customer purchasing patterns, shopping preferences, and business insights using Python, SQL, and Power BI.

## 1. Project Overview

The **Customer Shopping Behaviour Analysis** project aims to analyze customer purchasing behaviour and identify meaningful patterns from shopping data.

This project follows a complete data analytics workflow, starting with data loading and Exploratory Data Analysis (EDA) in Python, followed by data cleaning, SQL analysis using MySQL, and interactive dashboard development in Power BI.

A detailed analytical report and presentation were also created using Gamma AI to communicate the findings effectively.

## 2. Dataset

The project uses a Customer Shopping Behaviour dataset containing customer demographics, purchasing information, product categories, and shopping preferences.

**Key Features:**
- Customer ID
- Age
- Gender
- Item Purchased
- Category
- Purchase Amount
- Review Rating
- Frequency of Purchases
- Subscription Status
- Shipping Type

The dataset was explored, cleaned, and prepared before performing further analysis.

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib & Seaborn | Data visualization and EDA |
| MySQL | SQL queries and business analysis |
| Power BI | Interactive dashboard creation |
| Gamma AI | Project presentation |

## 4. Project Workflow

### Step 1: Data Loading
- Imported the dataset into Python using Pandas.
- Examined dataset dimensions, columns, and data types.
- Reviewed initial records and dataset structure.

### Step 2: Exploratory Data Analysis (EDA)
- Analyzed customer demographics and purchasing patterns.
- Explored product categories and purchase amounts.
- Examined customer ratings and shopping frequency.
- Used visualizations to identify trends and patterns.

### Step 3: Data Cleaning & Preprocessing
- Checked missing and duplicate values.
- Handled data inconsistencies.
- Corrected data types where required.
- Prepared the dataset for SQL analysis and visualization.

### Step 4: SQL Analysis Using MySQL
- Imported the cleaned dataset into MySQL.
- Performed business analysis using SQL queries.
- Used aggregate functions and filtering.
- Applied GROUP BY, HAVING, CASE statements, CTEs, and window functions.
- Analyzed customer behaviour and product-related trends.

### Step 5: Power BI Dashboard
- Connected the analyzed data to Power BI.
- Created KPI cards to display important metrics.
- Developed interactive charts for category-wise and age-group analysis.
- Added slicers for subscription status, gender, category, and shipping type.

### Step 6: Report & Presentation
- Created a detailed report summarizing the project analysis.
- Prepared a PowerPoint presentation using Gamma AI.
- Presented the project workflow and key findings in a structured format.

## 5. Power BI Dashboard

The interactive dashboard provides an overview of customer shopping behaviour and purchasing patterns.

### Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Customers | 3.9K |
| Average Purchase Amount | $59.76 |
| Average Review Rating | 3.75 |

### Dashboard Analysis

- **Subscription Analysis:** 73% non-subscribed customers and 27% subscribed customers.
- **Revenue by Category:** Compares revenue generated across Clothing, Accessories, Footwear, and Outerwear.
- **Sales by Category:** Displays category-wise sales distribution.
- **Revenue by Age Group:** Compares revenue across different customer age groups.
- **Sales by Age Group:** Shows purchasing distribution across age groups.

### Dashboard Preview

![Customer Behaviour Dashboard](images/dashboard.png)

## 6. Key Results & Insights

The analysis provides an overview of customer shopping behaviour:

- The dataset contains approximately 3.9K customers.
- Non-subscribed customers represent 73% of the customer base.
- Clothing has the highest revenue and sales among the displayed product categories.
- Accessories is the second-highest category in revenue and sales.
- Customer purchasing patterns were compared across four age groups: Young Adult, Middle-aged, Adult, and Senior.
- The average purchase amount is $59.76, with an average review rating of 3.75.

These findings help understand customer preferences, purchasing patterns, and category-level performance.

## 7. Project Deliverables

- Python notebook containing EDA and data cleaning.
- SQL queries for business analysis.
- Interactive Power BI dashboard.
- Detailed analytical report.
- Project presentation created using Gamma AI.

## 8. How to Run

### Prerequisites
- Python 3.x
- Jupyter Notebook
- MySQL Server
- Power BI Desktop

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd <your-project-folder>
```

### Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn mysql-connector-python sqlalchemy pymysql
```

### Step 3: Run Python Analysis

- Open the Jupyter Notebook.
- Load the dataset.
- Execute the notebook cells to perform EDA and data cleaning.

### Step 4: Execute SQL Queries

- Start your MySQL Server.
- Create the required database and table.
- Import the cleaned dataset.
- Execute the SQL queries provided in the project.

### Step 5: Open Power BI Dashboard

- Open the `.pbix` file in Power BI Desktop.
- Update the data source if required.
- Refresh the data to explore the interactive dashboard.

**Note:** Update the repository URL, dataset path, and MySQL connection details according to your local setup. Do not upload database passwords or credentials to GitHub.

## 9. Author

**Varun Singh**

Aspiring Data Analyst

- GitHub: [varunsingh]
