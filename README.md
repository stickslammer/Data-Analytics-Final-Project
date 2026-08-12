# Monterey County Housing Market Analysis, 2015–2025

An analysis of Monterey County housing prices, inventory, mortgage rates, inflation, and unemployment from 2015 through 2025.

[![Monterey County Housing Market dashboard](images/Monterey_County_Housing_Dashboard.png)](https://public.tableau.com/app/profile/shane.tyler/viz/Monterey_County_Annual_Analysis_2015_2025/Dashboard1_1)

*Click the dashboard preview to open the interactive Tableau Public visualization.*


## Project Links

* [Interactive Tableau Dashboard](https://public.tableau.com/app/profile/shane.tyler/viz/Monterey_County_Annual_Analysis_2015_2025/Dashboard1_1)
* [Jupyter Analysis Notebook](notebooks/Monterey_County_Housing_Market_Analysis.ipynb)
* [Processed Annual Dataset](data/processed/Monterey_County_Annual_Analysis_2015_2025.csv)

## Project Summary

This capstone project examines how the Monterey County housing market evolved between 2015 and 2025. It combines housing and economic data to evaluate changes in median home prices, active listings, mortgage rates, inflation, and unemployment.

The project was completed as part of the Google Data Analytics Professional Certificate and demonstrates data cleaning, transformation, exploratory analysis, statistical comparison, visualization, and presentation skills.

## Business Problem

Monterey County experienced substantial housing-price growth during a period marked by changing inventory levels, historically low mortgage rates, pandemic-era disruption, and later increases in borrowing costs.

Understanding how these factors moved together can help housing-market stakeholders interpret past conditions and make better-informed decisions.

## Research Question

**How has the Monterey County housing market evolved from 2015 through 2025, what factors were associated with those changes, and what trends could inform homebuyers, sellers, and local policymakers?**

## Stakeholders

* Prospective Monterey County homebuyers
* Current homeowners and sellers
* Real-estate professionals
* Housing and community-development policymakers
* Researchers studying regional housing affordability

## Business Tasks

* Measure the change in Monterey County median home prices.
* Identify periods of unusually rapid price appreciation.
* Compare housing prices with available inventory.
* Examine the relationship between mortgage rates and annual price growth.
* Evaluate inflation and unemployment alongside housing-market trends.
* Present the findings in an accessible Tableau dashboard.

## Data Sources

The analysis uses publicly available housing and economic datasets covering:

* Monterey County median home prices
* Monterey County active housing listings
* Average 30-year fixed mortgage rates
* Consumer Price Index data
* Monterey County unemployment rates

Raw source files are retained in the `data/raw` directory, while cleaned and analysis-ready files are stored separately to preserve the project’s data lineage.

## Tools Used

* Python
* pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Tableau Public
* Google Sheets
* Git and GitHub

## Data Preparation

The source datasets were reviewed for missing values, inconsistent formatting, data types, and date coverage.

Preparation included:

* Converting dates into consistent annual periods
* Calculating annual averages from monthly observations
* Converting currency and percentage fields into numeric values
* Calculating year-over-year home-price changes
* Combining the cleaned datasets by year
* Preserving unavailable observations as missing values rather than creating estimates

The final processed dataset contains 11 annual observations and seven variables.

## Analysis

The analysis included:

* Descriptive statistics
* Home-price trend analysis
* Housing inventory comparisons
* Mortgage-rate and price-growth comparisons
* Scatter plots with linear regression lines
* Pearson correlation analysis
* Headline market-change calculations

Because the dataset contains a limited number of annual observations, the reported relationships should be interpreted as associations rather than evidence of causation.

## Key Findings

* Monterey County’s annual median home price increased **94.3%**, from **$485,500 in 2015** to **$943,250 in 2025**.
* Median home prices grew at a **6.9% compound annual growth rate** over the ten-year period.
* Average active listings declined **59.6% between 2019 and 2021**, coinciding with the period of fastest home-price appreciation.
* Active listings and median home prices had a strong negative correlation of approximately **-0.86**.
* Average mortgage rates and year-over-year home-price growth had a negative correlation of approximately **-0.73**.
* Active listings recovered **67.8% between 2021 and 2025**.
* Average mortgage rates increased by **3.64 percentage points between 2021 and 2025**.
* Although inventory recovered and borrowing costs increased, median home prices remained near record highs while annual price growth slowed considerably.

## Tableau Dashboard

Explore the interactive visualization:

**[View the Monterey County Housing Market Dashboard](https://public.tableau.com/app/profile/shane.tyler/viz/Monterey_County_Annual_Analysis_2015_2025/Dashboard1_1)**

The dashboard presents:

* Median home-price growth from 2015–2025
* Home prices compared with active listings
* Mortgage rates compared with annual home-price growth
* Headline market-change indicators

## Recommendations

* Homebuyers should evaluate inventory and mortgage-rate conditions together rather than relying only on recent price changes.
* Sellers should account for slower price appreciation and higher financing costs when setting expectations.
* Policymakers should continue monitoring housing supply because the analysis shows a strong association between limited inventory and higher prices.
* Future analysis should include monthly or quarterly observations, income data, building permits, sales volume, and affordability measures.

## Limitations

* The analysis uses a relatively small annual dataset.
* Housing inventory data are available only from 2017 onward.
* Annual averages can conceal short-term and seasonal changes.
* Countywide figures do not show differences among individual cities or neighborhoods.
* Correlation does not establish that one variable directly caused another to change.
* Other factors—including household income, population movement, construction, and local land-use policy—were outside the scope of this analysis.

## Repository Structure

```text
Data-Analytics-Final-Project/
├── data/
│   ├── raw/
│   ├── cleaned/
│   └── processed/
├── documentation/
├── notebooks/
│   └── Monterey_County_Housing_Market_Analysis.ipynb
├── .gitignore
└── README.md
```

## How to Reproduce the Analysis

1. Clone or download this repository.
2. Install Python, Jupyter Notebook, pandas, NumPy, Matplotlib, and Seaborn.
3. Open the repository’s root directory.
4. Launch `notebooks/Monterey_County_Housing_Market_Analysis.ipynb`.
5. Run the notebook cells in order from top to bottom.

## Author

**Shane Tyler**

Google Data Analytics Professional Certificate candidate
Monterey County, California
