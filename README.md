# 📦 Quantity Analysis — Time Series Forecasting

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/statsmodels-ARIMA-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/scikit--learn-Metrics-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge" />
</p>

<p align="center">
  A structured end-to-end time series analysis and demand forecasting pipeline built on <strong>40,563 retail transaction records</strong> (2019–2020). Covers data ingestion, EDA, classical decomposition, ARIMA modelling with walk-forward validation, and quantified evaluation.
</p>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Project Structure](#-project-structure)
- [Dataset](#-dataset)
- [Methodology](#-methodology)
- [Results](#-results)
- [Installation](#-installation)
- [Usage](#-usage)
- [Recommendations & Next Steps](#-recommendations--next-steps)
- [Tech Stack](#-tech-stack)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🔍 Overview

This project applies classical time series techniques to understand and forecast **daily product quantity sold** from a multi-category retail dataset. The pipeline is fully reproducible inside a single Jupyter Notebook and serves as a documented baseline for production forecasting systems.

**Key outcomes:**
- Confirmed **weekly seasonality (period = 7)** and a **long-term upward demand trend** via additive decomposition
- Trained an **ARIMA(5, 1, 0)** baseline using **walk-forward (rolling-origin) validation**
- Achieved a test-set **RMSE of 1,105.68 units** across a 147-day evaluation window — the benchmark for all future model iterations
- Identified four model improvement pathways: SARIMA, Prophet, LSTM, and SARIMAX with exogenous variables

---

## 📁 Project Structure

```
quantity-analysis-timeseries/
│
├── Quantity_Analysis_TimeSeries.ipynb   # Main analysis notebook
├── Raw Data_Predictive Analysis.xlsx    # Source transaction dataset
│
├── outputs/
│   ├── raw_time_series_plot.png         # Daily sales over time
│   ├── decomposition_analysis.png       # Trend / Seasonality / Residuals
│   └── forecast_evaluation_plot.png     # Actual vs Forecasted (test window)
│
├── requirements.txt                     # Python dependencies
└── README.md
```

---

## 📊 Dataset

| Attribute | Value |
|---|---|
| **Source file** | `Raw Data_Predictive Analysis.xlsx` |
| **Raw records** | 40,563 order-level rows |
| **Date range** | 2019-01-01 → 2020-12-31 |
| **Target variable** | `total_qty_sales` (units sold per order) |
| **Aggregated series** | 731 daily observations |

### Schema

| Column | Type | Notes |
|---|---|---|
| `OrderDate` | datetime64 | Transaction date |
| `ParentProductIdNew` | int64 | Anonymised product ID |
| `ParentProductNew` | object | Anonymised product label |
| `ProductCategoryNew` | object | Category grouping |
| `ArtistNameNew` | object | Creator field |
| `total_qty_sales` | int64 | **Target variable** |
| `Selling Price` | float64 | Unit price |
| `productListViews` | float64 | Page views (36.9% null) |
| `productListClicks` | float64 | Page clicks (36.9% null) |

---

## 🔬 Methodology

The pipeline follows five sequential stages:

```
Raw Transactions (40,563 rows)
        │
        ▼
1. Pre-Processing
   ├── Cast OrderDate → datetime64
   ├── groupby('OrderDate').sum() → 731-obs daily series
   ├── asfreq('D') + fillna(0) → contiguous timeline
   └── Null audit (productListViews / Clicks flagged)
        │
        ▼
2. Exploratory Data Analysis
   └── Raw time series plot, statistical description
        │
        ▼
3. Classical Decomposition  (model='additive', period=7)
   ├── Trend component    → long-term upward drift
   ├── Seasonal component → weekly cycle confirmed
   └── Residuals          → white-noise-like (adequate fit)
        │
        ▼
4. ARIMA(5, 1, 0) Modelling
   ├── Train / Test split: 584 / 147 obs  (80% / 20%)
   └── Walk-forward validation (one-step-ahead, 147 forecasts)
        │
        ▼
5. Evaluation
   ├── MSE  = 1,222,526.75
   └── RMSE = 1,105.68 units  ← benchmark
```

### Walk-Forward Validation

Rather than a single batch forecast, the model is re-fitted at every test step to avoid look-ahead bias:

```python
history = list(train['total_qty_sales'])
predictions = []

for t in range(len(test)):
    model = ARIMA(history, order=(5, 1, 0))
    model_fit = model.fit()
    yhat = model_fit.forecast()[0]
    predictions.append(yhat)
    history.append(test['total_qty_sales'].iloc[t])
```

---

## 📈 Results

| Metric | Value |
|---|---|
| **Test observations** | 147 days |
| **MSE** | 1,222,526.75 |
| **RMSE** | **1,105.68 units** |
| **Log Likelihood (train)** | −4,424.823 |

> **Interpretation:** On average, each one-step-ahead forecast deviated from actual daily quantity by ~1,106 units. The elevated MSE relative to RMSE suggests isolated spike days where ARIMA(5,1,0) — which has no explicit seasonal term — under-performed.

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/quantity-analysis-timeseries.git
cd quantity-analysis-timeseries
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### `requirements.txt`

```
pandas>=1.5
numpy>=1.23
matplotlib>=3.6
seaborn>=0.12
statsmodels>=0.13
scikit-learn>=1.1
openpyxl>=3.0
jupyter>=1.0
```

---

## 🚀 Usage

```bash
jupyter notebook Quantity_Analysis_TimeSeries.ipynb
```

Run all cells top-to-bottom. The notebook will:
1. Load and pre-process the Excel dataset
2. Generate and save EDA and decomposition plots to `outputs/`
3. Train the ARIMA model and run walk-forward validation
4. Print MSE / RMSE and save the forecast evaluation plot

> **Note:** Update the file path in the data loading cell if your Excel file is located elsewhere:
> ```python
> df = pd.read_excel('path/to/Raw Data_Predictive Analysis.xlsx')
> ```

---

## 🔭 Recommendations & Next Steps

| Priority | Model | Rationale |
|---|---|---|
| 🟢 Near-term | **SARIMA** | Explicitly encodes weekly seasonality (period=7) — highest expected RMSE reduction |
| 🟡 Medium-term | **Prophet** | Handles multiple seasonalities, holidays, and missing data natively |
| 🟡 Medium-term | **SARIMAX** | Integrates `Selling Price`, `productListViews`, `productListClicks` as exogenous regressors |
| 🔴 Long-term | **LSTM** | Captures non-linear, long-range temporal dependencies at scale |

**Before SARIMAX integration:** impute the 14,972 null values in `productListViews` / `productListClicks` (forward-fill, KNN, or category-conditioned mean).

---

## 🛠 Tech Stack

- **Language:** Python 3.9+
- **Notebook:** Jupyter
- **Data:** pandas, numpy, openpyxl
- **Modelling:** statsmodels (ARIMA, seasonal_decompose)
- **Evaluation:** scikit-learn (mean_squared_error)
- **Visualisation:** matplotlib, seaborn

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/sarima-model`
3. Commit your changes: `git commit -m 'Add SARIMA implementation'`
4. Push to the branch: `git push origin feature/sarima-model`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Made with ❤️ by <strong>Manoj</strong>
</p>
