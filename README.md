# 📊 Transaction_Analytics_Dashboard | Power BI
An interactive Power BI dashboard built to analyse mobile sales performance across products, brands, cities, payment methods, customer ratings, and time periods. The report brings key sales measures and supporting visualisations together to make the data easier to explore and understand.

# Corporate Data Analyser — Preview & Walkthrough
Quickly inspect, clean, and summarize corporate datasets before sharing reports or building downstream visuals.
> **Preview:** Watch the short walkthrough on LinkedIn to see the interface, input flow, and summary outputs in action before cloning.
## Tutorial & Preview
[![Business Intelligence & Transaction Analysis Dashboard](Transaction_Analytics_Dashboard.png)
][(https://www.linkedin.com/posts/kaushikjain2004_dataanalysis-businessanalytics-python-activity-7538274442699874305-5bdT?utm_source=share&utm_medium=member_desktop&rcm=ACoAAE-gtJIBw-A3s0ScBmrRhK84Np3IGxmzno0](https://lnkd.in/p/dp3QA4sT)](https://lnkd.in/p/dp3QA4sT)


## Short Tutorial

1. **Open the preview** using the cover card or link above to see how files are loaded.
2. **Prepare your input file** (CSV/Excel/tabular export) with clear column headers and no sensitive PII.
3. **Run the script or app** from the repository root and check the generated summary or export.
4. **Cross-check totals** manually before using the output in Excel, Power BI, or presentations.


📌 Project Overview
This project uses a sales dataset (Sales_Data) to present an interactive view of mobile sales. It combines summary KPIs with product, geographic, payment, customer-rating, and time-based analysis. Users can apply slicers and interact with visuals to explore different parts of the dataset.

🎯 Project Objectives
- Monitor key sales measures in one dashboard.
- Compare mobile models and brand-level performance.
- Explore sales distribution across cities.
- Understand the distribution of payment methods.
- Examine customer-rating data.
- Analyse quantity and sales patterns over time and across days.
- Enable focused analysis through interactive slicers.

📊 Dashboard Visuals
The descriptions below refer to the visuals configured in the uploaded Power BI report.
Visual	Data used in the report	What it communicates
1. KPI Cards	Total Sales, Total Transactions, Total Quantity, Average Sales	Summarises the main performance measures so users can quickly assess the overall business picture.
2. Map Chart	City and Total Sales	Displays sales by city, helping users explore the geographic distribution of sales.
3. Line Chart	Total Quantity across the Date hierarchy (Month and Day)	Shows how quantity changes over the selected time period and helps identify time-based patterns.
4. Clustered Column Chart	Mobile Model and Total Quantity	Compares quantity across mobile models, making differences between product categories easy to see.
5. Pie Chart	Payment Method and count of payment-method records	Shows the share or distribution of recorded transactions across payment methods.
6. Funnel Chart	Customer Ratings and count of rating records	Displays how customer-rating records are distributed across rating values. It provides a visual summary of the rating distribution.
7. Area Chart	Day Name and Total Sales	Compares sales across days of the week and highlights the pattern of sales by day.
8. Table Visual	Brand, Total Sales, Total Quantity, Total Transactions	Provides a detailed brand-level comparison alongside the main sales measures.

🎛️ Interactive Filters (Slicers)
The report includes slicers for:
- Date Month — filters the report by month.
- Mobile Model — focuses the analysis on a selected mobile model.
- Payment Method — filters results by payment type.
- Day Name — focuses the analysis on selected days.
These filters make the report dynamic. When a selection is changed, the relevant visuals update according to the report's filter context and visual interactions.

🧮 DAX Measures
The KPI cards and other visuals use measures defined in the Power BI model. The report references these measures:
- Total Sales
- Total Transactions
- Total Quantity
- Average Sales

Working with these measures helped develop an understanding of how DAX can turn model data into reusable business calculations. The measures respond to the report's filters, allowing users to view the metrics for different months, mobile models, payment methods, and days.

📅 Date-Based Analysis
The report uses the Date hierarchy at Month and Day levels in its line chart, along with a Month slicer and a Day Name field for day-wise analysis. This supports exploration of quantity trends over time and sales patterns across days.

Learning outcomes:
- Using a date hierarchy in a visual.
- Analysing measures at different date levels.
- Applying a month filter to an interactive report.
- Comparing results across days of the week.
- Understanding how date selections affect measures and connected visuals.

🧠 Key Learning Outcomes
Developing this dashboard provided practical experience in the following areas:
1. Power BI report development: Building a report that combines summary indicators and detailed analytical visuals.
2. KPI presentation: Using card visuals to communicate Total Sales, Total Transactions, Total Quantity, and Average Sales.
3. DAX measures: Working with named measures and understanding how measures are evaluated in the current filter context.
4. Visual selection: Understanding when to use maps, line charts, column charts, pie charts, funnel charts, area charts, and tables to communicate different types of information.
5. Product analysis: Comparing mobile models using Total Quantity.
6. Geographic analysis: Exploring city-level sales through a map visual.
7. Payment analysis: Presenting the distribution of payment methods.
8. Customer-rating analysis: Using a funnel visual to examine the distribution of rating records.
9. Time-based analysis: Exploring monthly and daily patterns using date fields and hierarchies.
10. Interactive reporting: Applying slicers and visual interactions to make the dashboard responsive to user selections.
11. Business communication: Organising data into a clear dashboard that helps users explore performance from multiple perspectives.

🛠️ Tools & Skills
- Microsoft Power BI Desktop — report and dashboard development
- DAX — measures and filter-context concepts
- Data visualisation — KPI cards, map, line, clustered column, pie, funnel, area, and table visuals
- Business intelligence — sales, product, geographic, payment, and customer-rating analysis
- Interactive reporting — slicers and cross-visual interactions

🚀 How to View the Project
1. Clone or download this repository.
2. Open the .pbix file in Microsoft Power BI Desktop.
3. Explore the KPI cards and dashboard visuals.
4. Use the available slicers to filter by month, mobile model, payment method, or day name.
5. Select data points in visuals to explore the report's interactive filtering behaviour.

👤 About
This project demonstrates my hands-on learning in Microsoft Power BI, data visualisation, and business analytics. It strengthened my ability to organise sales data, select appropriate visuals, build an interactive report, and communicate business information through a dashboard.
⭐ Feedback and suggestions are welcome.
