# 🚢 Titanic Survival Prediction

A Machine Learning classification project to predict whether a passenger survived the Titanic disaster using passenger information and multiple classification algorithms.

## 📌 Project Overview

This is my first Kaggle competition project. The objective is to build machine learning models that predict passenger survival based on features such as age, gender, passenger class, family size and fare.

## 🎯 Problem Statement

Predict the survival of passengers aboard the Titanic.

- **0:** Did not survive
- **1:** Survived

## 📊 Dataset

Dataset: [Kaggle Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)

- Training dataset: 891 records
- Test dataset: 418 records
- Target variable: `Survived`

## ⚙️ Project Workflow

1. Data Loading and Understanding
2. Exploratory Data Analysis (EDA)
3. Data Cleaning and Missing Value Handling
4. Feature Engineering
5. Categorical Encoding using OneHotEncoder
6. Train-Validation Split
7. Model Building
8. Model Evaluation
9. Hyperparameter Tuning
10. Kaggle Submission

## 🧠 Feature Engineering

Some of the features created during this project:

- AgeGroup
- FamilySize
- IsAlone
- FareGroup
- Deck
- Title
- FamilySizeGroup
- FarePerPerson
- TicketGroup
- TicketGroupCategory

## 🤖 Machine Learning Algorithms

The following classification algorithms were implemented:

- Logistic Regression
- Random Forest
- Gaussian Naive Bayes
- AdaBoost
- Gradient Boosting

## 📈 Model Performance

Validation accuracy comparison:

| Model | Accuracy |
|---|---:|
| Logistic Regression | 82.12% |
| Random Forest (100 Trees) | 78.21% |
| Random Forest (200 Trees) | 77.65% |
| Random Forest (500 Trees) | 78.21% |
| Random Forest (500 Trees, max_depth=5) | **82.68%** |
| Gaussian Naive Bayes | 76.54% |
| AdaBoost | 82.12% |
| Gradient Boosting | 78.77% |

**Best Validation Model:** Random Forest (500 estimators, max_depth=5)

## 🏆 Kaggle Competition Result

- Competition: Titanic - Machine Learning from Disaster
- Public Leaderboard Score: **0.78229**

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Kaggle Notebooks

## 📁 Repository Structure

```text
Titanic-Survival-Prediction/
│
├── titanic.ipynb
└── README.md
```

## 📚 Key Learnings

- Practical implementation of machine learning algorithms
- Data preprocessing and feature engineering
- Model evaluation using accuracy, precision, recall and F1-score
- Random Forest hyperparameter tuning
- Making predictions and submitting results to Kaggle

## 👨‍💻 Author

**Khushmeet Kumar**

[GitHub Profile](https://github.com/khushmeetnagar)

---

This project was completed as my first Kaggle machine learning competition project.
