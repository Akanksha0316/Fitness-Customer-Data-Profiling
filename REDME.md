# Fitness Customer Data Profiling and EDA

## Project Overview
This project performs customer data profiling and exploratory data analysis for a fitness business consisting of gyms and yoga studios.

The objective is to understand customer demographics, membership preferences, visit frequency, purchase behavior and annual spending patterns.

**Dataset Disclaimer:** The dataset used in this project is synthetic and created for educational and analytical practice. It does not contain actual customer records.

## Project Objectives
- Inspect and understand customer data.
- Clean missing, invalid and duplicate values.
- Perform exploratory data analysis.
- Analyze customer demographics and membership preferences.
- Study spending and purchase frequency.
- Create initial customer segments.
- Perform statistical hypothesis testing.
- Present findings through charts and a final report.

## Dataset
- 12,000 customer records.
- 12 original features.
- Raw and cleaned CSV files.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- SciPy

## Data Cleaning
- Missing-value treatment.
- Duplicate ID checking.
- Standardization of categorical values.
- Invalid-value handling.
- Numeric and categorical imputation.
- Customer segmentation.

## Exploratory Data Analysis
- Age distribution.
- Membership distribution.
- Annual spending distribution.
- Spending by membership type.
- Mean spending by city.
- Purchase-frequency segmentation.

## Statistical Analysis
A Welch independent two-sample t-test was used to compare annual spending between Premium and Basic membership customers. The observed difference was statistically significant in this synthetic dataset (p < 0.001).

## Repository Structure
- `fitness_customer_profiling_eda.ipynb` – Analysis notebook.
- `fitness_customers_raw.csv` – Raw dataset.
- `fitness_customers_cleaned.csv` – Cleaned dataset.
- `Charts/` – Visualizations.
- `Reports/` – Final PDF report.

## How to Run
1. Download or clone this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Make the raw CSV available in the notebook's working directory.
4. Install the required libraries using `requirements.txt`.
5. Run the notebook cells in order.

## Limitations
The dataset is synthetic. The analysis is intended for demonstration and learning purposes, not for drawing conclusions about real fitness customers.
