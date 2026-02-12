README: Vending Machine Sales Analysis
1. Project Overview
This report provides a comprehensive analysis of vending machine sales data, focusing on revenue trends, product performance, and category influence. The data model utilizes a star schema to connect transactions to machines, products, and time dimensions.

2. Data Architecture
The system is built on a central Fact table that captures transactional details, linked to the following dimensions:

Machine: Tracks assets by Device ID, Location, and Machine name.

Product: Stores item details including Category, Product name, and RPrice (Retail Price).

Payment: Identifies transaction methods via Payment Id and Type.

Calendar: Enables time-series analysis by Year, Month, and Day.

3. Key Performance Indicators (KPIs)
As of the current reporting period, the dashboard reflects the following metrics:

Total Sales: 21.34K.

Top Performing Product: Coca Cola - Zero Sugar.

Total Sales (Detailed Table): 736.50 (for the specific subset listed).

4. Visualizations & Reports
The report contains four primary analytical sections:

Monthly Trend: A line graph displaying the trajectory of total sales from January through December.

Percentage of Influence: A donut chart breaking down market share by category, such as Food (51.23%), Carbonated (24.81%), and Non-Carbonated (13.77%).

Product Performance Table: A granular list of total sales per item, featuring products like TruBar, V8 Vegetable Juice, and Vitamin Water.

Category Navigation: Interactive UI elements allowing users to filter data by categories like Water, Food, or Carbonated.

5. Technical Implementation (DAX)
To replicate or extend this report, the following DAX measures are recommended:

Total Revenue: SUMX('Fact', 'Fact'[quantity] * RELATED('Product'[RPrice]))

Product Rank: RANKX(ALL('Product'[Product]), [Total Sales],, DESC)