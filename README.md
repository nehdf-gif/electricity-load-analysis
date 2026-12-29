# Electricity Load Analysis

End-to-end electricity load analysis: data ingestion and cleaning with Pandas, storage and querying with SQLite, exploratory analysis of consumption patterns, feature engineering, and machine learning forecasting of demand peaks.

## Business Problem
Electricity providers must anticipate demand peaks to avoid overloads and blackouts. This project analyzes historical consumption patterns to understand when peaks occur and, ultimately, to forecast them.

## Dataset
Electricity Load Diagrams (Kaggle): electricity consumption of 370 clients, recorded every 15 minutes.
Source: https://www.kaggle.com/datasets/jacopoferretti/electricity-load-diagrams-engineered-features

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, SQLite, Jupyter

## Project Structure
- `notebooks/01_data_loading_cleaning.ipynb` : loading, datetime conversion, missing values
- `notebooks/02_exploratory_analysis.ipynb` : consumption by hour, day and season
- `notebooks/03_sqlite_pipeline.ipynb` : storing cleaned data in SQLite and querying it
- `sql/queries.sql` : SQL queries used in the project

## Key Findings
To be completed after exploratory analysis.

## How to Run
1. pip install -r requirements.txt
2. Download the dataset from Kaggle and place the CSV files in data/raw/
3. Run the notebooks in order
