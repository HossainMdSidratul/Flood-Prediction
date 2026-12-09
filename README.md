# Flood-Prediction
Flood Prediction in Bangladesh
Machine-learning notebooks for detecting floods from monthly weather data in Bangladesh, building on the FloodWatch paper (Shakib et al.).

Data
FloodPrediction.csv: monthly weather records from 33 stations, 1948 to 2013. Each row has temperature, rainfall, humidity, wind speed, cloud coverage, sunshine, station location and a Flood? label. A blank Flood? is treated as no flood.

Notebooks
Notebook	What it does
FloodPrediction_EDA_simple.ipynb	Exploratory data analysis: data quality, a check of the labels, feature distributions, correlations and lag effects, ending with a table of findings and the modelling decisions they lead to.
Flood_SameMonth_with_FT.ipynb	Same-month flood detection using only that month's weather, location and month. Compares up to 13 models, including an FT-Transformer, on three splits (year-grouped 5-fold as the main result, random 80:20, and station-grouped 5-fold), then tests feature combinations and feature importance.
Running
Keep FloodPrediction.csv in the same folder as the notebooks, then open them in Jupyter, Colab or Kaggle.

Main packages: numpy, pandas, matplotlib, seaborn, scikit-learn, joblib. PyTorch and SHAP are optional: models whose library is missing are skipped, and the FT-Transformer falls back to a NumPy version if PyTorch is not installed.
