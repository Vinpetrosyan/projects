# 🚀 Spaceship Titanic — Passenger Transportation Prediction

A Machine Learning project that predicts whether passengers aboard the Spaceship Titanic were transported to an alternate dimension.

The project uses **XGBoost Classifier** with hyperparameter optimization through GridSearchCV.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189B45?style=flat&logo=xgboost&logoColor=white)

---

## 📌 Project Overview

The goal is to build a classification model that predicts whether a passenger was transported based on personal information, travel details, and onboard spending.

**Target variable:** `Transported` (True / False).

## ⚙️ Data Preprocessing

- Handled missing values using Mode and Median imputation.
- Encoded categorical features using LabelEncoder.
- Removed unnecessary features (`Name`, `PassengerId`).
- Created a new feature `Total` by combining onboard spending features.

## 🤖 Model Development

**Algorithm:** XGBoost Classifier

Hyperparameter tuning was performed using GridSearchCV:

- 48 hyperparameter combinations.
- 3-fold cross-validation.
- 144 total model fits.

## 🛠️ Technologies

Python · Pandas · NumPy · Scikit-learn · XGBoost · Jupyter Notebook

## 📊 Results

The model generates predictions for the test dataset, which are saved in `SUB.csv` for Kaggle submission.

## 📁 Project Structure

```text
projects/
├── spaceship_titanic.ipynb
├── train.csv
├── test.csv
├── sample_submission.csv
└── SUB.csv
```

## ▶️ Installation & Usage

```bash
git clone https://github.com/Vinpetrosyan/projects.git
cd projects
pip install pandas numpy scikit-learn xgboost jupyter
jupyter notebook spaceship_titanic.ipynb
```

---

**Author:** [Vinpetrosyan](https://github.com/Vinpetrosyan)
