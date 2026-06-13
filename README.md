# Beijing PM2.5 Time Series Analysis

This project analyzes PM2.5 air pollution levels recorded at the US Embassy in Beijing from 2010 to 2014. The main goal is to study whether daily average PM2.5 concentrations can be modeled and forecasted using time series methods, especially ARIMA and SARIMA models.

The project was completed for a time series course and focuses on applying concepts such as aggregation, exploratory data analysis, log transformation, ACF/PACF interpretation, model diagnostics, and short-term forecasting.

## Research Question

Can daily average PM2.5 concentration at the US Embassy in Beijing from 2010 to 2014 be modeled using ARIMA or SARIMA methods for short-term forecasting, while accounting for missing data, noise, and the limitation that the results may not generalize to all of Beijing?

## Data

The dataset comes from the UCI Machine Learning Repository and contains hourly PM2.5 measurements from the US Embassy in Beijing. It also includes meteorological variables from Beijing Capital International Airport.

Dataset details:

* Time period: January 1, 2010 to December 31, 2014
* Frequency: Hourly observations
* Number of observations: 43,824
* Main target variable: PM2.5 concentration
* Missing values: Present in the PM2.5 column
* Additional variables: temperature, pressure, dew point, wind direction, wind speed, snow, and rain

For this analysis, the hourly PM2.5 data was aggregated into daily averages to reduce short-term noise and make the series more appropriate for ARIMA-style modeling.

## Methods

The analysis follows a standard time series workflow:

1. Load and inspect the raw dataset
2. Check and handle missing PM2.5 observations
3. Plot the raw hourly PM2.5 series
4. Aggregate hourly PM2.5 into daily averages
5. Explore daily PM2.5 patterns through plots and summary statistics
6. Apply a log transformation to stabilize variability
7. Use ACF and PACF plots to guide model selection
8. Fit several ARMA and SARIMA candidate models
9. Compare models using diagnostics, coefficient significance, AIC, and BIC
10. Produce a 7-day forecast using the final selected model

## Final Model

The final selected model was an ARMA(2, 0), also written as an AR(2) model, fitted to the logged daily PM2.5 series.

This model was selected because it had:

* Significant AR coefficients
* The lowest AIC and BIC among the tested candidate models
* Residual diagnostics that showed little remaining autocorrelation
* A simpler structure than the more complex SARIMA candidates

## Key Findings

The original hourly PM2.5 data was highly variable and contained large pollution spikes. After aggregating to daily averages, the series became smoother and easier to model.

The logged daily PM2.5 series showed a clear AR(2)-type structure based on the ACF and PACF plots. More complex seasonal models were tested, but they did not improve enough to justify the added complexity. The final AR(2) model was able to capture short-term dependence and produce a reasonable 7-day forecast.

## Limitations

This project has several important limitations:

* The PM2.5 data comes from one monitoring location, so results should not be generalized to all of Beijing.
* Aggregating hourly data to daily averages reduces noise but also removes some within-day information.
* Missing PM2.5 values may affect the completeness of the time series.
* The final model only uses past PM2.5 values and does not include weather variables.
* Extreme pollution spikes are difficult to forecast using a simple univariate ARMA model.

## Requirements

The project was completed in R. Main packages used:

```r
library(tidyverse)
library(lubridate)
library(astsa)
```

## How to Run

1. Download the Beijing PM2.5 dataset from the UCI Machine Learning Repository.
2. Place the CSV file in the project folder.
3. Open the R Markdown file.
4. Knit the report to PDF.

The main analysis is contained in the R Markdown report, including the data cleaning, EDA, model fitting, diagnostics, and forecasting code.

## References

* UCI Machine Learning Repository: Beijing PM2.5 Data
* California Air Resources Board: Inhalable Particulate Matter and Health
* U.S. Environmental Protection Agency: Health and Environmental Effects of Particulate Matter
