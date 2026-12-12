# Chicago Crime Time Series Forecasting

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Hjarrar14/chicago-crime-time-series-forecasting/blob/main/Chicago_Crime.ipynb)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![statsmodels](https://img.shields.io/badge/statsmodels-SARIMA-green)
![Time Series](https://img.shields.io/badge/Time%20Series-forecasting-orange)

Forecasting crime trends in Chicago using time series analysis, to help law enforcement make data-driven decisions for resource allocation.

**Author:** Hisham Jarrar

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Dataset](#dataset)
3. [Exploratory Analysis](#exploratory-analysis)
4. [Forecasting Method](#forecasting-method)
5. [Model Results](#model-results)
6. [Future Forecast](#future-forecast)
7. [Recommendations](#recommendations)
8. [Tools](#tools)

---

<a id="project-overview"></a>

## Project Overview

The project answers questions from stakeholders about crime in Chicago from 2001 to 2022, and forecasts the monthly number of the two biggest crime types: **Theft** and **Battery**.

**Questions answered:**
1. Which police districts had the most and the fewest crimes in 2022?
2. Is the total number of crimes going up or down over the years? Which crime types move in the opposite direction?
3. Are crimes more common in the morning rush hour or the evening?
4. What will Theft and Battery look like in the next 6 months?

---

<a id="dataset"></a>

## Dataset

- **Name:** Chicago Crime 2001-2022 (several CSV files in one zip, combined into one table)
- **Size:** 7,713,109 crime records and 12 columns
- **Main columns:** `Date`, `Primary Type`, `Description`, `Location Description`, `Arrest`, `Domestic`, `Beat`, `District`, `Ward`, `Latitude`, `Longitude`
- **Preparation:**
  - `Date` was converted to a datetime and used as the index.
  - Crimes were counted per day, per month, and per year with `resample`.

Missing values: `Ward` (614,846), `Latitude` / `Longitude` (88,685 each), `Location Description` (10,928), and `District` (47). The time series only needs the date and the crime type, so these were not used.

---

<a id="exploratory-analysis"></a>

## Exploratory Analysis

### 1. Police districts in 2022
- **Most crimes:** District 8 (14,805 crimes), then District 6 (14,694) and District 12 (14,341).
- **Fewest crimes:** District 31 (15 crimes).

### 2. Crimes across the years

| Year | Total crimes |
|---|---:|
| 2001 | 485,886 |
| 2010 | 370,513 |
| 2015 | 264,787 |
| 2019 | 261,325 |
| 2020 | 212,194 |
| 2021 | 208,824 |
| 2022 | 238,858 |

- Total crime went **down by about 51%** from 2001 to 2022.
- The lowest year was 2021. In 2022 the total went up again.
- **Crime types that increased** while the total went down: Concealed Carry License Violation, Criminal Sexual Assault, Homicide, Human Trafficking, Interference with Public Officer, Obscenity, Stalking, and Weapons Violation.

### 3. Time of day
- The hourly chart shows that crimes are lowest around 5 AM, and higher in the afternoon and evening (the highest points are around noon and 7 PM).
- Crimes are **more common in the evening rush hour than in the morning rush hour**.
- Top 5 crimes in the morning rush hour (7-10 AM): Theft, Battery, Criminal Damage, Burglary, Other Offense.

### 4. Seasonality
Theft and Battery both have a clear yearly pattern: the lowest point is in winter (January-February) and the highest is in summer (July-August).
- The seasonal part is about **32%** of the variation in Theft.
- The seasonal part is about **28%** of the variation in Battery.

Because of this, seasonal models (SARIMA) were used.

---

<a id="forecasting-method"></a>

## Forecasting Method

The same steps were done for **Theft** and for **Battery** (monthly counts, 264 months):

1. **Seasonal decomposition** to check the seasonality.
2. **Stationarity test (Augmented Dickey-Fuller):** both series were not stationary. After one difference (`d = 1`) both became stationary.

| Series | p-value before | p-value after differencing |
|---|---:|---:|
| Theft | 0.585 | 0.0017 |
| Battery | 0.740 | 0.0003 |

3. **ACF / PACF plots** to choose the starting orders. Manual model: `ARIMA(1,1,1)(1,0,1)[12]`
4. **Train / test split:** the last **6 months** were kept as the test set (258 months for training).
5. **Auto ARIMA** (`pmdarima`) to search for better orders with the AIC score.
6. **Evaluation** with MAE, RMSE, R², and MAPE, and then a final forecast with the full data.

---

<a id="model-results"></a>

## Model Results

Results on the 6-month test set:

### Theft

| Model | Orders | MAE | RMSE | R² | MAPE | AIC |
|---|---|---:|---:|---:|---:|---:|
| Manual SARIMA | (1,1,1)(1,0,1)[12] | 232.74 | 287.11 | 0.533 | 4.73% | 3,759.5 |
| **Auto ARIMA** | (1,1,0)(1,0,2)[12] | **211.16** | **269.83** | **0.587** | **4.27%** | **3,741.3** |

Auto ARIMA is better on all metrics, so it was selected.

### Battery

| Model | Orders | MAE | RMSE | R² | MAPE | AIC |
|---|---|---:|---:|---:|---:|---:|
| Manual SARIMA | (1,1,1)(1,0,1)[12] | 84.59 | 109.89 | 0.875 | 2.33% | 3,700.5 |
| Auto ARIMA | (2,1,0)(1,0,1)[12] | 95.19 | 132.06 | 0.820 | 2.61% | 3,677.0 |

For Battery, Auto ARIMA has the lower AIC / BIC (better fit on the training data), and the manual SARIMA has the lower error on the test data. The final Battery forecast uses the Auto ARIMA orders.

---

<a id="future-forecast"></a>

## Future Forecast

The final models were trained on the **full data (2001-2022)** and used to forecast the **next 6 months** after December 2022.

| Crime type | Model | First forecast month | Last forecast month | Net change | Percent change |
|---|---|---:|---:|---:|---:|
| Theft | (1,1,0)(1,0,2)[12] | 4,031 | 4,921 | +889 | +22.06% |
| Battery | (2,1,0)(1,0,1)[12] | 2,867 | 3,793 | +927 | +32.33% |

- **Theft** has the highest monthly count at the end of the forecast (4,921 vs. 3,793 for Battery).
- **Battery** has the highest net change (+927) and percent change (+32.33%).
- Both forecasts go up during the 6 months. This follows the seasonal pattern of both crimes, which rise from winter to summer.

---

<a id="recommendations"></a>

## Recommendations

1. **Prioritize Battery prevention.** It has the biggest forecast increase (+32%, +927 crimes per month). Suggested actions: community engagement programs, conflict resolution initiatives, and more police presence in high-risk areas.
2. **Keep a strong focus on Theft.** It is the most frequent crime, with about 4,921 crimes per month at the end of the forecast.
3. **Use a different strategy for each crime type.**
   - Battery: prevention and intervention that target violence.
   - Theft: deterrence and monitoring, such as surveillance, public awareness campaigns, and hotspot policing.

---

<a id="tools"></a>

## Tools

- **Language:** Python
- **Data:** pandas, NumPy
- **Visualization:** matplotlib, seaborn
- **Time series:** statsmodels (ARIMA / SARIMA, seasonal decomposition, ADF test, ACF / PACF), pmdarima (auto ARIMA)
- **Evaluation:** scikit-learn metrics (MAE, MSE, RMSE, R², MAPE)

---

## Repository Files

| File | Description |
|---|---|
| `Chicago_Crime.ipynb` | Full project: data preparation, stakeholder questions, SARIMA / Auto ARIMA models, forecasts, recommendations |
| `README.md` | Project documentation |
