# Cab Fare Analysis Dashboard (Power BI)

An interactive Power BI dashboard that analyzes urban cab ride data to show how
fares, revenue, demand and surge pricing vary by city, day of the week, traffic
level and vehicle type.

## Business Problem
Cab companies need to understand what drives fares and revenue. This dashboard
answers questions such as:
- Which cities generate the most revenue and rides?
- How does traffic level affect the fare per km?
- Which days of the week are busiest and most profitable?
- How much does surge pricing add to fares?
- How does revenue trend over time?

## Data Source
- **File:** `UrbanCabFare.csv`: 1,000 rides, 16 columns
- **Fields:** User ID, driver name, city, ride date, hour of day, day of week,
  distance (km), traffic level, vehicle type, number of active drivers, ride
  requests, demand-supply ratio, trip duration, base fare, surge multiplier and
  final fare

## Dashboard Overview
**KPI cards**
- Total Revenue
- Total Rides
- Average Fare (fare per km)
- Average Surge Multiplier
- Average Trip Duration

**Visuals**
| Visual | Insight |
|---|---|
| Line chart | Final fare (revenue) trend by month |
| Line chart | Fare per km by traffic level |
| Clustered column chart | Total revenue and total rides by day of week |
| Clustered bar chart | Total revenue by city |
| Pie chart | Distance travelled (km) by city |
| Map | Base fare and distance by city |
| Slicer | Filter the whole dashboard by vehicle type |

## Features
- **Single-page dashboard:** all key metrics in one view
- **Vehicle-type slicer:** filters every visual at once
- **Time analysis:** monthly revenue trend and day-of-week demand
- **Traffic impact:** shows how traffic level changes the fare per km
- **City comparison:** revenue, distance and base fare by city, including a map
- **Surge pricing analysis:** average surge multiplier as a KPI
- **Custom DAX measures:** Total Revenue, Total Rides, Fare per km, Avg Surge, Avg Trip Duration
- **Custom theme:** black and gold colour scheme, with a background image

## Highlights
- Built end to end in Power BI: data loading, DAX measures, visuals and styling
- Uses 7 chart types: line, column, bar, pie, map, KPI cards and a slicer
- Combines demand, pricing, traffic and time factors in one analysis
- Uses a dedicated date table for the time-based visuals
- Shows skills for Data Analyst roles: DAX, KPI design and dashboard storytelling

## DAX Measures Used
```dax
Total Revenue = SUM(UrbanCabFare[Final_Fare])
Total Rides = COUNTROWS(UrbanCabFare)
Avg Trip Duration (Min) = AVERAGE(UrbanCabFare[Trip_Duration])
Avg Surge (x) = AVERAGE(UrbanCabFare[Surge_Multiplier])
Fare per km = DIVIDE([Total Revenue], SUM(UrbanCabFare[Distance_km]))
```

## Tools & Skills
Power BI Desktop · DAX · Data Modelling · Data Visualization · KPI Design

## Key Takeaways
*(Add your own findings from the dashboard, for example:)*
- Which city has the highest revenue?
- Which day of the week has the most rides?
- Does heavy traffic raise the fare per km?

## Files
- `Cab_Fare_Analysis.pbit`: the Power BI template
- `UrbanCabFare.csv`: the dataset
- `dashboard.png`:screenshot (https://github.com/mayureshkamthe2k-ship-it/Cab-Fare-Analysis/blob/main/Screenshot%202026-12-12%20201221.png).

## Author
**Mayuresh Kamthe**: aspiring Data Analyst
[LinkedIn](https://www.linkedin.com/in/mayuresh-kamthe-36bbb0266)
