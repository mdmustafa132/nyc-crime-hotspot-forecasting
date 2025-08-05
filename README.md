# 🗽 NYC Crime Hotspot Forecasting (Capstone Project)

This project analyzes 5 years of crime data from New York City to identify and forecast high-risk areas using ARIMA time series models. The goal is to support proactive law enforcement and public safety planning through predictive analytics and interactive geo-visualizations.

---

## 🎯 Objective

To forecast future crime hotspots in NYC using historical data and present those insights through intuitive Power BI dashboards and Python geospatial plots.

---

## 🧰 Tools & Technologies

| Category        | Tools Used                            |
|-----------------|----------------------------------------|
| Language        | Python                                 |
| Forecasting     | ARIMA (AutoRegressive Integrated Moving Average) |
| Visualization   | Power BI, GeoPandas, Matplotlib, Seaborn |
| Data Handling   | Pandas, NumPy                          |
| Geo-Mapping     | GeoPandas, Shapely                     |

---

## 🧪 Project Workflow

1. **Data Collection**
   - NYC Open Data Portal (NYPD Complaint Data)
   - Date range: 2018–2023

2. **Data Cleaning**
   - Removed nulls, duplicates, irrelevant columns
   - Parsed datetime and extracted location coordinates

3. **Feature Engineering**
   - Created monthly crime trends per borough & precinct
   - Aggregated crime types for heatmapping

4. **Time Series Forecasting**
   - Applied ARIMA for trend prediction
   - Tuned parameters using AIC and grid search

5. **Visualization**
   - Interactive Power BI dashboards (crime trends, borough heatmaps)
   - GeoPandas for geospatial mapping in Python

---

## 📈 Key Insights

- ARIMA successfully predicted next-quarter crime volumes by precinct.
- Geo-maps clearly identified persistent hotspots in boroughs like Brooklyn and the Bronx.
- Power BI enabled filtering by crime type, precinct, and year.

---

## 📁 Project Structure
nyc-crime-hotspot-forecasting/
├── data/
│ ├── nyc_crime_2018_2023.csv
│ └── nyc_precincts_shapefile/
├── notebooks/
│ └── crime_forecasting_arima.ipynb
├── dashboard/
│ └── NYC_Crime_Dashboard.pbix
├── visualizations/
│ └── hotspot_maps.png
└── README.md

yaml
Copy
Edit

