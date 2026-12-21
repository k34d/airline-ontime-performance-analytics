# Airline On-Time Performance Analytics

An end-to-end airline analytics project built with **Databricks SQL, Delta Lake, and Medallion Architecture**, using 2023 U.S. flight data from the Bureau of Transportation Statistics (BTS).

The project explores airline punctuality, flight delays, cancellations, airport performance, operational trends, and data quality across approximately 6.85 million flight records.

## Project Overview

This project transforms raw monthly airline performance data into structured analytical tables and an interactive Databricks dashboard.

**Key objectives:**
- Analyze flight volumes and operational performance throughout 2023.
- Compare on-time arrival performance across airlines.
- Identify airports with high flight volumes and departure delays.
- Examine monthly cancellation and arrival-delay trends.
- Analyze the contribution of different delay causes.
- Validate data quality before building analytical outputs.

## Technologies Used

- Databricks Free Edition
- Databricks SQL
- Delta Lake
- Medallion Architecture (Bronze, Silver, Gold)
- SQL
- GitHub

## Data Source

**U.S. Department of Transportation – Bureau of Transportation Statistics (BTS)**

Dataset: Reporting Carrier On-Time Performance (1987–Present)

Period analyzed: January–December 2023.

The project uses the official monthly BTS on-time performance files.

Source: [BTS TranStats – On-Time Performance](https://www.transtats.bts.gov/DL_SelectFields.aspx?QO_fu146_anzr=b0-gvzr&gnoyr_VQ=FGJ)

## Data Architecture

The project follows the Medallion Architecture:

### Bronze – Raw Data
- Loaded all 12 monthly CSV files for 2023.
- Created the raw Delta table.
- Verified monthly record counts and date coverage.

### Silver – Cleaned Data
- Selected the agreed 44 analytical fields.
- Created a cleaned Delta table.
- Validated required fields, flight dates, airport codes, delays, cancellations, diversions, and flight distances.
- Preserved records with missing aircraft tail numbers rather than incorrectly classifying them as duplicates.

### Gold – Analytical Data
Created analytical tables for:
- Airline performance
- Monthly flight performance
- Origin airport performance
- Destination airport performance
- Daily flight performance
- Delay cause summaries
- Data quality summaries
- Airline KPIs
- Airline dimension

## Key Findings

- **6,847,899** total flight records.
- **15** reporting airlines.
- **87,943** cancelled flights.
- **16,552** diverted flights.
- **80.13%** on-time arrival rate, using arrival delay of 15 minutes or less.
- **12.29 minutes** average departure delay.
- **6.63 minutes** average arrival delay.

Additional findings:
- July had the highest monthly cancellation rate at 2.43%.
- November had the lowest monthly cancellation rate at 0.15%.
- July had the highest average arrival delay at 16.64 minutes.
- Late-aircraft delays accounted for the largest total delay minutes among the reported delay categories.

*On-time arrival calculations use flights with available arrival-delay data. Delay-cause totals are based on reported cause fields and may overlap.*

## Databricks Dashboard

The interactive dashboard includes six KPI cards and visualizations covering:

- Monthly flight volume
- Monthly cancellation rates
- Monthly on-time arrival performance
- Airline punctuality comparisons
- Average arrival delays by airline
- Busiest departure and destination airports
- Average departure delays by airport
- Total delay minutes by cause
- Daily average arrival delays
- Data quality checks

### Dashboard Screenshots

**Dashboard – Overview**

![Airline Dashboard Top](airline_ontime_dashboard_top.png)

**Dashboard – Additional Analysis**

![Airline Dashboard Bottom](airline_ontime_dashboard_bottom.png)

## Repository Contents

| File | Description |
|---|---|
| `01_airline_ontime_data_exploration.ipynb` | Databricks SQL project notebook |
| `airline_ontime_dashboard_top.png` | Dashboard overview screenshot |
| `airline_ontime_dashboard_bottom.png` | Dashboard lower-section screenshot |

## Project Outcome

This project demonstrates an end-to-end analytical workflow, from raw data ingestion and validation to Delta Lake transformations, dimensional modeling, SQL analytics, and dashboard development.

It combines data engineering practices with business-focused analysis to demonstrate skills relevant to both Data Analyst and Data Engineer roles.

## Other Portfolio Projects

- [NYC Taxi Analytics](https://github.com/k34d/nyc-taxi-analytics) – End-to-end NYC Yellow Taxi analytics using Databricks SQL, Delta Lake, and Medallion Architecture.
- [Brazilian E-Commerce Analytics](https://github.com/k34d/brazilian-ecommerce-analytics) – E-commerce sales, customer, payment, delivery, and data quality analytics using Databricks.
