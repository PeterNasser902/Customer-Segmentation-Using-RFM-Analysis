# Customer Segmentation Using RFM Analysis

## Project Overview
This project applies RFM (Recency, Frequency, Monetary) analysis to customer transaction data from an Online Retail dataset. The goal is to segment customers and propose tailored marketing strategies.

## Steps Performed
- Loaded and cleaned the dataset:
  - Removed missing values in `CustomerID`.
  - Filtered out cancelled invoices.
  - Created a new feature `TotalPrice = Quantity * UnitPrice`.
- Calculated **Recency, Frequency, Monetary** scores for each customer.
- Segmented customers into groups such as:
  - Champions
  - Loyal Customers
  - Potential Loyalists
  - New Customers
  - At Risk
  - Others
- Suggested marketing strategies tailored to each group.

## Tools & Libraries
- Python
- Pandas, NumPy
- Matplotlib, Seaborn

## Key Insights
- High-value customers (Champions) should be rewarded with loyalty programs.
- At Risk customers need re-engagement campaigns.
- Potential Loyalists can be converted with discounts and onboarding offers.
