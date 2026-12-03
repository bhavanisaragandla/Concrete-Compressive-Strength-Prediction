# 🏗️ Concrete Compressive Strength Prediction Using Machine Learning

Predicting the compressive strength of concrete (in MPa) from its mixture composition and age using regression models in Python.
---

## 📌 Overview

Compressive strength is the most important property of concrete, but measuring it requires casting samples and waiting up to 28 days for curing and testing. This project builds machine learning models that estimate strength directly from the mix ingredients and age, helping engineers optimise mix designs faster and reduce lab cost and time.

## 🎯 Objectives

- Explore and understand the relationship between concrete ingredients and strength
- Clean and preprocess the dataset
- Train and compare multiple regression models
- Identify the best-performing model and the most influential features

| Feature | Unit |
|---|---|
| Cement | kg/m³ |
| Blast Furnace Slag | kg/m³ |
| Fly Ash | kg/m³ |
| Water | kg/m³ |
| Superplasticizer | kg/m³ |
| Coarse Aggregate | kg/m³ |
| Fine Aggregate | kg/m³ |
| Age | days |
| **Compressive Strength (target)** | **MPa** |

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, scikit-learn
- **Environment:** Jupyter Notebook

## 🔄 Project Workflow

1. **Data Loading & Inspection**: shape, data types, missing values, duplicates
2. **Exploratory Data Analysis (EDA)**: distributions, correlation heatmap, feature vs. strength plots
3. **Data Preprocessing**: outlier handling, feature scaling, train-test split
4. **Model Building**: training multiple regression models
5. **Model Evaluation**: comparing models using R², MAE, MSE and RMSE
6. **Feature Importance**: finding which ingredients drive strength the most

## 🤖 Models Used

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

## 📊 Results

| Model | R² Score | MAE | RMSE |
|---|---|---|---|
| Linear Regression | _add_ | _add_ | _add_ |
| Decision Tree | _add_ | _add_ | _add_ |
| Random Forest | _add_ | _add_ | _add_ |
| Gradient Boosting | _add_ | _add_ | _add_ |

> ✅ **Best model:** _add model name_ with an R² of _add value_.

## 🔍 Key Insights

- **Cement** and **Age** have the strongest positive influence on compressive strength.
- Higher **Water** content tends to reduce strength.
- **Superplasticizer** allows lower water usage, which indirectly improves strength.
- Ensemble models (Random Forest / Gradient Boosting) capture the non-linear relationships better than Linear Regression.

_(Update these points to match your own findings.)_

## 📁 Project Structure

```
concrete-compressive-strength-prediction/
│
├── data/
│   └── concrete_data.csv
├── notebook/
│   └── Concrete_Strength_Prediction.ipynb
└── README.md
```

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/concrete-compressive-strength-prediction.git
cd concrete-compressive-strength-prediction

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch the notebook
jupyter notebook notebook/Concrete_Strength_Prediction.ipynb
```

**requirements.txt**
```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

## 🚀 Future Improvements

- Hyperparameter tuning with GridSearchCV / RandomizedSearchCV
- Try XGBoost and LightGBM
- Deploy as a web app using Streamlit or Flask
- Add cross-validation for more robust evaluation

## 👩‍💻 Author

**Bhavani**
B.Tech CSE (2024–2028) | Aspiring Data Scientist
🔗 [LinkedIn](https://www.linkedin.com/in/bhavani-saragandla-5b3221357) • 💻 [GitHub](https://github.com/bhavanisaragandla)

---

⭐ If you found this project useful, consider giving it a star!
