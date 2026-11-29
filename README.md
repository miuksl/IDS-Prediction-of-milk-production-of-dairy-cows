# Prediction of milk production of dairy cows

**Team members:** Oliver Toome, Kristofer-Robin Tiits, Mio Cristopher Vahtra

**Motivation:** The motivation behind this project is to improve dairy farm management and cow health monitoring. Accurate predictions of milk production allow farmers to make better management decisions, set clear performance targets, and perform genetic benchmarking. Additionally, it enables effective herd performance monitoring, such as estimating mineral excretion, which is crucial for sustainable dairy farming.

**Goal:** The main goal of this project is to build an accurate machine learning model to predict milk, fat, and protein yields. Specifically, the project aims to make these predictions at two key stages: before the lactation period starts (day-0 prediction) and during ongoing lactations (day-n prediction). This is achieved by utilizing historical data, genetic information (EBV), and test-day records.


## Dataset

The dataset contains 381,119 lactation records from 459 Estonian dairy herds, covering the years 2021–2025.

The data includes information about cows, previous lactations, herd performance, and estimated breeding values (EBV).

The dataset is divided chronologically:

- **Training data (2021–2023):** 238,236 records
- **Validation data (2024):** 79,310 records
- **Test data (2025):** 63,573 records

The main target variable is `target_milk_305_kg`, which represents the total milk yield over 305 days.

## Project Files

| File | Description |
|---|---|
| `IDS2026_HW07.ipynb` | Initial data exploration and data quality checks |
| `IDS2026_HW10.ipynb` | Data preparation, machine learning models, evaluation, and visualizations |
| `columns.csv` | Description of the dataset variables |
| `train.parquet` | Data from 2021–2024 |
| `test.parquet` | Data from 2025 |
| `README.md` | Project description and instructions |

The original research data should not be shared publicly without permission from the data provider.

## Methods

We started by exploring the data, checking missing values, and identifying unusual values.

We prepared the data for machine learning and compared several regression models:

- Baseline model
- Linear Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- HistGradientBoosting

We evaluated the models using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R².

HistGradientBoosting achieved the best overall results on the 2024 validation data, with an MAE of approximately 1,275 kg.

## How to Reproduce the Analysis

1. Download or clone this GitHub repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:

   `pip install pandas numpy matplotlib scikit-learn pyarrow jupyter`

4. Obtain the dataset from the data provider.
5. Place `train.parquet` and `test.parquet` in the same folder as the notebooks.
6. Open `IDS2026_HW10.ipynb` in Jupyter Notebook.
7. Run all cells in order to reproduce the data preparation, model training, evaluation, and visualizations.

## Current Status

We have completed:

- Initial data exploration
- Data preparation
- Training and comparison of multiple machine learning models
- Initial model evaluation
- Data visualizations

The remaining work includes final evaluation, preparing the project poster, and documenting the main findings.

## Future Work

In the future, we would like to:

- Improve the accuracy of milk production predictions.
- Predict fat and protein yields.
- Develop day-n predictions using test-day records.
- Explore how the model could support real dairy farm management.
