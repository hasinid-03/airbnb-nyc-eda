"EDA on NYC Airbnb listings — data cleaning, pandas analysis"
# Airbnb NYC EDA
Exploratory data analysis on the New York City Airbnb Open Data (2019) dataset — 
48,895 listings across 5 boroughs.

## What I did
- Cleaned missing values in `name`, `host_name`, and `reviews_per_month`
- Converted `last_review` to proper datetime format
- Removed invalid $0-price listings
- Analyzed price trends by borough and room type using groupby and value_counts

## Key findings
- Manhattan listings average $196.88/night — ~29% above the citywide average of $152.76
- Entire homes/apartments make up over half of all listings (25,407 of 48,884)
- The 3 highest-priced listings were all exactly $10,000 — likely data entry errors, not real prices

## Tools
Python, Pandas, Jupyter Notebook

## Dataset
[NYC Airbnb Open Data on Kaggle](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data)
