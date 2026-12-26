# E-commerce Sales and Customer Behaviour Analysis

**Project status:** Work in progress  
**Current milestone:** Data loading, exploratory data analysis, data quality investigation, and initial data cleaning and transformation.

## 1. Project Overview

This project focuses on analysing an online retail transaction dataset to understand sales performance and customer purchasing behaviour.

I am using Python for data analysis and cleaning, and I plan to use PostgreSQL for SQL-based business analysis. The final stage will include visualisations and business insights.

The main objectives are:

- Understand the structure and quality of retail transaction data.
- Investigate missing values, duplicate records, cancellations, and unusual transactions.
- Clean and transform the dataset using documented decisions.
- Analyse sales trends, products, countries, and customer behaviour.
- Use SQL queries in PostgreSQL for business analysis.
- Present findings through visualisations and meaningful interpretations.

## 2. Dataset

**Dataset:** Online Retail  
**Source:** UCI Machine Learning Repository  
**Link:** https://archive.ics.uci.edu/dataset/352/online+retail

The dataset contains transactions from a UK-based online retail business.

The original dataset contains **541,909 rows and 8 columns**.

| Column | Description |
|---|---|
| InvoiceNo | Invoice number for a transaction |
| StockCode | Product code |
| Description | Product description |
| Quantity | Number of items in the transaction line |
| InvoiceDate | Date and time of the transaction |
| UnitPrice | Price per unit |
| CustomerID | Customer identifier |
| Country | Customer's country |

Each row represents a product line on an invoice. Therefore, one invoice can contain multiple rows.

## 3. Tools and Technologies

- **Python** – Main programming language
- **NumPy** – Numerical operations
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **Jupyter Notebook** – Interactive analysis
- **PostgreSQL** – Planned SQL-based analysis
- **Git and GitHub** – Version control and project management

## 4. Project Structure

```text
ecommerce-sales-analysis/
│
├── data/
│   └── raw/
│       └── Online Retail.xlsx
│
├── notebooks/
│   └── ecommerce_analysis.ipynb
│
├── visuals/
│
├── README.md
├── requirements.txt
└── .gitignore
```

The raw dataset and virtual environment are excluded from GitHub to avoid uploading large or unnecessary files.

## 5. Work Completed So Far

### Step 1 – Project Setup
- Created the project folder and organised the directory structure.
- Set up a Python virtual environment.
- Installed the required libraries.
- Configured VS Code and Jupyter Notebook.

### Step 2 – Dataset Loading
- Downloaded the Online Retail dataset from UCI.
- Loaded the Excel workbook using Pandas.
- Checked the dataset dimensions and column names.

### Step 3 – Initial Exploratory Data Analysis
- Viewed sample records.
- Examined data types and summary statistics.
- Checked the structure of the transaction data.
- Identified fields that need special handling.

### Step 4 – Missing-Value Investigation
- Identified missing values in `CustomerID` and `Description`.
- Found that 135,080 rows have missing customer identifiers.
- Investigated how missing customer identifiers affect transaction-level analysis.

### Step 5 – Data Quality Investigation
- Examined duplicate transaction rows.
- Investigated cancellation invoices and negative quantities.
- Checked zero and negative unit prices.
- Compared transactions with and without customer identifiers.

### Step 6 – Missing Description Handling
- Investigated missing product descriptions using product codes.
- Standardised product codes for matching.
- Filled missing descriptions only where a unique description mapping was available.
- Left unresolved descriptions unchanged rather than guessing.

### Step 7 – Data Cleaning and Transformation
- Created a separate working DataFrame to preserve the original data.
- Inspected exact duplicate rows and retained them pending further validation.
- Corrected relevant data types.
- Investigated unusual quantity and price values without automatically deleting them.
- Created a separate sales subset for selected sales analyses.
- Added calculated fields such as revenue and date-related features.
- Performed final data checks.

## 6. Important Data-Handling Decisions

Some records require careful interpretation before they can be used in business analysis.

- Missing `CustomerID` values are retained because these transactions can still contribute to overall sales analysis.
- Missing descriptions are filled only when a reliable product-code mapping is available.
- Duplicate rows are not automatically removed because identical transaction lines may require further investigation.
- Cancellation invoices and negative quantities are retained in the working dataset.
- Zero or negative prices are investigated rather than automatically treated as invalid.
- A separate sales subset is used when an analysis requires positive quantities and prices and excludes invoice numbers beginning with `C`.

These decisions help avoid losing potentially useful transaction information.

## 7. Revenue Calculation

Revenue is calculated at the transaction-line level:

**Revenue = Quantity × UnitPrice**

Revenue represents recorded sales value, not profit. The treatment of cancellations, returns, and unusual transactions depends on the filters used in each analysis.

## 8. Planned Work

The following stages are planned:

### Sales Analysis
- Total sales and revenue trends.
- Monthly and yearly sales patterns.
- Top-performing products.
- Country-wise sales performance.
- Order-level analysis and average order value.

### Customer Behaviour Analysis
- Customer purchase frequency.
- Customer revenue contribution.
- Identification of high-value customers.
- Customer purchasing patterns.

### PostgreSQL Integration
- Store the prepared dataset in PostgreSQL.
- Perform analysis using SQL queries.
- Practise filtering, grouping, aggregation, joins, CTEs, and window functions.

### Data Visualisation
- Create meaningful charts using Matplotlib and Seaborn.
- Present important sales and customer behaviour findings.
- Explain the business meaning of the results.

## 9. How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/Harish-kumar24130/ecommerce-sales-analysis.git
```

2. Move into the project directory:

```bash
cd ecommerce-sales-analysis
```

3. Create and activate a virtual environment:

```bash
python -m venv ecommerce_env
```

On Windows PowerShell:

```powershell
.\ecommerce_env\Scripts\Activate.ps1
```

4. Install the required libraries:

```bash
pip install -r requirements.txt
```

5. Download the Online Retail Excel dataset from the UCI link given above.

6. Place `Online Retail.xlsx` inside:

```text
data/raw/
```

7. Open `notebooks/ecommerce_analysis.ipynb` in VS Code or Jupyter Notebook and run the cells.

## 10. Current Status

The project has completed its initial exploration, data quality investigation, and first round of cleaning and transformation.

**Next milestone:** Sales analysis using Python and PostgreSQL, followed by visualisation and business insights.

This project is being developed step by step, with an emphasis on understanding the data and documenting the reasoning behind analysis and cleaning decisions.