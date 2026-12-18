# NYC Yellow Taxi Trips (Jan-Jun 2024)

                       B142 Data Integration 

- Name: Muhammad Ahsan Tahir
- Roll no : GH1050837

In this project i built a data pipeline in PySpark on Databricks using around 20 million NYC yellow taxi trips from january to june 2024.

## why i chose this topic

i chose this topic because it is a real big data which has around 20 million trips for 6 months , and it has alot of mess like missing values , wrong dates and negative fares,  it has one file per month , so i had to merge them ,the zones names are in seperate csv file , so i had to join two different sources together.  


## Dataset

- Taxi trips (parquet files): https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
-  Zone lookup (csv): https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv

- Direct file link: https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet

## Notebooks
1. 1_loading_data - This file loads the 6 months and joins them into one table
2. 2_exploring_data - This file looks for missing values and weird data
3. 3_cleaning_data - This file removes bad rows and fills missing values
4. 4_adding_columns - This file adds new columns like trip time, speed and zone names
5. 5_analysis - finds patterns in the trips
6. 6_charts - makes the charts
7. 7_spark_sql - same analysis with SQL and saves the final data as parquet


## Cleaning
Started with 20,332,093 trips and ended with 19,389,424 after removing wrong dates, impossible trips and bad fares.


## What i found
- most trips happen at 6 pm, fewest at 4 am
- thursday is the busiest day, monday is the quietest
- around 89% of pickups are in manhattan
- airport trips are only about 8% of trips but make about 21% of the money
- card payers tip around 25%


## Charts
![Trips by hour](charts/trips_by_hour.png)
![Trips by day](charts/trips_by_day.png)
![Top 10 zones](charts/top_10_zones.png)
![Airport vs normal](charts/airport_vs_normal_cost.png)


## How to run
1- download the data
2- make a databrick account
3- create a volume called nyc_taxi_raw (catalog workspace, schema b142) and upload
   the 6 files yellow_tripdata_2024-01.parquet ... yellow_tripdata_2024-06.parquet
   and taxi_zone_lookup.csv to /Volumes/workspace/b142/nyc_taxi_raw/
4- get the code
5- run the notebooks in order from 1 to 7


## Video
will be uploaded soon