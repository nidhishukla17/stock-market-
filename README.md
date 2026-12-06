# Stock Market Prediction Using Time Series Analysis in R

**Author:** Nidhi Shukla  
**Qualification:** MSc Data Science  
**University:** University of the West of England (UWE Bristol), United Kingdom  
**Research Year:** 2023  
**Primary Language:** R  
**Domain:** Data Science | Financial Analytics | Predictive Modelling | Time Series Forecasting

---

## 1. Project Overview

This research investigates the application of statistical and machine learning techniques to stock market forecasting, with a particular focus on the FTSE 100 index and the changing financial market conditions surrounding the COVID-19 pandemic.

The project explores historical market behaviour, trends, seasonality and forecasting performance through a comparative analysis of established time series algorithms.

Historical financial data from 2009 to 2022 was used to investigate the effectiveness and limitations of different predictive modelling approaches under varying market conditions.

The research combines exploratory data analysis, statistical testing, machine learning, data visualisation and quantitative model evaluation within an R-based analytical environment.

## 2. Research Motivation

Financial markets are influenced by complex economic, political and behavioural factors, making accurate forecasting a challenging data science problem.

Unexpected events, such as the COVID-19 pandemic, can disrupt established market patterns and affect the reliability of forecasting models.

This research was undertaken to explore whether historical financial patterns could support future price estimation and whether different forecasting techniques demonstrate varying levels of performance across different market conditions.

The study also examines whether more complex machine learning approaches necessarily provide better forecasting performance than conventional statistical methods.

## 3. Research Objectives

- Analyse historical European stock market behaviour.
- Investigate trends, seasonality and temporal dependencies within financial time series.
- Explore market behaviour during the COVID-19 pandemic.
- Implement and compare statistical and machine learning forecasting algorithms.
- Evaluate forecasting errors using quantitative performance metrics.
- Investigate the suitability of different predictive modelling techniques.
- Identify limitations and opportunities for improving time series forecasting methodologies.

## 4. Research Questions

1. How effectively can historical financial data be used to estimate future stock market index values?
2. How does forecasting performance vary across different time series algorithms?
3. How do changing market conditions influence predictive model performance?
4. Do machine learning models consistently outperform traditional statistical forecasting methods?
5. Which forecasting approaches warrant further investigation under different market conditions?

## 5. Dataset

Historical market data was retrieved using the `quantmod` package in R and Yahoo Finance market symbols.

### Market Indices

| Market Index | Region | Data Symbol |
|---|---|---|
| FTSE 100 | United Kingdom | ^FTSE |
| CAC 40 | France | ^FCHI |
| DAX | Germany | DAX |
| STOXX | Europe | ^STOXX |
| IBEX 35 | Spain | ^IBEX |

The initial exploratory analysis considered multiple European market indices, while the principal forecasting experiments focused on the FTSE 100.

The DAX series was excluded from subsequent comparative analysis because of limited historical coverage in the retrieved dataset.

### Research Periods

| Dataset | Requested Date Range |
|---|---|
| Historical market dataset | January 2009 – November 2022 |
| COVID-era dataset | December 2019 – November 2022 |

### Data Attributes

- Opening price
- Closing price
- Highest trading price
- Lowest trading price
- Adjusted closing price
- Trading volume, where available

Closing prices were used as the principal target variable for the forecasting experiments.

## 6. Research Methodology

The research followed a multi-stage analytical workflow.

**Stage 1: Data Acquisition**

Historical financial data was retrieved programmatically from online financial data sources.

**Stage 2: Data Preprocessing**

- Missing-value assessment
- Missing-value interpolation and removal
- Time series conversion
- Frequency identification
- Closing-price extraction
- Monthly data aggregation
- Chronological training and testing partitions

**Stage 3: Exploratory Data Analysis**

Historical market behaviour was examined using:

- Time series plots
- Candlestick charts
- Moving averages
- Market return analysis
- Comparative market visualisations
- Bollinger Bands
- Moving Average Convergence Divergence (MACD)
- Rate of Change (ROC)
- Commodity Channel Index (CCI)
- Average Directional Index (ADX)

**Stage 4: Statistical Analysis**

Statistical techniques were applied to investigate the underlying properties of the financial time series.

These included:

- Additive decomposition
- Multiplicative decomposition
- Trend and seasonal component analysis
- Augmented Dickey-Fuller (ADF) testing
- Differencing
- Autocorrelation analysis
- Residual diagnostics
- Ljung-Box testing

**Stage 5: Predictive Modelling**

Multiple statistical and machine learning algorithms were implemented to investigate their forecasting capabilities.

**Stage 6: Model Evaluation**

Forecasting errors were examined using quantitative evaluation metrics, graphical comparisons and model-specific diagnostic techniques.

## 7. Forecasting Algorithms

### 7.1 ARIMA

Autoregressive Integrated Moving Average was implemented to model temporal dependencies and historical patterns within financial time series.

Multiple ARIMA configurations were explored alongside automated parameter selection using `auto.arima()`.

### 7.2 Naïve Forecasting

Naïve forecasting was included as a baseline approach against which more complex forecasting techniques could be examined.

This method uses the most recent observation as the basis for future estimates.

### 7.3 Holt-Winters Exponential Smoothing

Holt-Winters forecasting was applied to investigate level, trend and seasonal components within the historical financial data.

### 7.4 Neural Network Autoregression (NNAR)

Neural network autoregression was implemented to explore nonlinear relationships between historical observations and future market values.

The model uses lagged time series observations as predictive inputs.

### 7.5 Prophet

Prophet was implemented to investigate financial time series forecasting through trend and seasonal component modelling.

The experiments included historical fitted values, future estimates and component visualisations.

### 7.6 K-Nearest Neighbours (KNN)

KNN-based time series forecasting was implemented to investigate whether similar historical patterns could support future value estimation.

The experiments included:

- Lag-based pattern matching
- Neighbour selection
- Additive transformation
- Multiple-input multiple-output forecasting
- Rolling-origin evaluation

### 7.7 Modified Neural Network Experiment

An additional neural network experiment explored alternative hidden-unit sizing and Box-Cox transformation.

The purpose was to investigate whether changes to neural network configuration and data transformation could influence forecasting behaviour.

This was an experimental NNAR configuration rather than a separately validated deep learning architecture.

## 8. Experimental Design

The original research included two principal FTSE datasets.

| Dataset | Designated Test Observations |
|---|---:|
| Full historical dataset | 1,000 |
| COVID-era dataset | 200 |

The earlier observations were designated as training data, while the later observations were designated for testing.

Additional forecasting horizons and rolling-origin experiments were explored within individual model implementations.

The original evaluation procedures were not identical across every model, which is acknowledged as a methodological limitation.

## 9. Evaluation Metrics

Three principal error metrics were used to examine model performance.

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| MAPE | Mean Absolute Percentage Error |

Lower error values generally indicate closer agreement between estimated and observed values within the corresponding evaluation procedure.

## 10. Experimental Results

The following tables reproduce the numerical results recorded in the original project output files, rounded to two decimal places.

### Historical Dataset: 2009–2022

| Model | MAPE (%) | RMSE | MAE |
|---|---:|---:|---:|
| ARIMA | 6.34 | 567.11 | 409.38 |
| Naïve | 7.53 | 690.56 | 477.16 |
| Holt-Winters | 26.57 | 2091.76 | 1804.97 |
| Neural Network | 7.76 | 602.59 | 532.16 |
| Prophet | 3.30 | 277.78 | 206.57 |
| KNN | 13.10 | 1002.08 | 875.86 |

Source: [testmetrix.csv](testmetrix.csv)

### COVID-Era Dataset: 2019–2022

| Model | MAPE (%) | RMSE | MAE |
|---|---:|---:|---:|
| ARIMA | 4.07 | 349.54 | 303.06 |
| Naïve | 2.53 | 219.05 | 182.73 |
| Holt-Winters | 3.36 | 296.96 | 243.56 |
| Neural Network | 2.85 | 262.59 | 212.52 |
| Prophet | 1.97 | 177.49 | 130.79 |
| KNN | 8.89 | 711.44 | 642.94 |

Source: [covtestmetrix.csv](covtestmetrix.csv)

### Interpretation of Results

Prophet recorded the lowest numerical error values in both sets of saved experimental results.

The relative performance of other models varied between the two datasets. For example, Holt-Winters recorded substantially different error values across the historical and COVID-era experiments.

The results also illustrate the importance of including simple baseline models when investigating more complex predictive techniques.

However, differences in training procedures, forecasting horizons and evaluation methods prevent these results from establishing a definitive ranking of out-of-sample forecasting performance.

The findings should therefore be interpreted as exploratory research observations requiring further controlled validation.

## 11. Technologies and Tools

### Programming and Research Environment

- R
- R Markdown
- Jupyter Notebook

### Statistical Analysis and Machine Learning

- forecast
- prophet
- tseries
- tsfknn
- neuralnet
- Metrics
- FitAR
- MASS
- DescTools

### Financial Data Analysis

- quantmod
- tidyquant
- TTR
- xts
- zoo

### Data Processing and Visualisation

- tidyverse
- readr
- ggplot2
- highcharter
- reshape2
- htmlwidgets

## 12. Repository Contents

| File | Description |
|---|---|
| [21071541.Rmd](21071541.Rmd) | Principal R Markdown research implementation |
| [graph.Rmd](graph.Rmd) | Additional graphical analysis |
| [csct-master-2107151.ipynb](csct-master-2107151.ipynb) | Supporting research notebook |
| [final.csv](final.csv) | Archived project dataset |
| [postcovid.csv](postcovid.csv) | Archived COVID-era project dataset |
| [metrix.csv](metrix.csv) | Historical model evaluation output |
| [testmetrix.csv](testmetrix.csv) | Historical forecasting error results |
| [covmetrix.csv](covmetrix.csv) | COVID-era model evaluation output |
| [covtestmetrix.csv](covtestmetrix.csv) | COVID-era forecasting error results |
| [org.html](org.html) | Interactive financial visualisation |
| [org1.html](org1.html) | Comparative market visualisation |
| [org.pdf](org.pdf) | Archived PDF output |
| [21071541_project_proposal.pdf](21071541_project_proposal.pdf) | Original research proposal |
| [csct-master-project-21071541.docx](csct-master-project-21071541.docx) | MSc research dissertation |
| [Stock_market_forecast_using_time-series_Analysis.pptx](Stock_market_forecast_using_time-series_Analysis.pptx) | Research presentation |

## 13. Research Visualisations

The project includes graphical analysis of historical market behaviour, statistical time series properties and forecasting outputs.

Visualisations include:

- Historical FTSE price movements
- Comparative FTSE and CAC market behaviour
- COVID-era market fluctuations
- Candlestick charts and moving averages
- Time series decomposition
- Autocorrelation plots
- Actual versus estimated market values
- Forecasting intervals
- Model residuals
- Forecasting error comparisons

Interactive visualisations are available in the archived HTML files within this repository.

## 14. Running the Project

### Prerequisites

- R
- RStudio or another compatible R development environment
- Internet access for retrieving historical financial data
- Required R libraries

### Execution

1. Clone or download this repository.
2. Open the project directory in RStudio.
3. Open `21071541.Rmd`.
4. Review and install the required R packages.
5. Execute the R Markdown code sections sequentially.
6. Examine the generated statistical analysis, visualisations and forecasting outputs.

### Reproducibility Note

This repository preserves the original academic research implementation developed in 2023.

Some package versions, external data sources and dependencies may have changed since the original implementation.

The code may require dependency updates, variable corrections and adjustments to the evaluation procedures before it can be executed successfully in a modern R environment.

The archived CSV results are retained for historical reference.

## 15. Research Limitations

The research acknowledges several limitations and opportunities for methodological improvement.

- Financial markets are influenced by unpredictable external events.
- Historical patterns do not guarantee future market behaviour.
- The principal forecasting experiments focus on a single market index.
- Certain forecasting implementations use different evaluation procedures.
- The original Prophet and naïve implementations require stricter separation of training and testing observations.
- Forecasting horizons should be standardised for more reliable model comparisons.
- Some experimental neural network configurations require further validation.
- Macroeconomic indicators, news sentiment and other external variables were not systematically incorporated into the principal forecasting models.
- The study does not establish trading profitability or investment suitability.

These limitations provide a foundation for future research and methodological improvements.

## 16. Future Research and Development

Potential extensions of this research include:

### Extended Historical Analysis

Expand the historical financial dataset beyond 2022 to investigate subsequent market behaviour and evaluate the original findings against previously unseen observations.

### Improved Model Validation

- Strict chronological training and testing separation
- Walk-forward validation
- Standardised forecasting horizons
- Consistent model evaluation
- Hyperparameter optimisation
- Reproducible experimental environments

### Adaptive Time Series Forecasting

Investigate whether forecasting models can be selected or adjusted dynamically in response to changing temporal patterns, volatility and prediction errors.

### Behavioural Pattern Recognition

Explore the broader applicability of time series analysis to non-financial domains involving historical behaviour, personalised baselines, pattern deviations and anomaly detection.

These are proposed research directions and are not presented as completed or validated capabilities of the original 2023 project.

## 17. Skills Demonstrated

This project demonstrates practical experience in:

- Applied data science research
- Financial data analytics
- Statistical modelling
- Time series forecasting
- Machine learning implementation
- Neural network experimentation
- Exploratory data analysis
- Data preprocessing and transformation
- Predictive model evaluation
- Statistical hypothesis testing
- Data visualisation
- R programming
- Technical research documentation
- Analytical problem-solving

## 18. Academic Context

This project was undertaken as part of my MSc Data Science studies at the University of the West of England, Bristol, United Kingdom, in 2023.

The repository serves as an archive of my academic research and provides a foundation for continued exploration of predictive modelling, adaptive time series analysis and applied artificial intelligence.

## 19. Author

**Nidhi Shukla**

MSc Data Science | Applied Data Science and Predictive Modelling

Research interests:

- Artificial intelligence
- Machine learning
- Time series analysis
- Predictive analytics
- Behavioural pattern recognition
- Adaptive predictive systems
- Applied statistical modelling

**Professional Profiles**

- [GitHub](https://github.com/datascienceuwe)
- [LinkedIn](https://www.linkedin.com/in/nidhi-shukla-datascientist)
- [Medium](https://medium.com/@nidhishukla2023)

## 20. Acknowledgements

This research was developed within the academic framework of the MSc Data Science programme at the University of the West of England.

Acknowledgement is extended to the academic resources, open-source R community, statistical software developers and publicly accessible financial data providers that supported this research.

## 21. Data Usage and Disclaimer

This repository is intended for academic, educational and research purposes.

Historical financial data remains subject to the applicable terms and conditions of its original providers.

The forecasting outputs are experimental and should not be interpreted as financial advice, investment recommendations or guarantees of future market performance.

---

**Original Research:** 2023  
**Project Status:** Academic research archive  
**Future Direction:** Extended validation and adaptive time series research
