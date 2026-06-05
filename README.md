# Customer Shopping Behaviour Analysis

## Overview

This project focuses on analyzing customer shopping behaviour using data analytics techniques to identify purchasing patterns, customer segments, revenue trends, and subscription behavior. The workflow includes data preprocessing in Python, database analysis using SQL, interactive dashboard creation in Power BI, and project documentation through reports and presentations.

## Dataset

The dataset contains customer shopping information such as:

* Customer demographics
* Purchase amounts
* Product categories
* Subscription status
* Shipping preferences
* Ratings and reviews
* Purchase frequency

The dataset was imported into Python for preprocessing and later stored in a relational database for analytical querying.

## Tools and Technologies Used

* **Python** – Data preprocessing and analysis
* **Pandas** – Data manipulation and cleaning
* **Jupyter Notebook / VS Code** – Development environment
* **PostgreSQL / MySQL / SQL Server** – Database storage and querying
* **SQLAlchemy** – Database connectivity
* **Power BI** – Dashboard creation and visualization
* **Gamma** – Presentation (PPT) generation
* **GitHub** – Version control and project hosting

## Project Workflow

### 1. Data Loading

* Imported dataset using Pandas
* Loaded CSV files into Python environment

### 2. Exploratory Data Analysis (EDA)

* Checked dataset structure using `head()`, `info()`, and `describe()`
* Identified missing values and data distributions
* Analyzed important customer attributes

### 3. Data Cleaning and Feature Engineering

* Standardized column names
* Removed redundant columns
* Created new features such as age groups and purchase frequency metrics
* Performed data transformation for analysis

### 4. Database Integration and SQL Analysis

* Connected Python with SQL database
* Loaded processed data into database tables
* Performed analytical SQL queries to generate business insights

### 5. Dashboard Development

* Created interactive dashboards in Power BI
* Visualized customer segments, revenue trends, and purchase patterns

### 6. Documentation and Presentation

* Generated project report documentation
* Created presentation slides using Gamma

## Dashboard Features

The dashboard provides:

* Customer count and KPIs
* Revenue analysis by category
* Sales trends across demographics
* Subscription behavior insights
* Customer segmentation analysis
* Age-group revenue contribution

## Results and Insights

Key findings from the analysis include:

* Customer purchasing patterns vary across demographics
* Subscription status influences revenue generation
* Certain product categories contribute more significantly to sales
* Customer segmentation helps identify loyal and repeat customers
* Dashboard visualizations improve decision-making and insight generation

## Project Structure

```text
Customer_Shopping_Behaviour_Project/
│
├── customer_shopping_behavior.ipynb
├── shopping_behavior_updated.csv
├── customer_analysis_queries.sql
├── Customer_Shopping_Behaviour_Report.docx
├── dashboard.png
├── presentation.ppt
├── requirements.txt
└── README.md
```

## How to Run

### Clone Repository

```bash
git clone <repository_link>
cd Customer_Shopping_Behaviour_Project
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Jupyter Notebook

```bash
jupyter notebook
```

### Execute SQL Queries

* Import processed data into PostgreSQL / MySQL / SQL Server
* Run SQL scripts from the `.sql` file

### Open Dashboard

* Open Power BI dashboard file (`.pbix`)
* Refresh data connection if required

## Future Improvements

* Add predictive analytics models
* Deploy dashboard online
* Automate data pipelines
* Add real-time analytics integration

## Author

**Shanmukh Reddy**
Data Analytics Project – Customer Shopping Behaviour Analysis
