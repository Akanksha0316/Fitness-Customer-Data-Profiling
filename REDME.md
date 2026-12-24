# Fitness Customer Data Profiling and Exploratory Data Analysis

## Project Overview
This project focuses on customer data profiling, data cleaning, exploratory data analysis (EDA), and customer segmentation for a fitness business consisting of gyms and yoga studios.

The objective is to understand customer demographics, membership preferences, visit frequency, purchasing behaviour, and annual spending patterns using Python.

**Note:** The dataset used in this project is synthetic and created for learning and demonstration purposes. It does not contain actual customer records from a fitness company.

## Objectives
- Understand and inspect customer data.
- Identify missing values, duplicate records, and invalid entries.
- Clean and preprocess the dataset using Pandas.
- Perform exploratory data analysis.
- Visualize customer demographics and spending patterns.
- Create initial customer segments.
- Perform a statistical comparison of membership groups.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Jupyter Notebook

## Project Structure
- `fitness_customer_profiling_eda.ipynb` – Complete data profiling, cleaning, analysis, and segmentation.
- `fitness_customers_raw.csv` – Original synthetic dataset.
- `fitness_customers_cleaned.csv` – Cleaned customer dataset.
- `Charts/` – EDA visualizations.
- `Reports/` – Final project report.
- `requirements.txt` – Required Python libraries.

## Dataset Information
- 12,000 customer records
- 12 original customer attributes
- Customer demographics
- Membership information
- Preferred fitness activities
- Visit and purchase frequency
- Annual customer spending

## Data Cleaning
The following preprocessing steps were performed:
- Handled missing values.
- Removed duplicate customer IDs.
- Standardized categorical values and whitespace.
- Identified and handled invalid age, spending, and visit values.
- Applied median and mode imputation where appropriate.
- Created additional customer segmentation columns.

## Exploratory Data Analysis
The analysis includes:
- Customer age distribution
- Membership type distribution
- Annual spending distribution
- Average spending by membership type
- Average spending by city
- Purchase frequency segmentation

## Statistical Analysis
A Welch's independent two-sample t-test was used to compare annual spending between Premium and Basic membership groups.

The result is reported as p < 0.001 for this synthetic dataset. This demonstrates the statistical testing process and should not be interpreted as evidence about actual fitness customers or as a causal conclusion.

## Customer Segmentation
Customers were grouped based on:
- Annual spending levels: Low, Mid, High, and Top.
- Annual purchase frequency: Occasional, Regular, Frequent, and Very Frequent.

## How to Run the Project
1. Clone or download this repository.
2. Install the required libraries:

   `pip install -r requirements.txt`

3. Open the Jupyter Notebook:

   `fitness_customer_profiling_eda.ipynb`

4. Run the notebook cells in sequence.

## Key Learning Outcomes
- Data profiling and preprocessing
- Handling missing and invalid data
- Exploratory data analysis
- Data visualization
- Statistical hypothesis testing
- Customer segmentation

## Author
**Akanksha Yadav**

GitHub: [Akanksha0316](https://github.com/Akanksha0316)
