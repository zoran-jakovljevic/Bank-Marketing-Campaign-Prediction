# 🏦 Bank Marketing Campaign Prediction

Machine Learning project for predicting whether a bank client will subscribe to a term deposit based on socio-demographic, financial, and marketing campaign data.

---

## 📌 Project Overview

The goal of this project is to develop a classification model that can predict whether a customer will subscribe to a term deposit (`yes`) or not (`no`) after a bank marketing campaign.

The project covers the complete Machine Learning workflow:

* Data loading
* Exploratory Data Analysis (EDA)
* Data quality inspection
* Numerical and categorical feature identification
* Data preprocessing
* One-hot encoding of categorical variables
* Feature scaling
* Classification model training
* Model comparison
* Confusion matrix analysis
* ROC curve analysis
* Cross-validation
* Feature importance analysis

Four classification models were implemented and compared:

* Dummy Classifier
* Logistic Regression
* Decision Tree
* Random Forest

---

## 📂 Dataset

The project uses the `bank.csv` dataset from a bank marketing campaign.

The dataset contains **4,521 customers and 17 columns**, including the target variable `y`.

### Main Features

#### Customer & Socio-Demographic Information

* `age`
* `job`
* `marital`
* `education`
* `default`
* `balance`
* `housing`
* `loan`

#### Campaign Information

* `contact`
* `day`
* `month`
* `duration`
* `campaign`
* `pdays`
* `previous`
* `poutcome`

#### Target Variable

* `y`

The target variable indicates whether the client subscribed to a term deposit:

* `no`
* `yes`

The target is converted to binary values for Machine Learning:

* `no` → `0`
* `yes` → `1`

The dataset contains an imbalanced target distribution, with substantially more customers who did not subscribe than customers who did.

---

## 🧹 Data Preprocessing

The target variable `y` is separated from the input features.

Numerical and categorical features are identified automatically using Pandas.

### Numerical Features

Numerical variables are processed differently depending on the model type.

For Logistic Regression, numerical variables are standardized using:

```text
StandardScaler
```

For tree-based models, numerical variables are passed through without scaling.

### Categorical Features

Categorical variables are transformed using:

```text
OneHotEncoder(handle_unknown="ignore")
```

This allows categorical values to be converted into numerical features that can be used by the classification algorithms.

The preprocessing steps are implemented using:

* `ColumnTransformer`
* `Pipeline`

This ensures that preprocessing is applied consistently during model training, testing, and cross-validation.

---

## 📊 Exploratory Data Analysis

The exploratory analysis was performed to understand the structure of the dataset and identify patterns in customer behavior.

The analysis includes:

* Dataset dimensions
* Data types
* Missing value analysis
* Target variable distribution
* Descriptive statistics
* Histograms of numerical features
* Boxplots and outlier analysis
* Correlation matrix for numerical variables
* Frequency analysis of categorical variables

The target distribution is also visualized to identify the imbalance between customers who subscribed to a term deposit and those who did not.

---

## 🤖 Classification Models

Four classification approaches were implemented.

### Dummy Classifier

A baseline model using the `most_frequent` strategy was included to establish a reference point for evaluating the Machine Learning models.

### Logistic Regression

A linear classification model trained using standardized numerical features and one-hot encoded categorical features.

### Decision Tree

A tree-based classification model with:

```text
max_depth = 6
```

### Random Forest

An ensemble of decision trees using:

```text
n_estimators = 300
random_state = 42
```

Random Forest was also used for feature importance analysis.

---

## 📈 Model Evaluation

The models are evaluated using several classification metrics:

* Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC

Confusion matrices and ROC curves are generated for the individual models to provide a more detailed evaluation of their classification performance.

### Why Multiple Metrics?

Because the target variable is imbalanced, accuracy alone does not provide a complete picture of model performance.

Precision, recall, F1-score, and ROC-AUC are therefore also considered when comparing the models.

---

## 🔄 Cross-Validation

After evaluating the models on the test set, the two best-performing models according to ROC-AUC are selected for additional validation.

The project uses:

```text
StratifiedKFold
n_splits = 5
shuffle = True
random_state = 42
```

`cross_val_score` is then used with **ROC-AUC** as the scoring metric.

The mean and standard deviation of the cross-validation scores are calculated to assess the stability and reliability of the selected models across different data splits.

---

## 🌲 Feature Importance

Feature importance analysis is performed for the Random Forest model.

Because categorical variables are one-hot encoded, the resulting feature names are reconstructed from the preprocessing pipeline before calculating feature importance.

The project displays the **Top 20 most important features** according to the trained Random Forest model.

This analysis helps identify which customer and campaign characteristics contribute most strongly to the model's predictions.

---

## 📁 Project Structure

```text
Bank-Marketing-Campaign-Prediction/
│
├── bank.csv
├── projekat.ipynb
├── Seminarski.pdf
└── README.md
```

### Files

* `bank.csv` — dataset used for the Machine Learning analysis
* `projekat.ipynb` — complete Python/Jupyter Notebook containing EDA, preprocessing, model training, evaluation, cross-validation, and feature importance analysis
* `Seminarski.pdf` — project documentation
* `README.md` — project overview and documentation

---

## 🛠️ Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Jupyter Notebook

