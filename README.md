
# Hotel Demand Forecasting Project

## Project Overview

This project forecasts daily room demand for hotel properties using the `sample_hotels.parquet` dataset. The goal is to compare multiple forecasting models and determine which models perform best across the hotel demand time series.

Although the assignment description referenced 17 hotel properties, the provided dataset contained 19 unique hotel IDs. Therefore, this project uses all 19 available hotel time series.

## Forecasting Goal

The goal is to forecast daily room demand for the next 4 weeks.

- Forecast horizon: 28 days
- Cross-validation: 5-fold time-series cross-validation
- Frequency: Daily

## Models Compared

The following forecasting models were evaluated:

- Naive
- Seasonal Naive
- AutoETS
- AutoARIMA
- LightGBM
- NBEATS
- NHITS

The assignment listed AutoNBEATS and AutoNHITS, but the Colab environment did not support importing AutoNBEATS. Therefore, this project used the corresponding NBEATS and NHITS neural forecasting architectures with fixed hyperparameters.

## Evaluation Metrics

Model performance was evaluated using:

- ME: Mean Error
- MAE: Mean Absolute Error
- RMSE: Root Mean Squared Error
- MAPE: Mean Absolute Percentage Error

## Main Results

The best model by MAE was: **AutoARIMA**

The best model by RMSE was: **LightGBM**

The best model by MAPE was: **NBEATS**

No single model performed best across every metric. This suggests that model performance depends on the evaluation measure being used. MAE is useful for measuring average absolute error, RMSE places more weight on larger errors, and MAPE evaluates errors in percentage terms.

## Output Files

This repository includes:

- `combined_cv_predictions.csv`: Cross-validation predictions from all models
- `overall_model_metrics.csv`: Overall model performance metrics
- `metrics_by_series_and_model.csv`: Metrics by hotel/property and model
- `model_win_counts.csv`: Number of times each model won by metric
- `forecast_plots/`: Forecast vs actual plots for each hotel property

## Conclusion

Overall, the models produced different strengths depending on the metric used. The neural and machine learning models generally performed competitively with the statistical forecasting models. The final results show the importance of comparing multiple models rather than relying on only one forecasting method.
