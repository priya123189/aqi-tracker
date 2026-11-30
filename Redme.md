# India Air Quality Analysis (Last 90 Days)

Analysis of hourly air quality (AQI, PM2.5, PM10) for Kolkata, Delhi,
Mumbai and Chennai using real data from the Open-Meteo API.

## Tools Used
Python, pandas, SQL (SQLite), Jupyter Notebook, Power BI

## Process
1. Collected ~8,700 hourly readings from the Open-Meteo Air Quality API
2. Cleaned the data and stored it in SQLite
3. Analyzed it with SQL (averages, peak hours, unhealthy hours, weekly trend)
4. Built a Power BI dashboard

## Key Findings
- Delhi had the highest average AQI ([your number]), about [X] times Chennai's ([your number])
- The worst hours of the day were [your finding]
- [City] had the most unhealthy hours ([your %] of hours above AQI 150)
- [Your weekly trend finding]

## Files
- `collect.ipynb`: data collection and storage
- `analyzing.ipynb`: SQL analysis
- `aqi_data.csv`: cleaned dataset used in Power BI
- `aqi.db`: SQLite database

## Dashboard
![Dashboard](dashboard.png)