# Predictive Maintenance using Machine Learning

## Overview

This project focuses on building a **Predictive Maintenance** model using industrial operational data to predict machine failures before they occur. It applies **data analysis, preprocessing, and machine learning techniques using Scikit-learn**.

The project is implemented in a Jupyter Notebook:

> `Predicitve Maintenance.ipynb`

It uses the **AI4I 2020 Industrial Dataset**, which includes operational features such as air temperature, process temperature, rotational speed, torque, and failure indicators.

---

## Project Objectives

* Explore and understand the dataset
* Clean and preprocess the data
* Analyze relationships between features
* Prepare data for modeling
* Train a machine learning model to predict failures
* Evaluate model performance using standard metrics

---

## Project Structure

```
.
├── Predicitve Maintenance.ipynb
├── Data/
│   └── ai4i2020.csv
└── README.md
```

---

## Tools and Libraries

* Python 3.10+
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Data Loading

The dataset is loaded from a CSV file located at:

```python
df = pd.read_csv('Data/ai4i2020.csv')
```

Make sure the `Data` folder and dataset file exist before running the notebook.

---

## Data Preprocessing

Key preprocessing steps include:

* Removing non-informative columns such as:

  * `UDI`
  * `Product ID`
* Checking for missing values
* Encoding categorical features (if applicable)
* Separating the target variable from the feature set

Example:

```python
df1 = df.drop(['UDI', 'Product ID'], axis=1)
```

---

## Train-Test Split

The dataset is split into training and testing sets using:

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

---

## Model Building

A classification model from Scikit-learn (such as **Logistic Regression** or **Random Forest**) is trained to predict machine failure.

Main steps:

* Initialize the model
* Train it on the training dataset
* Generate predictions on the test dataset

---

## Model Evaluation

The model is evaluated using:

* Accuracy
* Precision
* Recall
* Confusion Matrix

Example:

```python
from sklearn.metrics import classification_report, confusion_matrix

print(classification_report(y_test, y_pred))
```

---

## Results

The project provides:

* Model performance metrics for failure prediction
* Confusion matrix to analyze classification errors
* Visualizations to better understand data behavior

---

## How to Run

1. Clone or download the project
2. Install the required packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Ensure the dataset is located at:

```
Data/ai4i2020.csv
```

4. Launch the notebook:

```bash
jupyter notebook "Predicitve Maintenance.ipynb"
```

---

## Use Cases

* Data Science academic projects
* Industrial predictive maintenance systems
* Prototypes for smart manufacturing solutions

---
