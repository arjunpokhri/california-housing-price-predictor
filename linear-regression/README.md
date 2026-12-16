# California Housing Linear Regression

An end-to-end supervised machine learning project that predicts district-level median house values (`MedHouseVal`) in California using Multiple Linear Regression (`scikit-learn`), complete with exploratory data analysis, residual diagnostics, and a 4-page analytical report.

---

## Project Files

- **[california_housing_linear_regression.ipynb](california_housing_linear_regression.ipynb)** — Executed Jupyter Notebook covering data loading, EDA, `80/20` train-test split, `LinearRegression` training, evaluation metrics, residual diagnostics, and future improvements.
- **[linear_regression_report.pdf](linear_regression_report.pdf)** — 4-page A4 summary report presenting dataset insights, visualizations, model coefficients, error metrics, and limitations.
- **[requirements.txt](requirements.txt)** — Pinned Python package dependencies.

---

## Dataset

- **Source:** Built-in `scikit-learn` California Housing dataset (`sklearn.datasets.fetch_california_housing(as_frame=True)`), derived from 1990 California census block-group data (Pace & Barry, 1997).
- **Size:** `20,640` rows × `9` `float64` columns (`0` missing values, `0` duplicate rows).
- **Input Features (8):** `MedInc`, `HouseAge`, `AveRooms`, `AveBedrms`, `Population`, `AveOccup`, `Latitude`, `Longitude`.
- **Target (`MedHouseVal`):** Median house value in units of `$100,000` (e.g., `2.0686` = `$206,856`). Note that `992` observations (`4.81%`) have `MedHouseVal >= 5.0`, including `965` observations (`4.68%`) right-censored at the exact `5.000010` (`$500,001`) reporting cap.

---

## Model & Test-Set Results

- **Train / Test Split:** `80% / 20%` (`random_state=42`) → `16,512` training rows and `4,128` test rows
- **Model:** `sklearn.linear_model.LinearRegression()`

| Metric | Value | Approx. Dollar Equivalent |
| :--- | :---: | :---: |
| **MAE (Mean Absolute Error)** | `0.533200` | `$53,320.01` |
| **RMSE (Root Mean Squared Error)** | `0.745581` | `$74,558.14` |
| **R-squared ($R^2$)** | `0.575788` | ~57.58% variance explained |

---

## Local Setup

Run these commands from the `linear-regression/` directory in PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name california-housing-linear-regression --display-name "Python (California Housing Linear Regression)"
.\.venv\Scripts\jupyter-notebook.exe california_housing_linear_regression.ipynb
```

---

## References

- [scikit-learn: `fetch_california_housing`](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html)
- [scikit-learn: `LinearRegression`](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)
- Pace, R. Kelley, and Ronald Barry (1997). *Sparse Spatial Autoregressions*, Statistics & Probability Letters, 33(3), 291–297.
