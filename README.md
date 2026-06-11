Caribbean Food Brand Competitive Analysis — NYC Market

Project Overview

This project analyzes Caribbean food brands in the New York City market using pricing, retail availability, and social media performance data. The goal was to compare brand positioning, retail presence, pricing strategy, and digital engagement across selected Caribbean food brands.

The analysis focused on five brands:

* Grace Foods
* Walkerswood
* Chief Brand
* Lasco
* Tropical Sun

This project was created as a data analytics portfolio project to demonstrate data collection, cleaning, spreadsheet analysis, dashboard design, SQL querying, and business recommendation development.

⸻

Business Questions

This project was designed to answer the following questions:

1. Which Caribbean food brand has the highest average product price?
2. Which NYC retailer offers the lowest average Caribbean product prices?
3. Which brand has the strongest retail presence across sampled NYC stores?
4. Which brand has the strongest social media reach?
5. Which brand has the highest Instagram engagement rate?
6. Does retail presence align with social media performance?
7. Which brand has the strongest overall NYC market opportunity?

⸻

Tools Used

* Microsoft Excel
* Google Colab
* Python
* Pandas
* SQLite
* SQL
* Public Instagram profile data
* Retailer product pricing data

⸻

Dataset Description

The project used manually collected data across three main categories: pricing data, retail availability data, and social media data.

Pricing Data

The pricing dataset includes 75 product pricing observations across Caribbean food brands and NYC retailers.

Fields included:

* Brand
* Product Name
* Category
* Size
* Price
* Store
* Borough
* Neighborhood
* Price Per Oz
* Source Website
* Date Collected

Retail Availability Data

The retail availability dataset includes 25 observations showing the number of products found by brand and store.

Fields included:

* Brand
* Store
* Store Type
* Borough
* Neighborhood
* Available Online
* Products Found
* Availability Status

Social Media Data

The social media dataset includes Instagram performance metrics for each brand.

Fields included:

* Brand
* Platform
* Followers
* Average Likes
* Average Comments
* Posts Last 4 Weeks
* Posting Frequency
* NYC Mentions
* Engagement Rate

⸻

Methodology

Data was collected manually from retailer websites and public Instagram profiles. Product prices were organized by brand, product category, store, borough, and neighborhood. Retail availability was measured by counting the number of products found for each brand across sampled NYC retailers.

Social media engagement was calculated using average likes and average comments from recent Instagram posts.

Engagement rate was calculated as:

Engagement Rate = (Avg Likes + Avg Comments) / Followers

The project was first analyzed in Microsoft Excel using formulas, pivot tables, charts, KPI cards, and dashboard visuals. The cleaned CSV files were then loaded into Google Colab, where Python, Pandas, SQLite, and SQL were used to perform additional analysis.

⸻

Excel Dashboard

The Excel workbook includes:

* Brand overview table
* Pricing dataset
* Retail availability dataset
* Social media dataset
* Summary and scoring model
* Final dashboard with KPI cards, charts, key findings, and recommendations

Dashboard visuals include:

* Overall Competitive Score by Brand
* Average Product Price by Brand
* Retail Presence by Brand
* Instagram Engagement Rate by Brand

Excel Dashboard Screenshot
![Excel Dashboard](Screenshots/Excel_Dashboard/01_excel_dashboard.png)
Summary Scores Table
![Summary Scores Table](Screenshots/Excel_Dashboard/02_summary_scores_table.png)
⸻

SQL Analysis

The SQL notebook includes eight main queries:

1. Average product price by brand
2. Average product price by store
3. Retail presence by brand
4. Instagram followers by brand
5. Instagram engagement rate by brand
6. Retail presence vs social media reach
7. Average price by store and borough
8. Brand opportunity score

Example SQL Query: Retail Presence vs Social Media Reach

SELECT 
    r.Brand,
    SUM(r."# Products Found") AS total_products_found,
    s.Followers,
    ROUND(((s."Avg Likes" + s."Avg Comments") / s.Followers) * 100, 2) AS engagement_rate_percent
FROM retail_availability r
JOIN social_media s
    ON r.Brand = s.Brand
GROUP BY r.Brand, s.Followers, s."Avg Likes", s."Avg Comments"
ORDER BY total_products_found DESC;

This query compares each brand’s physical retail presence with its digital audience strength.

SQL Query Screenshots
![SQL Average Price by Brand](Screenshots/SQL_Queries/03_sql_avg_price_by_brand.png)

![SQL Retail Presence by Brand](Screenshots/SQL_Queries/04_sql_retail_presence_by_brand.png)

![SQL Retail vs Social Reach](Screenshots/SQL_Queries/05_sql_retail_vs_social_reach.png)

![SQL Brand Opportunity Score](Screenshots/SQL_Queries/06_sql_brand_opportunity_score.png)
⸻

Key Findings

1. Grace Foods had the strongest overall market position, leading in both retail presence and Instagram followers.
2. Walkerswood had the highest average product price, supporting its premium positioning in the NYC Caribbean food market.
3. Food Bazaar had the lowest average product price among sampled retailers, making it the most price-competitive store in the dataset.
4. Chief Brand had the highest Instagram engagement rate, showing that smaller brands can still maintain highly active and loyal audiences.
5. Grace Foods ranked highest in the brand opportunity score due to its strong combination of retail availability and social media reach.

⸻

Recommendations

1. Grace Foods should continue expanding shelf placement in Caribbean-heavy NYC neighborhoods because it leads in both retail presence and social media reach.
2. Walkerswood should maintain premium positioning through restaurant partnerships, BBQ promotions, and Caribbean food festivals rather than competing mainly on price.
3. Chief Brand should convert its high engagement rate into market growth through NYC-based influencers, Trinidadian community events, and stronger retail visibility.
4. Lasco and Tropical Sun should increase product availability across major NYC retailers to improve competitiveness against Grace Foods and Walkerswood.
5. Food Bazaar should be treated as a key retail partner because it offers the lowest average Caribbean product prices in the dataset.

⸻

Project Files

## Project Files

```text
Caribbean Food Brand Competitive Analysis NYC
│
├── Excel Dashboard
│   └── Caribbean_Brand_Competitive_Advantage(FinalProject).xlsx
│
├── SQL_Notebook
│   └── Caribbean_Brand_SQL_Analysis.ipynb
│
├── CSV_Data
│   ├── brand_profiles.csv
│   ├── pricing_data.csv
│   ├── retail_availability.csv
│   ├── social_media.csv
│   └── summary_scores.csv
│
├── Screenshots
│   ├── Excel_Dashboard
│   │   ├── 01_excel_dashboard.png
│   │   └── 02_summary_scores_table.png
│   │
│   ├── SQL_Queries
│   │   ├── 03_sql_avg_price_by_brand.png
│   │   ├── 04_sql_retail_presence_by_brand.png
│   │   ├── 05_sql_retail_vs_social_reach.png
│   │   └── 06_sql_brand_opportunity_score.png
│   │
│   └── Final_Insights
│       └── 07_final_business_summary.png
│
└── README.md
```

⸻

Skills Demonstrated

* Data collection
* Data cleaning
* Excel formulas
* Pivot tables
* Dashboard design
* KPI card creation
* Data visualization
* SQL aggregations
* SQL joins
* Custom scoring models
* Business analysis
* Market research
* Data storytelling

⸻

Final Conclusion

This project shows how pricing, retail availability, and social media data can be combined to evaluate brand competitiveness in a specific local market. Grace Foods emerged as the strongest overall brand in the NYC Caribbean food market, while Walkerswood showed premium pricing strength and Chief Brand demonstrated strong audience engagement.

The project highlights how data analytics can support retail strategy, brand positioning, and market opportunity analysis.
![Final Business Summary](Screenshots/Final_Insights/07_final_business_summary.png)
