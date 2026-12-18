# Zomato Exploratory Data Analysis (EDA) Project

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of a Zomato restaurant dataset using Python. The analysis explores restaurant categories, customer votes, ratings, online ordering, table booking availability, and approximate cost for two people.

The project uses Pandas for data preparation and analysis, and Matplotlib and Seaborn for data visualization.

## Objectives

- Understand the dataset structure and summary statistics.
- Clean and prepare data for analysis.
- Identify missing values and duplicate records.
- Analyze restaurant categories based on votes, ratings, and cost.
- Explore the relationship between ratings and customer votes.
- Compare ratings based on online-ordering availability.
- Understand table-booking availability.

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Overview

The project uses the supplied Zomato restaurant CSV dataset.

- **Total Records:** 148
- **Total Columns:** 7
- **File Name:** `zomato_data(1).csv`

### Dataset Columns

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## Data Cleaning & Preparation

The following data-cleaning operations were performed:

1. Converted restaurant ratings from text format (e.g., 4.1/5) into numeric values.
2. Standardized column names to lowercase.
3. Renamed the approximate cost column to `approx_cost`.
4. Checked missing values across all columns.
5. Checked duplicate records.

**Data Quality Results:**
- Missing Values: 0
- Duplicate Rows: 0
- Records: 148

## Exploratory Data Analysis

The project explores the following 10 business questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

Visualizations include bar charts, pie charts, scatter plots, histograms, box plots, and heatmaps.

## Key Findings

1. **Most Common Category:** Dining represents 110 out of 148 records (74.3%).
2. **Highest Customer Votes by Category:** Dining received the highest total votes (20,363).
3. **Table Booking:** Only 8 restaurants (5.4%) offer table booking, while 140 (94.6%) do not.
4. **Most Voted Restaurant:** Empire Restaurant leads with 4,884 votes, followed by Meghana Foods with 4,401 votes.
5. **Rating and Votes:** A moderate positive correlation exists between ratings and votes (approximately 0.49).
6. **Highest Average Rating:** Other category has the highest average rating of 3.91.
7. **Overall Ratings:** The average rating is 3.63, the median is 3.7, and the most frequent rating is 3.8.
8. **Highest Average Cost:** Buffet restaurants have the highest average approximate cost for two (671.43).
9. **Online Ordering:** Restaurants offering online ordering have a higher average rating (3.86) than those without online ordering (3.49).
10. **Online Ordering by Category:** Dining has the highest number of records without online ordering (77).

## Conclusion

The analysis shows that Dining is the largest restaurant category and receives the highest total customer votes. Buffet restaurants have the highest average cost for two people, while the Other category has the highest average rating.

Table booking is uncommon in the dataset. Restaurants offering online ordering also show higher average ratings than those without this facility.

This project demonstrates how Python libraries can be used to clean, analyze, and visualize restaurant data to identify meaningful patterns and insights.

