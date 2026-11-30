# Time Series Analysis and Forecasting Using Python Notebooks

Notebooks and datasets for the Udemy course Time Series Analysis and Forecasting Using Python: https://www.udemy.com/course/time-series-analysisandforecastingusingpython/

Repository: https://github.com/jsathish1990/time-series-analysis-and-forecasting-using-python

All the analysis in the Jupyter notebooks in this repository is from the references listed below and in the References section of each notebook.

The notebooks were vetted with Claude Code.

## Notebooks

| Section | Segment | Notebook |
|---|---|---|
| 1 - Time Series Data - Fundamentals | 1: Time Series Data Fundamentals: reading and importing time series data (SQL database, long and wide form, Darts, GluonTS), Exponential Smoothing | `Time_Series_Data_Segment_1.ipynb` |
| 2 - Structure of Time Series - Trend, Seasonality and Change Points | 6: Decomposition of time series into trend, seasonality effects and the effect of change points (change point detection with ruptures) | `Trend_Seasonality_change_points_segment_6.ipynb` |
| 2 - Structure of Time Series - Trend, Seasonality and Change Points | 8: Time series forecasting using Neural Prophet, excluding the effect of change points | `Segment_8_Detailed_Example_Neural_Prophet_Excluding_Effect_of_change_points.ipynb` |
| 2 - Structure of Time Series - Trend, Seasonality and Change Points | 9: Time series forecasting using Neural Prophet, including change points | `Segment_9_Detailed_Example_Neural_Prophet_including_Change_points.ipynb` |
| 2 - Structure of Time Series - Trend, Seasonality and Change Points | 10: Time series forecasting using Neural Prophet, auto-regressive component (AR-Net) and covariates | `Segment_10_Detailed_Example_Neural_Prophet_auto_regressive_component.ipynb` |
| 2 - Structure of Time Series - Trend, Seasonality and Change Points | Time series forecasting using Neural Prophet, lagged and future regressors | `Neural_Prophet_future_regressors.ipynb` |
| 3 - Autoregressive Integrated Moving Average | Exploratory data analysis with time series data (interactive visualization with Plotly), detecting stationarity effects (ADF test), auto-correlation (ACF and PACF plots) | `ARIMA_EDA.ipynb` |
| 3 - Autoregressive Integrated Moving Average | Univariate time series forecasting - ARIMA (auto_arima, seasonal ARIMA) | `ARIMA_Univariate_segment.ipynb` |
| 4 - Time Series Forecasting using Supervised Machine Learning | Tree based time series forecasting - LightGBM | `Tree_based_forecasting.ipynb` |
| 5 - Fundamentals of Conformal Predictions in Time Series Forecasting | Fundamentals of conformal predictions in time series forecasting (Random Forest, EnbPI) | `Conformal_Predictions.ipynb` |

## Datasets and documents

* `Walmart.csv` (Section 1 - Time_Series_Data_Segment_1). Walmart weekly sales by store, from the Kaggle Walmart Dataset: https://www.kaggle.com/datasets/yasserh/walmart-dataset
* `long_form.csv` (Section 1 - Time_Series_Data_Segment_1). COVID-19 cases by country, from Kaggle: https://www.kaggle.com/datasets/bolkonsky/covid19
* `Darts.csv` (Section 1 - Time_Series_Data_Segment_1). Air passengers dataset, from Kaggle: https://www.kaggle.com/datasets/rakannimer/air-passengers
* `FundData.db` (Section 1 - Time_Series_Data_Segment_1). Not included in this repository because of its size (261 MB, over GitHub's 100 MB file limit). Download it from the Kaggle Turkey Investment Funds dataset: https://www.kaggle.com/datasets/soraka/turkey-investment-funds-data?select=FundData.db
* `stationary.csv` (Section 3 - ARIMA_EDA). Daily weather data (temperature, dew, humidity and other columns). The notebook points to https://www.kaggle.com/vikramamin/datasets
* `ARIMA.csv` (Section 3 - ARIMA_EDA, ARIMA_Univariate_segment). Avocado prices and volumes, from Kaggle: https://www.kaggle.com/datasets/navleenbhatia/avocado-dataset
* `tree_based_forecast.csv` (Section 4 - Tree_based_forecasting). Hourly electricity consumption and weather for Homestead, US, from Kaggle: https://www.kaggle.com/datasets/unajtheb/homesteadus-electricity-consumption
* Bike sharing daily data (all Section 2 notebooks). Loaded from GitHub when the notebook runs: https://raw.githubusercontent.com/christophM/interpretable-ml-book/master/data/bike-sharing-daily.csv. Also listed in the notebooks: https://www.kaggle.com/datasets/contactprad/bike-share-daily-data
* Medium views data (Section 5 - Conformal_Predictions). Loaded from GitHub when the notebook runs: https://github.com/marcopeix/time-series-analysis/blob/master/data/medium_views_published_holidays.csv
* The notebooks do not state a license for these datasets. See each source for its terms.
* `How_to_run_the_notebooks.pdf`. Step-by-step instructions for running the notebooks in Google Colab.

## Running the notebooks

The notebooks were written for Google Colab. See [How_to_run_the_notebooks.pdf](How_to_run_the_notebooks.pdf) for the full steps. In short:

* Four notebooks read data from Google Drive (`/content/drive/MyDrive/...`). Upload these files to the top level of your Google Drive, or change the path to the file name and skip the `drive.mount(...)` cell:
  * `/content/drive/MyDrive/FundData.db`, `/content/drive/MyDrive/Walmart.csv`, `/content/drive/MyDrive/long_form.csv`, `/content/drive/MyDrive/Darts.csv` (Section 1)
  * `/content/drive/MyDrive/stationary.csv`, `/content/drive/MyDrive/ARIMA.csv` (Section 3)
  * `/content/drive/MyDrive/tree_based_forecast.csv` (Section 4)
* The Section 2 and Section 5 notebooks load their data from GitHub and do not need any files in Google Drive.
* No GPU is needed. A standard CPU runtime is enough for all notebooks.
* No API keys are needed.
* The notebooks install the libraries they need with `pip` in their first cells. If Colab asks to restart the session after an install cell, restart and run all again.

Updates in November 2026, so the notebooks run on current Colab (Python 3.12, PyTorch 2.6 or later):

* `Time_Series_Data_Segment_1.ipynb`: `TimeSeries.pd_dataframe(darts_df)` was replaced with `darts_df.to_dataframe()`, and the Walmart wide-format cell reloads `Walmart.csv` and parses the date column before the pivot.
* The four Neural Prophet notebooks set `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` in the install cell. Without it, `m.fit()` fails on PyTorch 2.6 or later with `Weights only load failed`.
* `Conformal_Predictions.ipynb` installs `mapie==0.9.2`. MAPIE 1.x removed `MapieTimeSeriesRegressor` and `regression_coverage_score`.

The outputs saved in the notebooks are from earlier runs and may not exactly match new runs.

## References

### Books and papers

* Hyndman, R. J., & Athanasopoulos, G. (2018). Forecasting: Principles and Practice. OTexts.
* Joseph, M. (2022). Modern Time Series Forecasting with Python: Explore industry-ready time series forecasting using modern machine learning and deep learning. Packt Publishing Ltd.
* Atwan, T. A. (2022). Time Series Analysis with Python Cookbook: Practical recipes for exploratory data analysis, data preparation, forecasting, and model evaluation. Packt.
* Hastie, T. J. (2017). Generalized additive models. Statistical Models in S. Routledge, 249–307.
* Triebe, O., et al. (2021). NeuralProphet: Explainable Forecasting at Scale. arXiv:2111.15397.
* Truong, C., Oudre, L., & Vayatis, N. (2020). Selective review of offline change point detection methods. Signal Processing, 167:107299.
* EnbPI paper: https://arxiv.org/pdf/2010.09107.pdf

### Section 1 - Time Series Data - Fundamentals

* Kaggle, Tech fund analysis: https://www.kaggle.com/code/soraka/tech-fund-analysis
* Time series data formats made easy: https://dataman-ai.medium.com/time-series-data-formats-made-easy-df4191531e3f
* AWS, What is a recurrent neural network: https://aws.amazon.com/what-is/recurrent-neural-network/
* Kaggle, Turkey investment funds data: https://www.kaggle.com/datasets/soraka/turkey-investment-funds-data?select=FundData.db
* Matplotlib, date concise formatter: https://matplotlib.org/stable/gallery/ticks/date_concise_formatter.html
* SQLAlchemy: https://www.sqlalchemy.org/
* Kaggle, Walmart dataset: https://www.kaggle.com/datasets/yasserh/walmart-dataset
* Kaggle, COVID-19 dataset: https://www.kaggle.com/datasets/bolkonsky/covid19
* Wikipedia, Choropleth map: https://en.wikipedia.org/wiki/Choropleth_map
* Unit8, Darts - time series made easy in Python: https://unit8.com/resources/darts-time-series-made-easy-in-python/
* Kaggle, Air passengers dataset: https://www.kaggle.com/datasets/rakannimer/air-passengers
* GluonTS documentation: https://ts.gluon.ai/stable/

### Section 2 - Structure of Time Series - Trend, Seasonality and Change Points

* Kaggle, Bike share daily data: https://www.kaggle.com/datasets/contactprad/bike-share-daily-data
* Bike sharing daily data (Interpretable Machine Learning book): https://raw.githubusercontent.com/christophM/interpretable-ml-book/master/data/bike-sharing-daily.csv
* NeuralProphet documentation, forecaster: https://neuralprophet.com/code/forecaster.html
* NeuralProphet I - trend, seasonality, holidays: https://dataman-ai.medium.com/neuralprophet-i-trend-seasonality-holidays-31df8ef30357
* NeuralProphet II - AR, lagged and future regressors: https://dataman-ai.medium.com/neuralprophet-ii-ar-lagged-and-future-regresors-934dfa57efa3
* Kaggle, Exploratory data analysis on bike sharing dataset: https://www.kaggle.com/code/marklvl/explanatory-data-analysis-on-bike-sharing-dataset
* Finding the change points in a time series: https://medium.com/dataman-in-ai/finding-the-change-points-in-a-time-series-95a308207012
* ruptures documentation, binary segmentation: https://centre-borelli.github.io/ruptures-docs/user-guide/detection/binseg/
* Kaggle, Change point detection: https://www.kaggle.com/code/yejining99/change-point-detection
* Towards Data Science, EDA in two lines of code using Sweetviz: https://towardsdatascience.com/powerful-eda-exploratory-data-analysis-in-just-two-lines-of-code-using-sweetviz-6c943d32f34

### Section 3 - Autoregressive Integrated Moving Average

* Automatic ARIMA: https://dataman-ai.medium.com/automatic-arima-21c362b311e3
* Kaggle, Avocado dataset: https://www.kaggle.com/datasets/navleenbhatia/avocado-dataset
* Kaggle, weather datasets: https://www.kaggle.com/vikramamin/datasets
* Hex, Stationarity in time series: https://hex.tech/blog/stationarity-in-time-series/
* Wikipedia, Augmented Dickey-Fuller test: https://en.wikipedia.org/wiki/Augmented_Dickey%E2%80%93Fuller_test
* statsmodels, adfuller: https://www.statsmodels.org/dev/generated/statsmodels.tsa.stattools.adfuller.html
* Time series handbook: https://phdinds-aim.github.io/time_series_handbook/
* Forecasting: Principles and Practice, non-seasonal ARIMA models: https://otexts.com/fpp2/non-seasonal-arima.html

### Section 4 - Time Series Forecasting using Supervised Machine Learning

* Kaggle, Homestead US electricity consumption: https://www.kaggle.com/datasets/unajtheb/homesteadus-electricity-consumption
* Feature engineering for tree-based time series models: https://dataman-ai.medium.com/feature-engineering-for-tree-based-time-series-models-ca920ea820de
* LightGBM documentation: https://lightgbm.readthedocs.io/en/stable/
* Wikipedia, LightGBM: https://en.wikipedia.org/wiki/LightGBM
* GeeksforGeeks, LightGBM (Light Gradient Boosting Machine): https://www.geeksforgeeks.org/lightgbm-light-gradient-boosting-machine/
* Practical Data Science, pandas shift to create lagged variables: https://practicaldatascience.co.uk/data-science/how-to-use-pandas-shift-to-create-lagged-variables

### Section 5 - Fundamentals of Conformal Predictions in Time Series Forecasting

* Towards Data Science, Time series forecasting with conformal prediction intervals: https://towardsdatascience.com/time-series-forecasting-with-conformal-prediction-intervals-scikit-learn-is-all-you-need-4b68143a027a
* EnbPI paper: https://arxiv.org/pdf/2010.09107.pdf
* Medium views dataset: https://github.com/marcopeix/time-series-analysis/blob/master/data/medium_views_published_holidays.csv
* MAPIE time series tutorial: https://mapie.readthedocs.io/en/latest/examples_regression/4-tutorials/plot_ts-tutorial.html
* MAPIE documentation: https://mapie.readthedocs.io/en/latest/
* Conformal predictions for time series probabilistic forecasting: https://medium.com/dataman-in-ai/conformal-predictions-for-time-series-probabilistic-forecasting-2a892377bd5c
* Towards Data Science, Conformal predictions in time series forecasting: https://towardsdatascience.com/conformal-predictions-in-time-series-forecasting-32d3243d7479
