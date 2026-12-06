# Milestone 2: Google Play Store EDA

## Project overview
This project explores a dataset of Google Play Store apps. It checks data quality, studies patterns in app ratings, categories, prices, and installs, creates visualizations, and adds useful features.

## Dataset
The original CSV is `googleplaystore.csv`. It contains app details such as category, rating, reviews, install range, price, size, and last update date.

Dataset source: https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv

## Files
- `Milestone2_GooglePlay_EDA.ipynb` — notebook containing the analysis and code.
- `googleplaystore.csv` — original dataset.
- `cleaned_googleplaystore_features.csv` — cleaned dataset with new features.

## What the notebook does
- Inspects the dataset’s size, columns, types, and missing values.
- Removes exact duplicate rows and one malformed row.
- Explores app ratings, categories, prices, and installs with charts.
- Creates features such as numeric prices, app size groups, update month, and log-transformed review and install counts.
- Saves the cleaned data as a CSV file.

## Key findings
Most apps in the dataset are free. App ratings are generally high, but some apps have no rating. Install and review counts vary greatly, with a small number of apps having very large counts. The data is a historical snapshot, so it may not match the current Play Store.

## How to run
Open `Milestone2_GooglePlay_EDA.ipynb` in Jupyter and run the cells from top to bottom. Keep `googleplaystore.csv` in the notebook’s working folder.
