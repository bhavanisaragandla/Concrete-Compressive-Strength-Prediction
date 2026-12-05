# 🏗️ Concrete Compressive Strength Prediction using Machine Learning

A supervised machine-learning regression project that predicts **concrete compressive strength** from mix ingredients and curing age. Eight regression algorithms are compared using a held-out test set and 5-fold cross-validation. **HistGradientBoosting** is the best model.

---

## 📌 Project Overview

Concrete compressive strength is a key measure of concrete performance in construction. It depends on the proportions of the ingredients and the curing age. This project builds and compares regression models to estimate strength from eight input features.

## 🎯 Objectives

- Understand the dataset and check data quality (missing values, duplicates)
- Perform exploratory data analysis (EDA) and correlation analysis
- Train and compare multiple regression algorithms
- Evaluate models using **MAE, RMSE and R²**
- Select the best model using cross-validation
- Predict strength for a sample concrete mix

---

## 📊 Dataset

| Property | Value |
|---|---|
| Original rows | 1,030 |
| Duplicate rows removed | 25 |
| Rows after cleaning | 1,005 |
| Missing values | 0 |
| Input features | 8 |
| Target | `strength` |

**Features:** `cement`, `slag`, `ash`, `water`, `superplastic`, `coarseagg`, `fineagg`, `age`

**Target:** `strength` (compressive strength)

---

## 🔍 Exploratory Data Analysis

- Checked distributions of all features and the target
- Plotted a correlation heatmap and feature-vs-strength scatter plots

**Correlation with strength:**

| Feature | Correlation |
|---|---|
| cement | 0.488 |
| superplastic | 0.344 |
| age | 0.337 |
| water | -0.270 |
| fineagg | -0.186 |
| coarseagg | -0.145 |
| slag | 0.103 |
| ash | -0.081 |

> Cement has the strongest positive linear correlation with strength. Water has a negative correlation.

---

## ⚙️ Methodology

1. Load data and inspect it
2. Remove duplicate records
3. EDA and correlation analysis
4. Train/test split: **80% train (804 rows) / 20% test (201 rows)**, `random_state=47`
5. Build sklearn `Pipeline`s (median imputer, plus `StandardScaler` for linear models and SVR)
6. Evaluate on the test set
7. Run 5-fold cross-validation (`KFold`, shuffle, `random_state=37`)
8. Select the best model by lowest mean CV RMSE
9. Plot diagnostics (actual vs predicted, residuals) and feature importance

## 🤖 Models Compared

1. Dummy Regressor (baseline)
2. Linear Regression
3. Ridge Regression (alpha = 1.0)
4. Random Forest (300 trees)
5. Extra Trees (300 trees)
6. Gradient Boosting
7. HistGradientBoosting
8. Support Vector Regression (RBF kernel, C=30, epsilon=0.1)

---

## 🏆 Results

### Test-Set Performance (sorted by RMSE)

| Model | MAE | RMSE | R² |
|---|---|---|---|
| **HistGradientBoosting** | **2.8125** | **4.0153** | **0.9385** |
| Extra Trees | 2.7628 | 4.5656 | 0.9205 |
| Random Forest | 3.2653 | 4.6647 | 0.9170 |
| Gradient Boosting | 3.7110 | 4.9092 | 0.9081 |
| SVR (RBF) | 4.3726 | 6.0753 | 0.8592 |
| Ridge Regression | 7.8297 | 9.6042 | 0.6482 |
| Linear Regression | 7.8238 | 9.6053 | 0.6481 |
| Dummy Baseline | 13.2597 | 16.3943 | -0.0252 |

### 5-Fold Cross-Validation (on training data)

| Model | CV MAE (mean) | CV MAE (std) | CV RMSE (mean) | CV R² (mean) |
|---|---|---|---|---|
| **HistGradientBoosting** | **3.4451** | 0.3126 | **5.0798** | **0.9018** |
| Extra Trees | 3.5235 | 0.3481 | 5.2900 | 0.8931 |
| Gradient Boosting | 3.9830 | 0.2885 | 5.3980 | 0.8891 |
| Random Forest | 3.8986 | 0.1809 | 5.4392 | 0.8869 |
| SVR (RBF) | 4.7143 | 0.3612 | 6.5804 | 0.8345 |
| Ridge Regression | 8.3307 | 0.4299 | 10.5508 | 0.5751 |
| Linear Regression | 8.3242 | 0.4348 | 10.5521 | 0.5750 |
| Dummy Baseline | 13.1758 | 0.7455 | 16.2500 | -0.0062 |

### ✅ Best Model: HistGradientBoosting

Selected for the lowest mean CV RMSE (5.0798). Final held-out test metrics:

| Metric | Value |
|---|---|
| MAE | 2.813 |
| RMSE | 4.015 |
| R² | 0.939 |

The model explains about **93.9%** of the variance in compressive strength on unseen test data.

---

## 📈 Feature Importance (Random Forest)

| Feature | Importance |
|---|---|
| age | 0.3409 |
| cement | 0.3132 |
| water | 0.1231 |
| slag | 0.0768 |
| superplastic | 0.0581 |
| fineagg | 0.0378 |
| coarseagg | 0.0300 |
| ash | 0.0199 |

> **Age** and **cement** are the two most influential features.

---

## 🧪 Sample Prediction

Using median ingredient values from the cleaned dataset and a curing age of 28 days:

| cement | slag | ash | water | superplastic | coarseagg | fineagg | age |
|---|---|---|---|---|---|---|---|
| 265.0 | 20.0 | 0.0 | 185.7 | 6.1 | 968.0 | 780.0 | 28 |

**Predicted compressive strength: 36.62**

> This is an illustrative estimate, not a verified mix design.

---

## 🛠️ Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# 3. Place concrete.csv in the project folder and update the path in the notebook

# 4. Launch the notebook
jupyter notebook Concrete_Compressive_Strength_Prediction.ipynb
```

## 📁 Project Structure

```
├── Concrete_Compressive_Strength_Prediction.ipynb
├── concrete.csv
└── README.md
```

---

## ⚠️ Limitations

- Results are limited to the concrete mixes in this dataset
- Performance may differ on other datasets or mix designs
- Feature importance and correlation do not prove causation
- Laboratory testing and engineering validation are required before real-world construction use

## 🔮 Future Improvements

- Hyperparameter tuning with cross-validation
- Check model stability across different data splits
- Compare permutation importance across models
- Validate on independent concrete datasets
- Save the final model and build a prediction interface (e.g., Streamlit)

---

## 👩‍💻 Author

**Bhavani**
B.Tech CSE (2024–2028) | Aspiring Data Scientist
🔗 [LinkedIn](https://www.linkedin.com/in/bhavani-saragandla-5b3221357) • 💻 [GitHub](https://github.com/bhavanisaragandla)

---

⭐ If you found this project useful, consider giving it a star!
