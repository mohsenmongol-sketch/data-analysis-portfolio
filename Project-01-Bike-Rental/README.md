# Project 01 — Bike Rental Data Analysis

## From Recreational Riding to Daily Commuting

This project analyzes two full years of bike-sharing demand data from **2011 to 2012** to understand whether **Casual** and **Registered** users represent one unified market or two distinct customer segments.

The analysis combines daily and hourly data to examine customer behavior across time, weekdays, seasons, weather conditions, and extreme weather events.

## Business Question

**Are Casual and Registered users driven by the same demand patterns, or do they represent two fundamentally different customer segments?**

## Dataset

- **Period:** 2011–2012
- **Daily records:** 731
- **Hourly records:** 17,379
- **User segments:** Casual, Registered
- **Main variables:** Date, Year, Season, Month, Weekday, Holiday, Working Day, Temperature, Humidity, Wind Speed, Weather Condition

## Key Findings

- Casual and Registered demand showed a relatively weak relationship, with **R² = 0.156**.
- Registered demand increased by approximately **68%**, compared with about **50% growth for Casual users** between 2011 and 2012.
- Casual users' share of total demand decreased from **18.1% to 17%**, despite strong absolute growth.
- Registered users showed clear commuting-oriented peaks around **08:00 and 17:00** on working days, while Casual demand followed a broader midday pattern.
- Temperature was the strongest weather-related correlate of demand, with correlations of approximately **0.54** for both user groups.
- During Hurricane Sandy in October 2012, total daily demand dropped from **8,090 trips to only 22**, representing a **99.7% decline**.

## Visual Highlights

### Annual Growth

![Annual Growth](./images/Casual vs. Registered.png)

### Casual vs. Registered Relationship

![Casual vs Registered](./images/Mean_Casual_&_Registered_by_Year_and_Month.png)

### Working Day Pattern

![Working Day Pattern](./images/fig05_workingday_pattern.png)

### 24-Month Demand Trend

![Monthly Trend](./images/fig13_monthly_trend.png)

## Business Insights

The findings suggest that Casual and Registered users should not be treated as a single homogeneous customer base.

Registered users show stronger commuting-oriented behavior, while Casual users display more flexible and leisure-oriented patterns. These differences can support more targeted decisions in fleet allocation, marketing, membership conversion, and weather-related operational planning.

## Analytical Areas

The project examines:

- Annual growth
- Customer segment relationships
- Hourly demand patterns
- Weekday behavior
- Holiday effects
- Seasonal and monthly trends
- Weather relationships
- Extreme weather response
- Long-term market growth

## Full Report

[View the Full Project Report (PDF)](./Project-01.pdf)

## Tools

**Python · Data Analysis · Data Visualization**

## Author

**Mohammad Amin Mohammadi Ahoui**
