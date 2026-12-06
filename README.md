# smart-city-energy-prediction
Building electricity consumption prediction using machine learning (Linear Regression, Decision Tree, Random Forest) on the Building Data Genome Project 2 (BDG2) dataset with weather, building metadata, and temporal features machine-learning, energy-prediction, smart-city, time-series, scikit-learn, bdg2, python

Overview

This project predicts the hourly electricity consumption (kWh) of buildings from time features, weather conditions and building characteristics, and compares three regression models: Linear Regression, Decision Tree and Random Forest.

The original proposal planned to use a small Kaggle smart-city sensor dataset. Those files covered only about 25 minutes of data (12 usable joined rows), which is too small for modeling, so the project uses the larger Building Data Genome Project 2 (BDG2) dataset with the same goal.

Dataset
Source: Building Data Genome Project 2 (Miller et al., Scientific Data, 2020)
Files used: electricity_cleaned.csv, weather.csv, metadata.csv
Subset analyzed: 30 buildings, 100,000 randomly sampled building-hours (seed 42)
The data files are not included in this repo because of their size (they are stored with Git LFS).
Repository contents
File	Description
Smart_City_Energy_Prediction.ipynb	Full analysis notebook (data loading, cleaning, EDA, models, evaluation)
model_results.csv	Test-set metrics for each model
experiment_summary.md	Summary of the experiment settings and results
figures/	Charts: hourly pattern, monthly pattern, RMSE comparison, actual vs predicted
Final_Project_Report.pdf	Final project report
How to run
Open Smart_City_Energy_Prediction.ipynb in Google Colab.
Run all cells from top to bottom. The notebook installs the required packages, installs Git LFS, clones the BDG2 repository and downloads the real data files with git lfs pull.
Outputs (model_results.csv, experiment_summary.md, figures) are saved at the end.

Libraries: pandas, numpy, scikit-learn, matplotlib, seaborn

Method
Load electricity, weather and metadata files; reshape electricity to one row per building-hour.
Remove missing and negative readings; join metadata (by building) and weather (by site and time).
Build features: hour, day, month, day of week, weekend flag, floor area, year built, weather, site, usage type.
Sample 100,000 rows from 30 buildings and split chronologically: earlier 80% train, later 20% test.
Train Linear Regression, Decision Tree and Random Forest in scikit-learn pipelines (imputation, scaling and encoding fitted on training data only).
Evaluate with MAE, MSE, RMSE and R².
Results (test set, 20,000 rows)
Model	MAE (kWh)	MSE	RMSE (kWh)	R²
Random Forest	14.19	702.8	26.51	0.950
Decision Tree	15.13	761.7	27.60	0.945
Linear Regression	59.77	6017.1	77.57	0.569
Limitations
Training and test data come from the same 30 buildings, so the results do not show how the models perform on unseen buildings.
Only a subset of BDG2 (30 of 1,572 buildings) was used.
Single train/test split, no hyperparameter tuning or cross-validation.
Future work

Evaluate on unseen buildings, tune models, add gradient boosting and lag features, and analyze errors by building type.
