
# 🌍 Global Electric Vehicle (EV) Market Analysis

## 📌 Project Overview

The **Global Electric Vehicle (EV) Market Analysis** project aims to explore the growth and development of the global electric vehicle market across different countries and years.

This project analyses EV sales, EV stock, powertrain technologies, and public charging infrastructure to identify market trends, country-wise performance, and changes in electric vehicle adoption.

Python-based data analytics techniques are used to clean, process, analyse, and visualise the dataset to generate meaningful insights.

## 🎯 Project Objectives

- Analyse global electric vehicle sales trends over the years.
- Examine EV stock growth across different countries.
- Identify countries with the highest EV sales.
- Compare different EV powertrain technologies: BEV, PHEV, and FCEV.
- Analyse the development of public EV charging infrastructure.
- Calculate year-wise EV sales growth percentages.
- Understand the relationship between EV sales and EV stock.
- Compare historical data with projected EV market trends.

## 📂 Dataset Description

**Dataset:** EV Data by Country 2026

The dataset contains information related to the global electric vehicle market.

Important columns include:

| Column | Description |
|---|---|
| region_country | Country or geographical region |
| category | Historical or projected data category |
| parameter | EV sales, EV stock, charging points, etc. |
| mode | Vehicle or transport mode |
| powertrain | EV technology or charging category |
| year | Year of observation |
| unit | Measurement unit |
| value | Numerical value |
| aggregate_group | Aggregate classification |

## 🛠️ Technologies & Tools Used

- **Python** – Programming language
- **Google Colab** – Development environment
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical calculations
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **Plotly Express** – Interactive visualisation

## 🔍 Project Methodology

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the CSV dataset using Pandas.
- Examined the dataset structure and dimensions.

### 2. Data Understanding
- Checked column names and data types.
- Examined missing values.
- Generated descriptive statistical summaries.
- Identified unique categorical values.

### 3. Data Cleaning
- Standardised column names.
- Handled missing country information.
- Removed records with missing unit information.
- Checked and removed duplicate records.
- Converted numerical columns into appropriate data types.

### 4. Feature Engineering
Created additional columns to support the analysis:

- `year_type` – Identifies historical and projected records.
- `decade` – Groups years into decades.
- `vehicle_unit` – Identifies vehicle-related measurements.
- `value_millions` – Converts vehicle values into millions.

### 5. Exploratory Data Analysis (EDA)
Performed:
- Univariate Analysis
- Bivariate Analysis
- Multivariate Analysis
- Country-wise analysis
- Year-wise analysis
- Powertrain comparison
- Charging infrastructure analysis

### 6. Data Visualisation
Created different visualisations to identify patterns and trends:

- Count Plot
- Histogram with KDE
- Box Plot
- Bar Chart
- Line Chart
- Heatmap
- Regression Plot

### 7. Statistical Analysis
- GroupBy aggregation
- Pivot Table analysis
- Descriptive statistics
- Correlation analysis
- Year-wise percentage growth calculation

## 📊 Key Findings

Based on the analysis results in the notebook:

| Analysis | Key Finding |
|---|---|
| Highest EV Sales Year | 2025 |
| Total EV Sales in 2025 | 5,512,800 vehicles |
| Leading Country | Germany |
| Germany's Total EV Sales | 4,337,040 vehicles |
| Leading Powertrain | BEV |
| BEV Total Sales | 14,342,933 vehicles |
| Highest EV Stock Year | 2025 |
| EV Stock in 2025 | 19,874,000 vehicles |
| Sales and Stock Correlation | 0.946 |

**Note:** These findings represent the filtered records used in the notebook and should not automatically be interpreted as complete global market totals.

## ⚠️ Project Limitations

- Several records contained missing unit information and were excluded during data cleaning.
- The dataset includes country-level and regional/global aggregate records. These require careful handling to avoid double counting.
- Historical and projected data represent different types of information and should be analysed separately.
- Correlation indicates an association between EV sales and EV stock but does not establish causation.
- Results depend on the availability, quality, and consistency of the source dataset.

## 📁 Project Structure

```text
Global-EV-Market-Analysis/
│
├── EV data by country 2026.csv
│
├── Global_Electric_Vehicle_Market_Analysis.ipynb
│
├── EV_Cleaned_Dataset.csv
│
└── README.md
``
