# OLA Data Analysis and Dashboard

## Project Overview
This project involves a comprehensive data analysis of OLA ride-booking data. By leveraging SQL for data extraction and transformation, alongside Power BI for interactive visualization, this project uncovers critical business insights regarding booking statuses, cancellation reasons, customer behaviors, and revenue generation.

## Tech Stack
* Query Language: SQL (Compatible with MySQL Workbench)
* Business Intelligence Tool: Power BI (.pbix)

## Key Business Metrics Analyzed (SQL)
The `OLA Data Analytics.sql` script processes the raw dataset to extract the following key performance indicators:
1. Ride Success & Revenue: Calculates total successful bookings and the overall booking value of completed rides.
2. Vehicle Performance: Determines the average ride distance and average customer ratings categorized by vehicle type.
3. Cancellation Analysis: Tracks total customer cancellations and isolates specific driver cancellation reasons (e.g., personal and car-related issues).
4. Customer Retention: Identifies the top 5 customers with the highest booking frequency.
5. Driver Metrics: Analyzes maximum and minimum driver ratings for specific categories like the Prime Sedan.
6. Payment Preferences: Isolates and tracks rides where payment was made specifically using UPI.

## Power BI Dashboard
The data and views generated from the SQL queries are visualized in the `OLA Data Analysis Dashboard.pbix` file. The dashboard provides an interactive interface for stakeholders to easily filter and explore:
* Overall ride volume and revenue trends.
* Breakdown of vehicle types and their specific performance metrics.
* Detailed cancellation analytics to help improve operational efficiency and driver allocation.

## How to Run the Project
1. SQL Analysis:
   * Create a database named `OLA` and import your raw dataset.
   * Open the `OLA Data Analytics.sql` script in your SQL environment.
   * Execute the queries to generate the calculated views and extract insights.
2. Power BI Dashboard:
   * Download and open the `OLA Data Analysis Dashboard.pbix` file using Power BI Desktop.
   * If necessary, update the data source settings in Power Query to point to your local SQL database to refresh the visuals.