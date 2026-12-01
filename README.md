# 🇮🇳 Indian Consumer Price Index (CPI) Analysis and Prediction

## 📌 Project Overview

The Consumer Price Index (CPI) is an important economic indicator used to measure changes in the prices of goods and services consumed by households over time.

This project focuses on analysing monthly Indian Consumer Price Index data and predicting CPI index values using regression techniques. It explores consumer price trends, category-wise variations, inflation patterns and future CPI estimates.

## 🎯 Project Objectives

- Analyse monthly Indian CPI data and identify consumer price trends.
- Perform data cleaning and preprocessing.
- Explore CPI variations across different consumer categories and items.
- Identify relationships between CPI index values and inflation rates.
- Build and compare different regression models.
- Evaluate model performance using appropriate metrics.
- Forecast CPI values for October, November and December 2026.

## 📂 Dataset Description

The dataset contains monthly CPI observations from January 2025 to September 2026.

| Dataset Information | Details |
|---|---|
| Total Records | 7,518 |
| Total Features | 10 |
| Consumer Categories | 12 |
| Unique Consumer Items | 358 |
| Time Period | January 2025 – September 2026 |
| Target Variable | `index_value` |

### Features

| Feature | Description |
|---|---|
| `category` | Main consumer category |
| `sub_group` | Consumer sub-group |
| `class` | Consumer class |
| `sub_class` | Consumer sub-class |
| `item` | Individual consumer item |
| `code` | Unique item code |
| `year` | Observation year |
| `month` | Observation month |
| `index_value` | CPI index value |
| `inflation_rate` | Inflation rate |

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## 🔍 Project Workflow

### 1. Data Loading and Understanding
- Loaded the dataset using Pandas.
- Examined dataset dimensions, data types and statistical summaries.
- Identified categorical and numerical features.

### 2. Data Cleaning and Preprocessing
- Checked missing values and duplicate records.
- Examined negative inflation values.
- Detected outliers using the IQR method.
- Investigated extreme CPI and inflation observations.
- Checked monthly data consistency.

Missing inflation values were retained where the corresponding previous-year CPI observations required for calculating year-on-year inflation were unavailable. Valid CPI records were preserved.

Outliers were also retained because they could represent genuine economic fluctuations.

### 3. Exploratory Data Analysis (EDA)

Visualisations explored CPI patterns and relationships, including:

- Monthly CPI trends
- Category-wise CPI trends
- Category distribution
- Year-wise category distribution
- CPI index distributions
- Item-wise CPI distribution
- Average CPI by category
- Monthly and yearly CPI patterns
- CPI index versus inflation rate
- Correlation between numerical variables

### 4. Feature Engineering

Created additional features to support prediction:

- `time_index` – Represents the chronological position of each month.
- `lag_1` – Previous month's CPI value.
- `lag_3` – CPI value from three months earlier.

One-Hot Encoding was applied to the item feature.

### 5. Model Building

The following regression techniques were implemented and compared:

1. Linear Regression
2. Lasso Regression
3. Ridge Regression
4. Elastic Net Regression

A baseline prediction approach using the previous month's CPI was also evaluated.

### 6. Model Evaluation

Models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

Additional visualisations included actual versus predicted values and residual analysis.

### 7. Hyperparameter Tuning

Two hyperparameter optimisation techniques were applied to Lasso Regression:

- GridSearchCV
- RandomizedSearchCV

TimeSeriesSplit was used for time-based cross-validation.

### 8. Future CPI Prediction

The trained Lasso Regression model was used to forecast CPI index values for all 358 consumer items for:

- October 2026
- November 2026
- December 2026

## 📊 Model Performance

The following results were obtained on the 2026 test data:

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 1.4671 | 3.9173 | 0.9256 |
| Lasso Regression | 1.4575 | 3.3789 | 0.9446 |
| Ridge Regression | 1.4691 | 3.9201 | 0.9255 |
| Elastic Net | 1.7976 | 4.0674 | 0.9197 |

### Hyperparameter Tuning Results

RandomizedSearchCV identified an alpha value of approximately 0.3908 for Lasso Regression.

| Lasso Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Original Lasso | 1.4575 | 3.3789 | 0.9446 |
| GridSearchCV Lasso | 1.7596 | 3.9277 | 0.9252 |
| RandomizedSearchCV Lasso | 1.2852 | 3.4613 | 0.9419 |

RandomizedSearchCV achieved the lowest MAE among the three Lasso models, while Original Lasso achieved the lowest RMSE and highest R² score.

## 💡 Key Insights

- Food and Beverages account for the largest proportion of dataset records.
- CPI values vary across consumer categories.
- Most CPI observations are concentrated around the 100–110 range.
- Food and Beverages show relatively wider CPI variations.
- CPI index and inflation rate have a positive correlation of approximately 0.72.
- The baseline model indicates that the previous month's CPI is a useful predictor of the current month's CPI.
- Lasso Regression performed better than the other three regression algorithms according to RMSE and R².
- RandomizedSearchCV improved the MAE of the original Lasso model.

## 📁 Repository Structure

```text
CPI-Inflation-Prediction/
│
├── CPI_LR.ipynb
├── inflation_cpi(1).csv
└── README.md
```

## 🚀 How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/your-username/CPI-Inflation-Prediction.git
```

2. Navigate to the project directory:

```bash
cd CPI-Inflation-Prediction
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
```

4. Start Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `CPI_LR.ipynb` and execute the notebook cells.

**Note:** Update the dataset path in the notebook to match your local project directory. For example:

```python
df = pd.read_csv("inflation_cpi(1).csv")
```

## 📌 Conclusion

This project demonstrates how data analysis and regression techniques can be used to study consumer price movements and predict CPI index values.

Through exploratory data analysis, feature engineering, regression modelling and hyperparameter tuning, the project provides insights into consumer price variations and evaluates different approaches for CPI prediction.

It also highlights the importance of time-based validation and comparing model performance using multiple evaluation metrics.

---

## 👩‍💻 Author

**Arya Ganesh Sawant**

BSc Information Technology | Data Science & Analytics

**Project:** Indian Consumer Price Index (CPI) Analysis and Prediction

---
