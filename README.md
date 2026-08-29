# 📊 Customer Churn Prediction

A machine learning project that predicts whether a customer is likely to **churn (leave)** or **stay**. The goal is to identify at-risk customers early, enabling businesses to take proactive retention measures and reduce potential revenue loss.

## 🚀 Project Overview

* **Dataset:** 7,043 records with 21 features (Kaggle)
* **Task:** Binary classification — predict customer churn
* **Final Features:** 23 features after encoding

### 🔧 Preprocessing

* One-hot encoding and label encoding for categorical features
* Min-Max scaling for numerical features
* Exploratory Data Analysis (EDA) of churn distribution

### 🤖 Models Implemented

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Support Vector Machine (SVM)
* Gaussian Mixture Model (GMM)

## ⚙️ Tech Stack

**Language:** Python

**Libraries:**

* `pandas` — Data handling
* `numpy` — Numerical computations
* `scikit-learn` — Machine learning and preprocessing
* `matplotlib` — Visualization
* `seaborn` — Statistical visualization

## 📂 Dataset Features

### Numerical Features

* `tenure`
* `monthly_charges`
* `total_charges`

### Categorical Features

* `gender`
* `partner`
* `dependents`
* `phone_service`
* `internet_service`
* `contract`
* `payment_method`
* And other customer-related attributes

## 📈 Model Performance

| Model                   |   Accuracy | Precision |    Recall |   F1-Score |
| ----------------------- | ---------: | --------: | --------: | ---------: |
| **Logistic Regression** | **81.09%** |     64.5% | **57.8%** | **60.96%** |
| Support Vector Machine  |     81.03% | **66.5%** |     52.0% |     58.20% |
| K-Nearest Neighbors     |     76.77% |     55.6% |     52.2% |     53.78% |
| Gaussian Mixture Model  |     54.57% |     41.5% |     35.0% |     37.97% |

**🏆 Best Overall Model: Logistic Regression**

Logistic Regression achieved the highest accuracy and F1-score among the models evaluated.

## 🔍 Key Insights

* **Logistic Regression** provided the best overall performance for this dataset.
* **GMM** performed poorly for this classification task, likely due to its underlying distribution assumptions.
* The dataset presents an opportunity to further improve performance through better handling of class imbalance and feature engineering.

## 🔮 Future Improvements

* Handle class imbalance using techniques such as **SMOTE**
* Perform hyperparameter tuning with **L1/L2 regularization**
* Explore additional **feature engineering**
* Experiment with different distance metrics for KNN
* Use **cross-validation** for more robust model evaluation
* Explore additional classification algorithms

## 📁 Project Structure

```text
Customer-Churn-Prediction/
│
├── data/
├── notebooks/
├── src/
├── README.md
└── requirements.txt
```

## ▶️ Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd Customer-Churn-Prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the project

Open the notebook or Python script and run the preprocessing, training, and evaluation pipeline.

---

⭐ If you found this project useful, consider giving the repository a star!
