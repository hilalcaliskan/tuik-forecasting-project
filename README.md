# TUIK Forecasting Project

## 1. Project Overview

This project develops an R-based time series forecasting analysis using a data set obtained from the TUIK Data Portal. The selected data set is the Domestic Producer Price Index.

The main objective is to forecast the next monthly value of the Domestic Producer Price Index using the most recently available TUIK data. The selected variable is the Domestic Producer Price Index, Index Numbers [2003=100]. The project applies several forecasting methods, compares their forecast accuracy, selects the superior method, and produces a final next-period forecast.

## 2. Data Source and TUIK Connection

The data were accessed directly from the TUIK Data Portal using the `tuikr` R package.

- TUIK data set name: Domestic Producer Price Index
- TUIK theme/category: Price Statistics
- TUIK table name: Domestic Producer Price Index (2003=100)
- TUIK dataflow ID: NA because the selected table is an `istab` table
- Selected variable: Domestic Producer Price Index, Index Numbers [2003=100]
- Data frequency: Monthly
- Time coverage: January 2006 - April 2026
- Latest available observation: April 2026
- Latest available value: 5308.46
- Forecast target period: May 2026
- Date of data access: 2026-05-24
- R package used for data access: `tuikr`
- Package source: https://github.com/emraher/tuikr

The selected table was identified through `tuikr::statistical_tables()`. Since the selected table is an `istab` type table and does not provide a standard dataflow ID for direct `statistical_data()` access, the official TUIK table URL was accessed reproducibly in R using `httr::GET()`.

No manually downloaded, manually edited, copy-pasted, or externally prepared data file was used. All data access, cleaning, filtering, formatting, and time series transformation steps were performed inside the R Markdown notebook.

## 3. Research Objective

The objective of this project is to forecast the next monthly value of the Domestic Producer Price Index.

The Domestic Producer Price Index is meaningful for forecasting because it measures producer-side price movements in the domestic market. Producer prices are important because they may reflect changes in production costs, input prices, and price pressures before they are fully reflected in consumer prices.

The selected DPPI series is monthly and covers the period from January 2006 to April 2026. Therefore, it provides enough historical observations for applying and comparing different time series forecasting methods.

The latest available observation in the selected TUIK table is April 2026. Therefore, the forecast target period is May 2026.

## 4. Use of TUIK Data in R

The TUIK data were imported directly in R. The table was first identified by using the `tuikr` package. Because the selected DPPI table is an `istab` table, the official table URL was accessed through R using `httr::GET()`.

The raw table was published in wide format. The first column contained years, and the next twelve columns represented months. The table also contained descriptive metadata rows before the actual data. Therefore, the notebook transformed the raw table into a long monthly time series format.

The following R-based operations were applied:

- the Domestic Producer Price Index number variable was selected,
- the year and month information was converted into a monthly date variable,
- the data frequency was confirmed as monthly,
- the observations were sorted chronologically,
- the latest available observation was identified,
- the forecast target period was set as the month after the latest observation,
- missing values were checked,
- duplicate monthly periods were checked,
- the cleaned data were converted into a time series object.

No manually prepared, manually edited, or newly created data set was used.

## 5. Exploratory Time Series Analysis

The selected DPPI series shows a strong upward trend over time. This pattern is especially visible in the later years of the series. Because DPPI measures producer-side prices, this increase may reflect rising input costs, production costs, and broader producer price pressures.

Since the data are monthly, seasonal movements may also exist. For this reason, seasonal forecasting methods such as Seasonal Indices, Additive Decomposition, Multiplicative Decomposition, and Regression with Seasonal Dummy Variables were applied.

The data validation results were:

- Missing values: 0
- Duplicate periods: 0
- Number of observations: 244
- Time coverage: January 2006 - April 2026
- Latest available observation: April 2026
- Forecast target period: May 2026

There are no missing or duplicate monthly periods in the final forecasting data set. However, the strong upward movement in recent years may make simple linear or averaging methods less suitable for the final forecast.

## 6. Forecasting Methods Applied

The following forecasting methods were applied:

- Naive Forecasting: Applicable. It was used as a simple benchmark method.
- Moving Average: Applicable. A 3-month moving average was used to smooth recent short-term changes.
- Weighted Moving Average: Applicable. Recent observations were given higher weights using 0.20, 0.30, and 0.50.
- Exponential Smoothing: Applicable. It gives more importance to recent observations.
- Trend-Adjusted Exponential Smoothing: Applicable. It is suitable because the DPPI series has a strong upward trend.
- Linear Trend Projection: Applicable. It was used to evaluate whether a simple long-term linear trend can represent the series.
- Seasonal Indices: Applicable. The data are monthly and have 12 recurring seasonal periods.
- Additive Decomposition: Applicable. It separates the series into trend, seasonal, and random components.
- Multiplicative Decomposition: Applicable. It is possible because all DPPI index values are positive.
- Regression with Trend and Seasonal Dummy Variables: Applicable. It includes both a time trend and monthly seasonal dummy variables.

All required methods were considered and applied because the selected DPPI data are monthly, numeric, and long enough for time series forecasting.

## 7. Forecast Accuracy Comparison

The candidate methods were compared using the following measures:

- Bias / Mean Error
- MAD
- MSE
- MAPE
- RSFE
- Tracking Signal

The best-performing method according to MAPE, MAD, and MSE was Trend-Adjusted Exponential Smoothing.

Main comparison results:

| Method | Bias | MAD | MSE | MAPE | Next-Period Forecast |
|---|---:|---:|---:|---:|---:|
| Trend-Adjusted Exponential Smoothing | 0.9216 | 9.8492 | 491.6572 | 1.0831 | 5453.990 |
| Naive Forecasting | 21.3372 | 21.9051 | 2038.4812 | 1.7247 | 5308.460 |
| Exponential Smoothing | 21.2238 | 21.8455 | 2030.6633 | 1.7406 | 5308.444 |
| Weighted Moving Average | 36.0014 | 36.5317 | 5297.4144 | 2.7394 | 5203.790 |
| Moving Average | 42.1885 | 42.7818 | 7201.1389 | 3.1902 | 5161.193 |

The complete accuracy comparison table is saved in:

`outputs/tables/accuracy_comparison.csv`

## 8. Selection of the Superior Method

The selected superior method is Trend-Adjusted Exponential Smoothing.

This method was selected because it produced the lowest MAPE, MAD, and MSE among the candidate forecasting methods. Its MAPE was 1.0831, which means that it had the strongest relative forecast accuracy among the compared methods.

The selection is also reasonable for the structure of the DPPI series. The Domestic Producer Price Index shows a strong upward trend, especially in recent years. Trend-Adjusted Exponential Smoothing includes both level and trend components, so it is more suitable than methods that only use past averages or the previous month’s value.

The Tracking Signal of the selected method is high. This suggests that the forecast errors are not perfectly balanced over the fitted period. This issue is reported as a limitation. However, considering both numerical accuracy and the strong trend structure of the DPPI series, Trend-Adjusted Exponential Smoothing is still the most suitable method among the alternatives tested in this project.

## 9. Final Next-Period Forecast

The final forecast result is:

- Selected superior method: Trend-Adjusted Exponential Smoothing
- Date of data access: 2026-05-24
- Latest available TUIK observation: April 2026
- Latest available value: 5308.46
- Forecast target period: May 2026
- Forecasted value: 5453.99

The final forecast table is saved in:

`outputs/tables/final_forecast.csv`

## 10. Interpretation of Results

The selected method forecasts the Domestic Producer Price Index for May 2026 as approximately 5453.99.

This means that, based on the historical monthly DPPI pattern and the recent upward trend in producer prices, the index is expected to increase from 5308.46 in April 2026 to approximately 5453.99 in May 2026.

The result should be interpreted as a short-term statistical forecast. It does not explain all economic causes of producer price changes. Instead, it estimates the next monthly index value using past DPPI movements and the recent trend in the time series.

## 11. Limitations

This project has several limitations.

First, the analysis uses a univariate time series approach. The models use only historical DPPI values and do not include external explanatory variables such as exchange rates, energy prices, input costs, wages, interest rates, or policy changes.

Second, producer prices may be affected by sudden economic shocks and structural changes. These effects may cause future DPPI movements to differ from historical patterns.

Third, the selected superior method has a high Tracking Signal. This indicates that fitted forecast errors may contain systematic bias over the historical period. This issue should be considered when interpreting the final forecast.

Finally, the DPPI series has a strong and nonlinear upward movement in recent years. Some simpler methods, such as Linear Trend Projection and Regression with Seasonal Dummy Variables, may not fully capture this recent acceleration.

## 12. Reproducibility

Another user can reproduce the project by following these steps:

1. Clone or download the GitHub repository.
2. Open the project folder.
3. Open `forecasting_project.Rmd`.
4. Run the following command in R:

```r
rmarkdown::render("forecasting_project.Rmd")
```

5. The notebook will access the TUIK data directly through R, clean the data, apply the forecasting methods, generate plots, create output tables, and produce the final forecast.

The project does not require any manually downloaded data file. All data access is performed through reproducible R code.

## 13. Repository Structure

The repository structure is:

```text
tuik-forecasting-project/
├── README.md
├── forecasting_project.Rmd
├── forecasting_project.html
├── outputs/
│   ├── tables/
│   │   ├── accuracy_comparison.csv
│   │   ├── data_summary.csv
│   │   └── final_forecast.csv
│   └── figures/
│       ├── actual_series_plot.png
│       ├── naive_forecast_plot.png
│       ├── moving_average_plot.png
│       ├── weighted_moving_average_plot.png
│       ├── exponential_smoothing_plot.png
│       ├── trend_adjusted_smoothing_plot.png
│       ├── trend_projection_plot.png
│       ├── seasonal_indices_plot.png
│       ├── additive_decomposition_plot.png
│       ├── multiplicative_decomposition_plot.png
│       ├── regression_seasonal_dummy_plot.png
│       └── superior_method_plot.png
├── R/
│   ├── data_import.R
│   ├── forecasting_methods.R
│   ├── accuracy_measures.R
│   └── plots.R
├── tuik-forecasting-project.Rproj
└── .gitignore
```

## 14. Author

- Student name: Hilal Çalışkan
- Student number: 138723822
- Course name: Quantitative Analysis for Decision Making