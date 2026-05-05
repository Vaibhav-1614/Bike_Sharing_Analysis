# Bike Sharing Demand Analysis

Advanced database course project analyzing bike sharing demand with SQL-based analytics, OLAP-style exploration, feature engineering, and machine learning.

## Project Overview

This project studies bike rental demand using historical bike sharing data. The workflow starts with data loading and preprocessing, then moves into database-style analysis using SQLite queries inside a Jupyter notebook. The final phase applies machine learning models to predict rental demand from weather, seasonality, time, and usage patterns.

The project is organized as an end-to-end analytical pipeline:

1. Load and inspect the raw dataset.
2. Clean, transform, and engineer useful demand features.
3. Store the processed data in SQLite for SQL analysis.
4. Run OLAP-style aggregations, views, indexing experiments, and demand-driver queries.
5. Train and evaluate machine learning models for demand prediction.

## Repository Contents

- `BikeSharing_ML.ipynb` - Main notebook containing preprocessing, database analysis, visualizations, SQL queries, and machine learning.
- `dataset.csv` - Raw bike sharing dataset used as the project input.
- `bike_sharing_preprocessed.csv` - Preprocessed dataset generated from the cleaning and feature engineering workflow.

## Key Database Concepts Demonstrated

- Relational table creation through SQLite.
- SQL aggregation with `GROUP BY`, `ORDER BY`, `COUNT`, `SUM`, `AVG`, and related analytical functions.
- OLAP-style analysis across season, weather, working day, rush hour, and time dimensions.
- View creation for reusable analytical slices.
- Rollup-style summaries adapted for SQLite.
- Index creation and query optimization discussion.
- Demand-driver analysis using structured SQL queries.

## Machine Learning Component

The notebook also evaluates demand prediction models using Python data science libraries. It includes feature preparation, train/test splitting, model training, cross-validation, and performance metrics for regression-based prediction.

## How to Run

1. Open `BikeSharing_ML.ipynb` in Jupyter Notebook, JupyterLab, VS Code, or Google Colab.
2. Make sure `dataset.csv` is in the same directory as the notebook.
3. Run the notebook cells from top to bottom.
4. Review the generated SQL outputs, visualizations, and model evaluation results.

## Python Libraries Used

The notebook uses common Python analytics libraries:

- pandas
- numpy
- matplotlib
- seaborn
- scipy
- scikit-learn
- sqlite3

`sqlite3` is included with the Python standard library.

## Academic Focus

This project emphasizes the connection between database analytics and predictive modeling. The SQL sections show how structured queries can reveal demand patterns across time, weather, seasonality, and rider behavior, while the machine learning sections use those engineered insights to support demand forecasting.

