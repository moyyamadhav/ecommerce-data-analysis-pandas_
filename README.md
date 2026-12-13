
# E-commerce Data Cleaning and Analysis using Python Pandas

## Project Overview
This project focuses on cleaning and analyzing a messy e-commerce dataset containing 3,690 records using Python and Pandas.

The main goal is to clean raw data, perform feature engineering, and answer real-world business questions to generate useful insights.

## Dataset
- Total Records: 3,690
- Domain: E-commerce
- Format: CSV
- Data includes customer IDs, product IDs, categories, prices, discounts, payment methods, purchase dates, cities, and customer demographics.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## 1. Data Cleaning
Performed the following data cleaning operations:

- Identified and handled missing values.
- Removed records with missing User_ID.
- Handled missing Product_ID and Category values.
- Converted Price and Discount columns into numeric data types.
- Removed invalid and negative prices.
- Handled invalid discount values.
- Corrected inconsistent category names and payment methods.
- Removed extra spaces and duplicate records.
- Converted Purchase_Date into datetime format.

## 2. Feature Engineering
Created new columns to support further analysis:

- Final_Amount
- Discount_Amount
- Purchase_Year
- Purchase_Month
- Price_Range
- Age-group

These features helped in analyzing sales, discounts, customer age groups, and monthly trends.

## 3. Exploratory Data Analysis (EDA)
Performed exploratory analysis to understand:

- Product category distribution.
- Customer age distribution.
- City-wise customer distribution.
- Payment method usage.
- Monthly purchase trends.
- Sales by customer age group.

## 4. Business Questions
Used Pandas functions like groupby(), sum(), mean(), value_counts(), idxmax(), and corr() to answer business questions.

1. What is the total revenue generated?
2. Which product category generates the highest sales?
3. Which city has the highest sales?
4. Which payment method is the most popular?
5. What is the average order value?
6. How do monthly sales change, and what is the average daily sales?

### Additional Analysis
- What is the average discount given to customers?
- Which age group generates the highest sales?
- How does discount relate to final sales?

## 5. Key Learning
Through this project, I gained hands-on experience in:

- Data Cleaning
- Handling Missing Values
- Data Type Conversion
- Feature Engineering
- Exploratory Data Analysis
- GroupBy Operations
- Business Data Analysis

## 6. Project Files
- project.ipynb – Jupyter Notebook containing the complete analysis.
- cleaned_ecommerce_data.csv – Cleaned dataset.
- Original CSV dataset – Raw dataset used for analysis.

## Conclusion
This project helped me understand how to transform messy raw data into clean, structured data and use Pandas to answer real-world business questions.

I am continuously learning and improving my Data Analytics skills.

## Author
Madhavarao Moyya

GitHub: https://github.com/moyyamadhav
