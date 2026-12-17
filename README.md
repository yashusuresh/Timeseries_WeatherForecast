# India Weather Rainfall Forecasting

A time-series forecasting project that analyzes historical rainfall records in India and compares **ARIMA** and **SARIMA** models to forecast monthly rainfall.

## Project Overview

The project uses historical weather data stored in an Excel file. It focuses on the `date_of_record` and `rainfall` fields, converts the observations into a monthly time series, checks stationarity, and builds forecasting models.

The notebook compares two statistical forecasting approaches:

- **ARIMA** — models trend and autocorrelation in the time series.
- **SARIMA** — extends ARIMA by modelling seasonal patterns.

Model performance is evaluated using **Mean Absolute Error (MAE)** and **Root Mean Squared Error (RMSE)**.

## Project Files

```text
.
├── Weather Forecast_timeseries.ipynb
├── india_weather_rainfall_data(1).xlsx
└── README.md
```

Keep the Excel dataset in the project directory, or update the dataset path in the notebook to match its location.

## Technologies and Libraries

- Python
- Jupyter Notebook / Google Colab
- pandas
- NumPy
- Matplotlib
- Seaborn
- statsmodels
- scikit-learn
- openpyxl (Excel file support)

## Workflow

The notebook follows these main steps:

1. **Load the dataset** from the Excel workbook.
2. **Select relevant fields** by removing unrelated weather and station columns. The analysis retains the date and rainfall information.
3. **Explore and clean the data** by checking missing values and rainfall statistics.
4. **Handle missing rainfall values** using the median.
5. **Detect and handle outliers** in rainfall using the Interquartile Range (IQR) method and cap values at the calculated limits.
6. **Prepare the time series** by converting `date_of_record` to datetime, grouping rainfall observations by date, and resampling to month-start frequency (`MS`) using the mean.
7. **Visualize monthly rainfall** to inspect the historical pattern.
8. **Check stationarity** using the Augmented Dickey-Fuller (ADF) and KPSS tests.
9. **Apply transformations**: log transformation, first differencing, and seasonal differencing with a period of 12.
10. **Split the data chronologically** into training data and the final 12 months for testing.
11. **Train and forecast with ARIMA** using order `(1, 1, 1)`.
12. **Train and forecast with SARIMA** using order `(1, 1, 1)` and seasonal order `(1, 1, 1, 12)`.
13. **Evaluate and compare** the forecasts using MAE and RMSE, and plot actual values against predictions.
14. **Generate future forecasts** for 12 monthly periods using models fitted on the full log-transformed series.

## Setup

### 1. Clone or download the project

Download the notebook and Excel dataset into the same folder.

### 2. Create and activate a virtual environment (Windows PowerShell)

```powershell
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
.\.venv\Scripts\Activate.ps1
```

If PowerShell activation is blocked by your organization's policy, you can use Command Prompt instead:

```cmd
.venv\Scripts\activate.bat
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn openpyxl jupyter
```

## Run the Notebook

### Option A: Jupyter Notebook locally

From the project directory, run:

```bash
jupyter notebook
```

Open `Weather Forecast_timeseries.ipynb` and execute the cells in order.

In the notebook, replace the Google Colab-specific mounting and dataset-loading cells:

```python
from google.colab import drive
drive.mount('/content/drive')

df = pd.read_excel('/content/drive/MyDrive/Time series project/india_weather_rainfall_data.xlsx')
```

with a local file path, for example:

```python
import pandas as pd

df = pd.read_excel("india_weather_rainfall_data(1).xlsx")
```

Make sure the filename matches the Excel file you have downloaded.

### Option B: Google Colab

Upload the notebook and Excel dataset to Google Drive. Update the `pd.read_excel()` path in the notebook to the actual location of the dataset in your Drive, then run the notebook cells in order.

## Models and Evaluation

| Model | Configuration in notebook |
|---|---|
| ARIMA | `order=(1, 1, 1)` |
| SARIMA | `order=(1, 1, 1)`, `seasonal_order=(1, 1, 1, 12)` |

The notebook calculates:

- **MAE:** average absolute difference between actual and predicted rainfall. Lower values indicate smaller average errors.
- **RMSE:** square root of the average squared prediction error. Lower values indicate better fit, with larger errors penalized more heavily.

The notebook prints a comparison table and plots actual rainfall alongside ARIMA and SARIMA predictions. The model with the lower error values performs better on the selected test period; performance should be assessed using both metrics and the forecast plots.

## Outputs

When all notebook cells run successfully, the notebook produces:

- Monthly rainfall time-series plot
- Stationarity test p-values (ADF and KPSS)
- ARIMA model summary and forecast plot
- SARIMA model summary and forecast plot
- MAE and RMSE comparison table
- ARIMA vs. SARIMA comparison plot
- A 12-month future forecast table and plot

## Notes and Limitations

- The notebook currently uses a chronological holdout of the last **12 monthly observations** for model evaluation.
- The seasonal period is set to **12**, representing annual seasonality in monthly data.
- The notebook applies a log transformation, so rainfall values must be positive for `np.log()` to work. Check for zero or negative rainfall values before running that step.
- The future forecast date range is explicitly set in the notebook to begin on `2025-01-01`. Update this start date if forecasting a different future period.
- The notebook's future forecast is generated after fitting each model to the full available time series. The holdout comparison and future forecast are separate steps.
- Forecast accuracy depends on the quality, coverage, and consistency of the source dataset. Results are estimates, not guaranteed weather predictions.
- No precomputed accuracy scores are stated here; run the notebook to calculate MAE and RMSE for the supplied dataset.

## Author

Add your name, institution, and contact details here if you are preparing this project for academic submission or a portfolio.
