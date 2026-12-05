# Prediction of milk production of dairy cows

**Project ID:** B3  
**Team members:** Oliver Toome, Kristofer-Robin Tiits, Mio Cristopher Vahtra

**Motivation:** The motivation behind this project is to improve dairy farm management and cow health monitoring. Accurate predictions of milk production allow farmers to make better feed and herd management decisions, set clear performance targets, and perform genetic benchmarking. Additionally, it supports sustainable dairy farming by helping monitor herd performance.

**Goal:** The main goal of this project is to build a machine learning model to predict a dairy cow's 305-day milk yield (`target_milk_305_kg`) on the day she calves (day-0 prediction), using cow descriptors, previous lactation records, herd-level statistics, and estimated breeding values (EBV).


## Dataset

The dataset is provided by Eesti Põllumajandusloomade Jõudluskontrolli AS (EPJ) and contains 381,119 lactation records from 459 Estonian dairy herds, covering the years 2021–2025.

The data includes information about cows (age, breed, parity, calving time), previous lactations, herd performance, and estimated breeding values (EBV).

The dataset is divided chronologically so that models are always trained on past years and evaluated on future calvings:

- **Training data (2021–2023):** 238,236 records
- **Validation data (2024):** 79,310 records
- **Test data (2025):** 63,573 records

The main target variable is `target_milk_305_kg`, which represents the total milk yield over 305 days.

## Project Files

| File | Description |
|---|---|
| `IDS2026_HW07.ipynb` | Initial data exploration and data quality checks |
| `IDS2026_HW10.ipynb` | Data preparation, machine learning models, 2025 test evaluation, and visualizations |
| `columns.csv` | Description of the dataset variables |
| `requirements.txt` | Required Python packages for reproducing the analysis |
| `.gitignore` | Excludes raw datasets and temporary files from version control |
| `README.md` | Project description and reproduction instructions |
| `train.parquet` | Data from 2021–2024 (not included in repository; obtain from EPJ) |
| `test.parquet` | Data from 2025 (not included in repository; obtain from EPJ) |

The original research data is not included in this repository and should not be shared publicly without permission from the data provider (EPJ).

## Methods

We started by exploring the data, checking missing values, and identifying biological outliers. During data preparation, we kept structural missing values as `NaN` (such as missing previous lactations for first-lactation cows), replaced impossible zeros and extreme age or calving interval values with `NaN`, grouped rare breeds into `OTHER`, excluded identifiers and other target variables (`target_fat_305_kg`, `target_protein_305_kg`) to prevent leakage, and created five engineered features (`prev_fat_pct`, `prev_protein_pct`, `prev_milk_vs_herd`, `month_sin`, `month_cos`).

We compared six regression approaches on the 2024 validation set:

- Baseline model (previous 305-day yield, falling back to herd average for first-lactation cows)
- K-Nearest Neighbors (KNN, trained on a 30,000-row sample)
- Decision Tree
- Linear Regression
- Random Forest
- HistGradientBoosting

We evaluated the models using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R², reporting errors both overall and separately for first-lactation (`parity = 1`) and later-lactation (`parity >= 2`) cows.

HistGradientBoosting achieved the best performance on the 2024 validation set (MAE 1,274.9 kg, RMSE 1,690.4 kg, R² 0.617) and handles structural missing values and categorical features natively.

On the held-out 2025 test set (63,573 lactations), HistGradientBoosting reduced MAE by 30.2% compared with the baseline:

- **Overall (2025 test):** MAE 1,252.3 kg vs. 1,794.7 kg baseline (RMSE 1,664.3 kg, R² 0.622)
- **First-lactation cows (Parity 1):** MAE 1,215.2 kg vs. 1,674.6 kg baseline (−27.4%)
- **Later-lactation cows (Parity 2+):** MAE 1,271.4 kg vs. 1,856.4 kg baseline (−31.5%)

## How to Reproduce the Analysis

1. Download or clone this GitHub repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:

   `pip install -r requirements.txt`

4. Obtain the dataset from the data provider (EPJ).
5. Place `train.parquet` and `test.parquet` in the same folder as the notebooks.
6. Open `IDS2026_HW10.ipynb` in Jupyter Notebook (and optionally `IDS2026_HW07.ipynb` for exploratory analysis).
7. Run all cells in order to reproduce the data preparation, model training, evaluation, and visualizations.

## Current Status

We have completed:

- Initial data exploration and data quality checks
- Data preparation and feature engineering
- Training and comparison of multiple machine learning models on 2024 validation data
- Final evaluation on the held-out 2025 test set
- Visualizations, project poster, and repository documentation

## Future Work

In the future, we would like to:

- Update the model regularly to account for rising milk yields over time.
- Predict 305-day fat and protein yields alongside milk yield.
- Develop day-n predictions that update forecasts during lactation using test-day records.
- Explore how the model can best support decision-making on real dairy farms.
