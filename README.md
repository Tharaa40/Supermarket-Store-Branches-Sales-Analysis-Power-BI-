# Supermarket Store Branches Sales Analysis

## Project Overview
This project analyses supermarket branch sales performance using Power BI. The objective is to evaluate store level performance, identify high and low performing branches, examine customer traffic patterns, and uncover opportunities for further business investigation.

## Business Objectives
1. Evaluate overall sales performance across supermarket branches.
2. Compare sales performance across individual stores.
3. Identify the highest and lowest performing stores.
4. Explore the relationship between customer traffic and sales.
5. Translate analytical findings into actional business recommendations.

## Tools 
1. Power BI - Dashboard development and data visualisation.
2. Power Query - Data cleaning and transformation.
3. DAX - Calculated measures and store performance ranking.
4. Microsoft Excel - Dataset exploration and initial data inspection.

## Dashboards
### Page 1- Sales Performance Overview
Provides a high-level overview of supermarket sales performance through key performance indicators (KPIs) cards, store rankings and customer traffic vs sales analysis. Highlights overall sales performance and provides a snapshot of the business's operational scale and store performance.

#### Dashboard Preview
<img width="1342" height="757" alt="Overall sales performance page" src="https://github.com/user-attachments/assets/aca384c4-bbde-4232-b282-1a1763ec98eb" />

### Page 2 - Store Performance Analysis
This page provides a deeper analysis of individual store performance across 896 stores. It focuses on identifying high and low performing stores, understanding sales distribution and comparing performance across the store network.

#### Dashboard Preview
<img width="1370" height="770" alt="image" src="https://github.com/user-attachments/assets/6f50d1af-d8ae-406f-84fc-5af9341e0f40" />

#### Key Visualisations
1. <b>Top 10 Stores by Sales</b>
  - Identifies the 10 highest performing stores based on total sales.
  - Helps management recognize stores generating the highest revenue.
    
2. <b>Bottom 10 Stores by Sales</b>
  - Highlights the 10 lowest performing stores.
  - Helps identify stores that may require further investigation.
    
3. <b>Sales Distribution across Stores</b>
  - Uses a histogram style column chart to show how total sales are distributed across the 896 stores.
  - Helps identify the most common sales ranges and understand variations in store performance.
    
4. <b>Store Performance Table</b>
  - Provides detailed breakdown of individual store performance.
  - Includes sales ranking, store ID, store sales, daily customer count, store area and items available.
  - Uses conditional formatting to make sales differences easier to identify.

#### Business Questions Addressed
- Which stores generate the highest and lowest sales?
- How are sales distributed across the store network?
- What proportion of stores fall within different sales ranges?
- How do individual stores compare across sales, customer traffic and operational characteristics?

#### Key Analytical Techniques
- DAX: Store Sales Ranking using RANKX.
- Data Visualisation: Bar charts and histogram column charts
- Data Analysis: Sales distribution and store-level comparisons.
- Conditional Formatting: Highlighting differences in store sales performance.

### Page 3 - Sales Drivers & Store Efficiency
This page explores the relationship between store characteristics and sales performance across 896 supermarket branches. It uses scatter plot analysis and sales efficiency KPIs to investigate how customer traffic, store area and product availability relate to store sales.

#### Dashboard Preview
<img width="1370" height="770" alt="image" src="https://github.com/user-attachments/assets/c5707a89-308e-4d21-b5dc-8c7fd60b852a" />

#### Key Visualisations
1. <b>Customer Count vs Store Sales</b>
  - Uses a scatter plot to examine the relationship between daily customer traffic and total store sales.
  - Helps investigate whether stores with higher customer traffic tend to generate higher sales.
    
2. <b>Store Area vs Sales</b>
  - Examines the relationship between physical store size and total sales.
  - Helps investigate whether larger stores generate higher revenue.
    
3. <b>Items Available vs Sales</b>
  - Explores the relationship between the number of items available and total store sales.
  - Helps investigate whether greater product availability is associated with higher sales performance.
    
4. <b>Sales Efficiency KPIs</b>
Uses 3 calculated DAX measures to evaluate store efficiency:
  - Sales per customer: Measures average sales generated per customer across individual stores.
  - Sales per Store Area: Measures average sales generated per unit of store area.
  - Sales per Item: Measures average sales relative to the number of items available in each store.

#### Business Questions Addressed
- Is there a relationship between daily customer traffic and store sales?
- Do larger stores necessarily generate higher sales?
- Does the number of items available influence store sales performance?
- How efficiently do stores generate sales relative to customer traffic?
- Which stores generate more revenue relative to their physical size and product availability?

#### Key Analytical Techniques
- DAX: Created calculated measures using AVERAGEX, VALUES, CALCULATE, and DIVIDE.
- Data Visualisation: Scatter plots to explore relationships between numerical variables.
- Data Analysis: Correlation exploration and store-level efficiency comparisons.
- KPI Development: Sales per customer, sales per store area, and sales per item.
- Data Granularity: Used Store ID to distinguish individual stores in scatter plots.

### Page 4 - Store Action and Opportunity
This page focuses on identifying potential sales improvement opportunities across the supermarket branches. It uses performance segmentation, average sales benchmarks and store level comparisons to identify stores that may require further investigation and highlight consistently strong performers.

#### Dashboard Preview
<img width="1371" height="770" alt="image" src="https://github.com/user-attachments/assets/2e9386dd-939b-47e4-979f-d0d28ece1624" />

#### Key Visualisations
1. <b>Store Performance Quadrant</b>
  - Uses a scatter plot to classify stores based on daily customer traffic and total store sales.
  - Incorporates average sales and average customer count reference lines to divide stores into 4 performance categories.
  - Identifies strong performing stores, potential sales opportunities, niche performers and stores requiring further investigation.

2. <b>Store Opportunity Table</b>
  - Provides a detailed breakdown of individual store performance.
  - Includes store ID, total sales, total customers, sales per customer, sales difference against the average benchmark, store area, items available and performance category.
  - Uses conditional formatting to highlight performance differences and make potential improvement opportunities easier to identify.
    
3. <b>Opportunity KPI Cards</b>
  Provides a summary of stores across 3 key performance indicators:
  - Stores Below Average Sales: Counts stores generating sales below the average.
  - High Traffic, Low Sales: Identifies stores with above average customer traffic but below average sales.
  - Stores 20% Above Average Sales: Highlights stores generating at least 20% more sales than the average.

#### Business Questions Addressed
- How many stores are generating below average sales?
- Which stores attract above average customer traffic but generate below average sales?
- Which stores significantly outperform the overall sales average?
- How are stores distributed across different sales and customer traffic performance categories?
- Which stores should management prioritise for further investigation?
- Which high performing stores could be used as benchmarks for other branches?

#### Key Analytical Techniques
- DAX: Developed performance classification measures using SWITCH, TRUE, CALCULATE, FILTER AND COUNTROWS.
- Performance Segmentation: Classified stores into 4 categories based on average sales and customer traffic benchmarks.
- Benchmark Analysis: Compared individual store performance against overall business averages.
- Conditional Formatting: Applied dynamic color coding to identify performance categories and sales differences.
- KPI Development: Created measures to identify below average stores, high traffic low sales stores and top performing stores.
- Business Analysis: Translated store level performance data into potential management investigation areas

## Dataset Source
The dataset was obtained from Kaggle: <a href="https://www.kaggle.com/datasets/surajjha101/stores-area-and-sales-data">Stores Areas and Sales Dataset</a>

## Files
1. Portfolio Sales performance project.pbix – Interactive Power BI dashboard.
2. Dataset - Original supermarket store sales dataset from Kaggle

## Author
Done by me (Thaaraa40)
