# California Housing Price Prediction

This experiment compares Linear Regression, Ridge Regression, and a Decision Tree Regressor on the California Housing dataset. The [executed notebook](california_housing_model_comparison.ipynb) includes dataset inspection, feature scaling, model tuning, a comparison table, and an actual-versus-predicted plot.

[Read the PDF report](california_housing_model_comparison_report.pdf) for the methodology, results, and limitations.

## Run locally

Use Python 3.10 or later. The first notebook run downloads the California Housing dataset through scikit-learn.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab california_housing_model_comparison.ipynb
```

Select **Run → Restart Kernel and Run All Cells**.

## Results

All models used the same seeded 80/20 train–test split. Scaling was fitted inside each training fold. The final model was chosen by mean RMSE over five validation folds and then evaluated on the held-out test set. RMSE is in units of $100,000.

| Model | Mean validation RMSE | Test RMSE | Test R² |
| --- | ---: | ---: | ---: |
| Decision Tree (depth 8) | 0.655 | 0.650 | 0.678 |
| Ridge Regression (alpha 1.0) | 0.721 | 0.746 | 0.576 |
| Linear Regression | 0.721 | 0.746 | 0.576 |

The decision tree had the lowest validation RMSE. Its test RMSE was about $65,000.
