# ElectroHub Sales & Performance Dashboard

## Executive Summary
This project analyzes the sales performance, profitability, and consumer trends for a retail company across multiple product categories and Indian cities from 2020 to 2024. The interactive dashboard allows stakeholders to identify top-performing electronics, evaluate promotional campaign effectiveness, and compare operational metrics across customized time periods.

---

## Dashboard Previews

### Main Overview
<img src="Screenshot (1120).png" width="800">

### Product Performance Deep-Dive
<img src="Screenshot (1121).png" width="800">

### Period Comparison & Granular Order Data
<img src="Screenshot (1122).png" width="800">

---

## Key Insights & Business Findings

* **Top and Bottom Performing Products:** Electronics heavily dominate the business. The Apple iPhone 14 is the top performer across all three major metrics: Net Sales (21.4M), Profit (2.14M), and Quantity Sold (281)[cite: 1]. Conversely, personal care and kitchen items bring in the lowest numbers, with Colgate Toothpaste having the lowest Net Sales (0.02M) and Profit (2K), and the Borosil Glass Set recording the lowest units sold (203)[cite: 1].
* **Sales vs. Profit Relationship:** There is a perfect positive linear correlation between Net Sales and Profit across the 3,510 total orders[cite: 1]. The data indicates a strictly maintained fixed profit margin, with profit consistently tracking at exactly 10% of Net Sales[cite: 1].
* **Promotional Campaign Effectiveness:** The "Summer Sale" was the most impactful promotion by volume, accounting for 4.3M in discounts[cite: 1]. The "Weekend Flash Sale" followed with 1.9M, while "New Year Special" and "Festive Diwali" showed zero discount impact[cite: 1]. 
* **Geographical Sales Distribution:** Sales are distributed across 14 major Indian cities, with visual mapping indicating that the highest sales volumes are concentrated in major hubs like Mumbai, Delhi, Lucknow, Nagpur, and Bangalore[cite: 1]. 
* **Sales Trends Over Time:** The 2020-2024 period shows highly variable, periodic spikes in sales rather than smooth growth, with the highest single observed peak reaching 0.65M in 2023[cite: 1].

---

## Technical Details
* **Tool Used:** Power BI Desktop
* **Key Features Implemented:**
  * Interactive Map visuals for geographical city analysis.
  * Scatter plot visualization to establish the linear Sales vs. Profit relationship.
  * Custom DAX measures for period-over-period comparison using synchronized date slicers.
  * Matrix/Table visuals for granular, filterable order-level data.

---

## How to View This Project
1. **Quick View:** Open the [Project 1.pdf](Project%201.pdf) file above for a quick static view of all dashboard pages.
2. **Interactive View:** Download the [Project 1.pbix](Project%201.pbix) file to inspect the data model, DAX code, and interact with the visuals in Power BI Desktop.
