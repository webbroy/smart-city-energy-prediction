# Smart City Energy Consumption Prediction Using Machine Learning

**Course:** CS 746 PDS, Wichita State University
**Author:** Rakesh Ramavadh Yadav (c682u699)
**Instructor:** Dr. Shruti Kshirsagar

## Overview
This project predicts the **hourly electricity consumption (kWh) of buildings** from time features, weather
conditions and building characteristics, and compares three regression models: Linear Regression,
Decision Tree and Random Forest.

The original proposal planned to use a small Kaggle smart-city sensor dataset. Those files covered only
about 25 minutes of data (12 usable joined rows), which is too small for modeling, so the project uses the
larger **Building Data Genome Project 2 (BDG2)** dataset with the same goal.

## Dataset
- **Source:** [Building Data Genome Project 2](https://github.com/buds-lab/building-data-genome-project-2)
  (Miller et al., *Scientific Data*, 2020)
- **Files used:** `electricity_cleaned.csv`, `weather.csv`, `metadata.csv`
- **Subset analyzed:** 30 buildings, 100,000 randomly sampled building-hours (seed 42)
- The data files are **not included** in this repo because of their size (they are stored with Git LFS).

## Repository contents
| File | Description |
|---|---|
| `Smart_City_Energy_Prediction.ipynb` | Full analysis notebook (data loading, cleaning, EDA, models, evaluation) |
| `model_results.csv` | Test-set metrics for each model |
| `experiment_summary.md` | Summary of the experiment settings and results |
| `figures/` | Charts: hourly pattern, monthly pattern, RMSE comparison, actual vs predicted |
| `Final_Project_Report.pdf` | Final project report |

## How to run
1. Open `Smart_City_Energy_Prediction.ipynb` in Google Colab.
2. Run all cells from top to bottom. The notebook installs the required packages, installs Git LFS,
   clones the BDG2 repository and downloads the real data files with `git lfs pull`.
3. Outputs (`model_results.csv`, `experiment_summary.md`, figures) are saved at the end.

**Libraries:** pandas, numpy, scikit-learn, matplotlib, seaborn

## Method
1. Load electricity, weather and metadata files; reshape electricity to one row per building-hour.
2. Remove missing and negative readings; join metadata (by building) and weather (by site and time).
3. Build features: hour, day, month, day of week, weekend flag, floor area, year built, weather, site, usage type.
4. Sample 100,000 rows from 30 buildings and split **chronologically**: earlier 80% train, later 20% test.
5. Train Linear Regression, Decision Tree and Random Forest in scikit-learn pipelines
   (imputation, scaling and encoding fitted on training data only).
6. Evaluate with MAE, MSE, RMSE and R².

## Results (test set, 20,000 rows)
| Model | MAE (kWh) | MSE | RMSE (kWh) | R² |
|---|---|---|---|---|
| **Random Forest** | **14.19** | 702.8 | **26.51** | **0.950** |
| Decision Tree | 15.13 | 761.7 | 27.60 | 0.945 |
| Linear Regression | 59.77 | 6017.1 | 77.57 | 0.569 |

## Limitations
- Training and test data come from the **same 30 buildings**, so the results do not show how the models
  perform on unseen buildings.
- Only a subset of BDG2 (30 of 1,572 buildings) was used.
- Single train/test split, no hyperparameter tuning or cross-validation.

## Future work
Evaluate on unseen buildings, tune models, add gradient boosting and lag features, and analyze errors by building type.

## Reference
C. Miller et al., "The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III
competition," *Scientific Data*, vol. 7, Art. no. 368, 2020.
