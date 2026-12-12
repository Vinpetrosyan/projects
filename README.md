# 🚀 Spaceship Titanic — Passenger Transportation Prediction

A Machine Learning classification project that predicts whether passengers aboard the Spaceship Titanic were transported to an alternate dimension using passenger information, travel details, and onboard spending data.

The project uses **XGBoost Classifier** with hyperparameter optimization through GridSearchCV.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189B45?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

## 📌 Project Overview

The objective of this project is to build a Machine Learning model capable of predicting whether a passenger was transported to an alternate dimension following the Spaceship Titanic incident.

The model performs binary classification:

- **TRUE** — Passenger was transported.
- **FALSE** — Passenger was not transported.

The project focuses on data preprocessing, feature engineering, categorical encoding, model training, and hyperparameter optimization.

## 📊 Dataset

The dataset comes from the Kaggle Spaceship Titanic competition.

It contains information about passengers, including:

- Passenger demographics
- Home planet and destination
- CryoSleep and VIP status
- Cabin information
- Onboard spending (RoomService, FoodCourt, ShoppingMall, Spa, VRDeck)

**Dataset size:**
- Training set: 8,693 records
- Test set: 4,277 records

**Target variable:** `Transported`

## ⚙️ Data Preprocessing

The following preprocessing steps were performed:

- **Missing Value Handling:** Missing categorical values were filled using mode values, while numerical features were handled using median or mode imputation.
- **Categorical Encoding:** LabelEncoder was applied to categorical and Boolean features.
- **Feature Selection:** `Name` and `PassengerId` were removed from the training features. PassengerId was retained separately for the submission file.
- **Feature Engineering:** A new feature named `Total` was created by calculating the sum of five onboard spending features:
  - RoomService
  - FoodCourt
  - ShoppingMall
  - Spa
  - VRDeck

## 🤖 Model Development

**XGBoost Classifier** was selected as the classification algorithm.

Hyperparameter optimization was performed using `GridSearchCV`.

The search explored 48 hyperparameter combinations with 3-fold cross-validation, resulting in 144 model fits.

### Hyperparameters

| Parameter | Values |
|---|---|
| n_estimators | 150, 250 |
| max_depth | 3, 4, 5 |
| learning_rate | 0.03, 0.05 |
| subsample | 0.8 |
| colsample_bytree | 0.7, 0.8 |
| min_child_weight | 3, 5 |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Jupyter Notebook

## 📁 Project Structure

```text
projects/
│
├── spaceship_titanic.ipynb
├── train.csv
├── test.csv
├── sample_submission.csv
└── SUB.csv
```

*The CSV files are the dataset and generated submission files used by the notebook.*

## ▶️ Installation & Usage

**1. Clone the repository**

```bash
git clone https://github.com/Vinpetrosyan/projects.git
```

**2. Navigate to the project directory**

```bash
cd projects
```

**3. Install the required libraries**

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn jupyter
```

**4. Open the notebook**

```bash
jupyter notebook spaceship_titanic.ipynb
```

Make sure the Kaggle dataset CSV files are available in the project directory before running the notebook.

## 📤 Submission

The trained model generates predictions for the test dataset.

The predictions are saved in `SUB.csv` with the following columns:

- `PassengerId`
- `Transported`

The file is formatted for submission to the Kaggle competition.

---

**Author:** Vinpetrosyan

[GitHub Profile](https://github.com/Vinpetrosyan)
