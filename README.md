📌 Project Title

Car Price Data Cleaning and Preprocessing

📖 Project Overview

This project focuses on cleaning and preprocessing a real-world used car sales dataset downloaded from Kaggle.

The dataset contains more than 558,000 rows and 16 columns including:

Year

Brand

Model

Transmission

Condition

Odometer

Market Value (MMR)

Selling Price

Sale Date

Since this is raw real-world data, it contains missing values, inconsistent text values, and incorrect data types.

The goal of this project is to clean and prepare the dataset for further analysis or machine learning.

🛠 Tools & Technologies Used

Python

Pandas

Jupyter Notebook

🔎 Steps Performed
1️⃣ Data Loading

Imported the dataset using pandas

Checked dataset structure using .info() and .shape()

2️⃣ Handling Missing Values

Identified missing values using .isnull().sum()

Removed rows containing null values using dropna()

3️⃣ Removing Duplicates

Checked duplicate rows using .duplicated().sum()

4️⃣ Text Cleaning

Standardized inconsistent values in columns like color and interior

5️⃣ Date Conversion

Converted saledate column to datetime format

Separated date and time into new columns

6️⃣ Renaming Columns

Renamed columns like mmr to market_value

Renamed make to brand

7️⃣ Exporting Cleaned Dataset

Saved the final cleaned dataset as final_cleaned_cars.csv

✅ Final Result

The dataset is now:

Free from missing values

Free from duplicates

Properly formatted

Ready for EDA (Exploratory Data Analysis)

Ready for Machine Learning models

🚀 Future Work

Perform data visualization

Build car price prediction model

Feature engineering

Model evaluation

📌 Author

Vishal Verma
