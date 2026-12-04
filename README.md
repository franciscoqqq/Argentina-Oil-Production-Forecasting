# Argentina Oil Production Forecasting

Machine learning for monthly oil production forecasting in Argentina's unconventional oil and gas wells.

## Project Overview

This project explores the application of machine learning to predict monthly oil production at the well level using publicly available historical production data from Argentina's Secretariat of Energy.

The main objective is to determine whether machine learning models can outperform traditional forecasting baselines while maintaining a realistic temporal evaluation strategy.

## Key Results

The selected model, LightGBM with an L1 objective, achieved the following results on the 2025 test set:

| Metric | Persistence | LightGBM L1 |
|---|---:|---:|
| MAE (m³) | 119.19 | 103.80 |
| WAPE (%) | 24.13 | 21.02 |
| Monthly aggregate WAPE (%) | 5.99 | 1.92 |

- 12.91% reduction in well-level MAE.
- 67.95% reduction in monthly aggregate MAE.
- 295,065 well-month observations used for modeling.
- 21 predictive features.
- Five expanding-window cross-validation folds.

## Methodology

The project includes:

- Exploratory data analysis.
- Data quality assessment.
- Temporal feature engineering.
- Lagged production variables.
- Scikit-learn preprocessing pipelines.
- Supervised regression models.
- Temporal cross-validation.
- Hyperparameter optimization.
- Model interpretability and error analysis.

## Models

- Persistence baseline
- Three-month moving average
- Linear Regression
- Ridge Regression
- Random Forest
- XGBoost
- LightGBM

## Data Source

Public data provided by Argentina's Secretariat of Energy.

[Oil and gas production by well - Chapter IV](https://www.datos.gob.ar/es/dataset/energia-produccion-petroleo-gas-por-pozo-capitulo-iv)

## Limitations

The model performs one-month-ahead retrospective forecasts and requires sufficient historical production data.

The aggregated results refer only to eligible well-month observations in the test dataset, not Argentina's entire oil production.

Further independent temporal evaluation is required before operational deployment.

## Technologies

Python, Pandas, NumPy, Scikit-learn, LightGBM, XGBoost, Matplotlib, Seaborn and Folium.

## Project Status

Model development and academic evaluation completed.

Professional repository development in progress.

## Author

Francisco Quarin

- [LinkedIn](https://www.linkedin.com/in/francisco-quarin)
- [GitHub](https://github.com/franciscoqqq)
