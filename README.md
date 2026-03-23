# ☕ Coffee Bean Sales Analysis | Revenue, Orders & Customer Insights
Excel Project | Coffee Bean Sales Dataset | End-to-End Data Preparation & Dashboarding in Excel

## Table of Contents

-  [Project Overview](#project-overview)
-  [Tools & Technologies](#tools--technologies)
-  [Dataset Overview](#dataset-overview)
-  [Data Cleaning Process](#data-cleaning-process)
-  [Excel Dashboard](#excel-dashboard)
-  [Key Insights](#key-insights)
-  [Recommendations](#recommendations)

---

### Project Overview
This project analyzes coffee bean sales data to uncover trends in revenue, product performance, and sales patterns over time.

All data cleaning, transformation, and visualization were performed entirely in Microsoft Excel, demonstrating end-to-end data analysis using spreadsheet tools. The goal is to convert raw transactional data into actionable business insights through structured data preparation and an interactive dashboard.

---

### Tools & Technologies
Tools & Technologies

Excel – Data cleaning & transformation
1. VLOOKUP to join tables
2. Pivot Tables for analysis
3. Dashboard creation using charts and slicers

---

### Dataset Overview
The dataset consists of three main tables:

1. Orders Table – Order ID, Order Date, Customer ID, Product ID, Quantity
2. Customers Table – Customer ID, Customer Name, Email, Phone Number, Address, City, Country, Post Code, Loyalty Card
3. Products Table – Product ID, Coffee Type, Roast Type, Size, Unit Price, Price per 100g, Profit

---

### Data Cleaning Process
Data cleaning and preprocessing were conducted using Microsoft Excel.

✔️ Check Duplicates

✔️ Handling Missing Values
Blank fields were reviewed:
 - Filled when logically possible
 - Otherwise replaced with “N/A” to maintain consistency

✔️ Data Integration Using VLOOKUP

To create the complete order details:
 - Used VLOOKUP to merge:
    - Customer details using Customer ID
    - Product details using Product ID

✔️ Standardizing Data
Expanded abbreviated roast types:
  - M → Medium Roast
  - L → Light Roast
  - D → Dark Roast

--
🔧 Data Preparation & Feature Engineering

✔️ Date Transformation
  - Created a new column to extract the Day of the Week from order dates

✔️ Sales Calculation
Created a calculated column:
  - Sales = Quantity × Unit Price

---

### Excel Dashboard
An interactive dashboard was built using Excel charts and slicers.

🔑 KPI Cards
- Total Revenue
- Total Orders
- Total Quantity Sold
- Average Quantity per Order

📈 Visualizations
- Revenue by Coffee Type
- Revenue Share by Country
- Top 5 Cities by Revenue
- Annual Revenue Trend
- Orders by Weekday

🎛️ Filters (Slicers)
- Year
- Month
- Coffee Type

<img width="1343" height="741" alt="image" src="https://github.com/user-attachments/assets/694e89a8-2074-47d4-bc98-904809d408a0" />

---

### Key Insights
1. Revenue peaked in 2021, followed by a decline in 2022.
2. The United States contributes the largest share of revenue.
3. Coffee type performance shows shifting customer preferences over time. Excelsa led from 2019 to 2020, Arabica took the lead in 2021, and Liberica ranked first in 2022. Overall, Excelsa remains the top-performing coffee type, with Liberica and Arabica close behind, while Robusta consistently underperforms.
4. Sales patterns vary by coffee type, with Arabica and Robusta peaking on Fridays, Excelsa on Saturdays, and Liberica on Sundays. Overall, Friday records the highest demand across all coffee types, with Sunday following closely as the second busiest day.

---

### Recommendations
1. The revenue decline in 2022 should be addressed by investigating potential causes such as changes in pricing, promotions, or market trends.
2. Since the United States contributes the largest revenue share, it would be strategic to prioritize marketing, promotions, and distribution in this market, while exploring expansion into similar regions with comparable demographics and coffee preferences.
3. Coffee type trends should be leveraged by promoting Excelsa, Arabica, and Liberica in line with shifting customer preferences, offering seasonal promotions for the leading coffee type each year, and reconsidering Robusta’s positioning, potentially through bundling or discounts to boost its performance.
4. Sales patterns indicate that inventory and staffing should be optimized according to peak demand days. Fridays for Arabica and Robusta, Saturdays for Excelsa, and Sundays for Liberica while aligning promotions and special events with these peaks to maximize revenue.

---

Dataset source:
[Download Here](https://www.kaggle.com/datasets/saadharoon27/coffee-bean-sales-raw-dataset)


