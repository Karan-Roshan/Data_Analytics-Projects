# Zomato Restaurant Analytics

An end-to-end data analytics project on Zomato restaurant listings in Bangalore. The project takes raw restaurant data, cleans it with Python, analyzes it with SQL, and presents the results in an interactive Power BI dashboard.

The goal is simple: understand what the Bangalore restaurant market looks like, including where restaurants are concentrated, which cuisines are most common, how restaurants are rated, how much a meal typically costs, and how widely online ordering and table booking are offered.

---

## Dashboard Preview

![Zomato Restaurant Analytics Dashboard](03_PowerBI/zomato_dashboard_screenshot.png)

The dashboard includes KPI cards, location and cuisine breakdowns, a rating distribution, cost comparison by category, and slicers for location, online ordering, and table booking.

---

## Key Metrics

| Metric | Value |
|---|---|
| Total restaurant listings | 51,717 |
| Unique locations | 93 |
| Average restaurant rating | 3.70 out of 5 |
| Average cost for two | Rs. 554.39 |
| Median cost for two | Rs. 400 |
| Total votes | About 15 million |
| Listings with online ordering | 58.87% |
| Listings with table booking | 12.47% |
| Correlation between votes and rating | 0.43 |

---

## Key Insights

1. **BTM is the busiest area.** It has the most listings (5,124), followed by HSR, Koramangala 5th Block, JP Nagar, and Whitefield.
2. **North Indian food leads.** North Indian is the most frequently listed cuisine (2,913 listings), with North Indian + Chinese and South Indian close behind.
3. **Quick Bites dominate.** Quick Bites (19,132 listings) and Casual Dining (10,330 listings) are the most common restaurant types.
4. **Most ratings fall between 3.5 and 4.2.** Ratings range from 1.8 to 4.9, and the distribution is centered around 3.7 to 3.9.
5. **Online ordering is common, table booking is not.** Nearly 6 in 10 listings accept online orders, while only about 1 in 8 offer table booking.
6. **Eating out is mostly affordable.** Half of all listings cost Rs. 400 or less for two people. Drinks and nightlife, pubs and bars, and buffets are the most expensive categories, while desserts and delivery are the cheapest.
7. **Popular places tend to rate higher.** There is a moderate positive relationship (0.43) between the number of votes and the rating.

---

## Tools and Technologies

| Stage | Tools |
|---|---|
| Data cleaning and exploration | Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook |
| Data analysis | MySQL |
| Visualization and reporting | Power BI |
| Version control | Git and GitHub |

---

## Project Workflow

### 1. Data Cleaning with Python

Notebook: [01_Python/Zomato_Restaurant_Analysisss.ipynb](01_Python/Zomato_Restaurant_Analysisss.ipynb)

The raw dataset has 51,717 rows and 17 columns. The main cleaning steps were:

- Removed columns not needed for analysis: `url`, `address`, `phone`, `reviews_list`, `menu_item`, and `dish_liked` (over 54% missing).
- Cleaned the `rate` column by removing the "/5" suffix and converting it to a number. Non-numeric values such as "NEW" and "-" were treated as missing.
- Cleaned the cost column by removing commas, converting it to a number, and filling the 346 missing values with the median (Rs. 400).
- Filled missing `location`, `rest_type`, and `cuisines` values with "Unknown".
- Renamed columns to be SQL-friendly, for example `approx_cost(for two people)` became `approx_cost_for_two`.
- Exported the final cleaned dataset (51,717 rows, 11 columns) to CSV.

The notebook also includes exploratory charts for top locations, top cuisines, rating distribution, online ordering share, cost distribution, and votes versus ratings.

### 2. Data Analysis with SQL

Script: [02_SQL/Zomato_Restaurant_Analytics.sql](02_SQL/Zomato_Restaurant_Analytics.sql)

The cleaned data was loaded into a MySQL table, and a cleaned view (`vw_zomato_cleaned`) was created on top of it. The queries cover:

- Dataset overview and missing value checks
- Top 10 locations by number of listings
- Restaurant category and restaurant type distribution
- Most common cuisine combinations
- Online ordering and table booking availability, overall and by location
- Rating distribution and rating categories (Excellent, Good, Average, Below Average)
- Top rated restaurants with at least 100 votes
- Average rating by location, ranked with `DENSE_RANK()`
- Average cost by restaurant category
- Price segments (Budget, Moderate, Premium) and their average ratings
- Top 3 restaurants in each location using window functions
- Most voted restaurants
- An overall summary query for the main KPIs

SQL concepts used include aggregate functions, `CASE` statements, subqueries, views, common table expressions (CTEs), and window functions.

### 3. Dashboard with Power BI

File: [03_PowerBI/zomato_analysis_dashboard.pbix](03_PowerBI/zomato_analysis_dashboard.pbix)

The dashboard brings the analysis together on a single page:

- **KPI cards:** total listings, average rating, average cost for two, and total votes
- **Online ordering availability:** listings with and without online ordering
- **Table booking availability:** share of listings that offer table booking
- **Restaurant type distribution:** breakdown of restaurant formats
- **Top 10 restaurant locations:** areas with the most listings
- **Average cost by restaurant category:** pricing comparison across categories
- **Restaurant rating distribution:** how ratings are spread
- **Cuisine popularity analysis:** most common cuisines
- **Filters:** location, online ordering, and table booking

### 4. Report

File: [04_Report/Zomato_Restaurant__Analysis_Report.pdf](04_Report/Zomato_Restaurant__Analysis_Report.pdf)

A written report that summarizes the approach, analysis, and findings.

---

## Repository Structure

```
Zomato-Restaurant-Analytics/
|
|-- 01_Python/
|   |-- Zomato_Restaurant_Analysisss.ipynb     Data cleaning and exploratory analysis
|
|-- 02_SQL/
|   |-- Zomato_Restaurant_Analytics.sql        SQL queries for business analysis
|
|-- 03_PowerBI/
|   |-- zomato_analysis_dashboard.pbix         Power BI dashboard file
|   |-- zomato_dashboard_screenshot.png        Dashboard preview image
|
|-- 04_Report/
|   |-- Zomato_Restaurant__Analysis_Report.pdf Project report
|
|-- README.md
```

---

## How to Run This Project

1. **Get the dataset.** Download the Zomato Bangalore restaurants dataset (`zomato.csv`) and place it at `01_Dataset/raw data/zomato.csv`. The dataset is not included in this repository because of its size.
2. **Clean the data.** Open the notebook in `01_Python` and run all cells. The cleaned file will be saved to `01_Dataset/cleaned data/zomato_cleaned.csv`.
3. **Run the SQL analysis.** Create the database and table using the script in `02_SQL`, import the cleaned CSV into the `zomato_restaurants` table, and run the queries.
4. **Open the dashboard.** Open the `.pbix` file in Power BI Desktop. If needed, update the data source path to point to your cleaned CSV file.

---

## Data Notes and Limitations

- Each row is a restaurant **listing**, not necessarily a unique restaurant. The same restaurant can appear more than once under different categories.
- **Votes** reflect user engagement on the platform. They are not customer counts or order counts.
- **Approximate cost for two** is an estimate shown on the platform. It is not actual revenue.
- About 19% of listings have no valid rating (mostly new restaurants). These were kept in the data but excluded from rating calculations.

---

## What I Learned

This project gave me hands-on experience with a complete analytics workflow: cleaning messy real-world data, writing analytical SQL queries, and turning the results into a clear, interactive dashboard. It also showed me how Python, SQL, and Power BI each play a different role and work well together in a single project.

---

## Contact

If you have any feedback or questions about this project, feel free to reach out through GitHub.
