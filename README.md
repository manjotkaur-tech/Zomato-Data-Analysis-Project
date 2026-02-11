Zomato Data Analysis Project
📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Zomato Bangalore restaurant dataset to understand restaurant trends, customer preferences, pricing patterns, and service features such as online ordering and table booking.

The project demonstrates a complete data analysis pipeline, starting from raw data cleaning to meaningful visual insights using Python.

📂 Dataset Information

Dataset Size: 51,717 rows × 17 columns

Source: Zomato restaurant data (Bangalore)

The dataset includes information about:

Online ordering & table booking

Restaurant types & cuisines

Ratings & votes

Approximate cost for two people

Restaurant categories and locations

🛠️ Tools & Libraries Used

Python

Pandas – data cleaning & manipulation

NumPy – numerical operations

Matplotlib & Seaborn – data visualization

Jupyter Notebook

🧹 Data Cleaning & Preprocessing
1️⃣ Dropped Unnecessary Columns

Removed columns that were not useful for analysis:

url

address

name

phone

location

dish_liked

reviews_list

menu_item

2️⃣ Handling Missing Values

Restaurant Type (rest_type) → Filled using mode (Quick Bites)

Cuisines → Filled using most common cuisine (North Indian)

Approx Cost for Two People

Removed commas

Converted to numeric

Filled missing values using mean cost

Ratings

Extracted numeric ratings from values like 4.1/5

Replaced NEW and - with NaN

Filled missing ratings using mean rating

3️⃣ Rating Column Processing

Extracted numeric rating values

Converted rating to float

Dropped original rate column after processing

4️⃣ Duplicate Removal

Checked and removed duplicate rows to ensure data quality

🏷️ Restaurant Type Standardization

Fixed spelling inconsistencies (e.g., cafee → cafe)

Selected only the first restaurant type when multiple were present

Standardized capitalization

Mapped service categories (listed_in(type)) to restaurant types where needed

Final restaurant types were clean, consistent, and meaningful

🔢 Feature Engineering

Converted:

online_order: Yes → 1, No → 0

book_table: Yes → 1, No → 0

This made the data suitable for analysis and visualization.

📊 Exploratory Data Analysis & Visualizations
🔹 Top Restaurant Types

Quick Bites dominate the market

Followed by Casual Dining and Cafes

🔹 Online Ordering Analysis

Majority of restaurants support online ordering

Indicates strong demand for delivery-based services

🔹 Table Booking Analysis

Fewer restaurants provide table booking

Mostly available in Casual Dining & premium restaurants

🔹 Rating Distribution

Ratings are mostly concentrated between 3.5 – 4.0

Indicates moderate to high customer satisfaction overall

🔹 Approximate Cost for Two People

Most restaurants fall in the ₹300–₹700 range

Budget-friendly dining dominates Bangalore restaurants

🔹 Online vs Offline Ratings

Restaurants offering online ordering tend to receive slightly higher ratings

Suggests convenience plays a role in customer satisfaction

💡 Key Insights Summary

Quick Bites are the most common restaurant type in Bangalore

Online ordering availability positively impacts ratings

Casual Dining restaurants are more likely to support table booking

Most restaurants are affordable and budget-focused

Cleaned and processed data provides a strong base for further ML modeling

📁 Project Structure
📦 Zomato-Data-Analysis
 ├── 📄 zomato_analysis.ipynb
 ├── 📄 zomato.csv
 └── 📄 README.md

🎯 Learning Outcomes

Hands-on experience with real-world messy data

Strong understanding of EDA workflow

Improved skills in:

Data cleaning

Feature engineering

Visualization

Insight generation

 Future Enhancements

Build a machine learning model to predict restaurant ratings

Create an interactive dashboard (Power BI / Tableau)

Perform location-wise & cuisine-based deep analysis



Manjot Kaur
Aspiring Data Analyst | Python | Data Analysis
