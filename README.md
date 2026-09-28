# Bike Sharing Demand Analysis

Advanced database course project analyzing hourly bike-sharing demand with SQL analytics, OLAP-style exploration, window functions, feature engineering, and machine learning (Random Forest and Gradient Boosted Trees).

![Hourly demand patterns](screenshots/02_hourly_demand_patterns.png)

## Highlights

| Result | Value |
|---|---|
| Records analysed | 17,377 hourly observations (2011–2012) |
| Best model | Gradient Boosted Trees |
| R² on a random 80/20 split | **0.951** (RMSE 38.6 rentals/hour) |
| R² on a chronological hold-out (train < Sep 2012, test Sep–Dec 2012) | **0.903** (RMSE 67.8) |
| Top demand drivers | hour of day, working day / rush hour, year, temperature |

The chronological hold-out is the stricter test: a random split lets the model see the hours immediately before and after every test hour, so the time-based score is the one to quote for forecasting.

## Project Overview

The notebook is organised as an end-to-end analytical pipeline:

1. **Preprocessing:** type fixes, year decoding, duplicate removal, outlier flagging (|z| > 3, kept), zero-windspeed flagging, min-max normalisation, and engineered features (peak period, rush hour, part of day).
2. **Database design:** star-schema style fact table in SQLite, with views standing in for PostgreSQL partitions and materialised views.
3. **OLAP analysis:** season × weather and season × part-of-day cubes, plus a manual ROLLUP hierarchy (year → season → part of day).
4. **Window functions:** 7-day and 30-day rolling averages, rolling volatility, LAG/LEAD hour-over-hour deltas, and month-over-month change, each with its PostgreSQL SQL equivalent.
5. **Demand drivers and query optimisation:** correlation ranking, data-derived demand rules, and index benchmarks.
6. **Machine learning:** Random Forest vs GBT regression, 5-fold cross-validation, a chronological hold-out, feature importance, separate casual and registered sub-models, and error analysis.

## Screenshots

| | |
|---|---|
| ![Seasonal demand](screenshots/01_seasonal_demand.png) | ![Weather impact](screenshots/03_weather_impact.png) |
| ![OLAP cube](screenshots/04_olap_cube.png) | ![Rolling aggregates](screenshots/05_rolling_aggregates.png) |
| ![Demand driver dashboard](screenshots/06_demand_driver_dashboard.png) | ![GBT evaluation](screenshots/07_gbt_model_evaluation.png) |

![Feature importance](screenshots/08_feature_importance.png)

## Repository Contents

- `BikeSharing_ML.ipynb`: main notebook, committed **with outputs** so every table and chart renders on GitHub.
- `dataset.csv`: raw hourly dataset (UCI Bike Sharing, OpenML id 42712).
- `bike_sharing_preprocessed.csv`: cleaned and feature-engineered dataset produced by Phase 1.
- `screenshots/`: key figures exported from the executed notebook.

## How to Run

```bash
python -m pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
jupyter nbconvert --to notebook --execute --inplace BikeSharing_ML.ipynb
```

Or open the notebook in Jupyter, VS Code, or Google Colab and run all cells top to bottom (`dataset.csv` must be in the same folder). A full run takes about 2–4 minutes on a laptop. Tested with Python 3.11, pandas 3.0, scikit-learn 1.9, and matplotlib 3.10+.

## Key Database Concepts Demonstrated

- Relational table creation and indexing in SQLite (`sqlite3` from the standard library)
- Aggregation with `GROUP BY`, `ORDER BY`, `COUNT`, `SUM`, `AVG`
- OLAP-style cubes and ROLLUP hierarchies built with `UNION ALL`
- Views as stand-ins for partitions and materialised views
- Window-function patterns (rolling averages, LAG/LEAD) with their PostgreSQL equivalents
- Index creation and query timing comparisons

## Notes on Methodology

- The dataset has no day-of-month column, but rows are stored chronologically. Rolling windows and LAG/LEAD therefore follow the original row order within each month; sorting by hour would mix different days together.
- Outliers are real peak-demand events, so they are flagged rather than removed.
