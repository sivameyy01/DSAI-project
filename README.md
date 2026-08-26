# Predicting Cardiovascular Disease Using Home and Clinical Variables

## Overview

This project investigates whether cardiovascular disease can be accurately predicted using only information that individuals typically know about themselves at home (e.g., age, height, weight, smoking habits, and physical activity), compared with a model that also includes clinical measurements such as blood pressure, cholesterol, and glucose levels.

The project covers the complete machine learning workflow, including:

- Data loading and preprocessing
- Exploratory Data Analysis (EDA)
- Feature selection
- Model training
- Model evaluation
- Hyperparameter optimization
- Performance comparison between Home and Clinical models

---

## Problem Statement

Can cardiovascular disease be predicted accurately using only subjective and objective information available without visiting a clinic?

Two prediction models are developed:

- **Home Model**
  - Uses only variables that users know without medical tests.
- **Clinical Model**
  - Uses all available variables, including clinical measurements.

The objective is to compare the predictive performance of both approaches.

---

## Dataset

The project uses the **Cardiovascular Disease Dataset**, containing demographic, lifestyle, and medical information.

Example features include:

### Home Variables
- Age
- Gender
- Height
- Weight
- BMI
- Smoking status
- Alcohol consumption
- Physical activity

### Clinical Variables
- Systolic blood pressure
- Diastolic blood pressure
- Cholesterol
- Glucose

### Target Variable
- Presence of cardiovascular disease

---

## Project Workflow

### 1. Import Libraries

The notebook imports essential Python libraries including:

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

### 2. Data Loading

- Load dataset
- Inspect data
- Understand feature types
- Display dataset summary

---

### 3. Data Cleaning

Data preprocessing includes:

- Handling invalid values
- Feature engineering
- Removing inconsistencies
- Preparing the dataset for modeling

---

### 4. Exploratory Data Analysis (EDA)

The notebook explores relationships between variables using:

- Distribution plots
- Correlation analysis
- Class distributions
- Feature comparisons

---

### 5. Variable Selection

Separate datasets are created for:

- Home Model
- Clinical Model

to evaluate how much clinical measurements improve prediction performance.

---

### 6. Train-Test Split

The dataset is divided into training and testing sets before model development.

---

### 7. Baseline Machine Learning Models

The following classifiers are implemented:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)

Each model is trained on both the Home and Clinical datasets.

---

### 8. Performance Evaluation

Models are evaluated using standard classification metrics such as:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Comparisons are made to determine the strongest baseline model.

---

### 9. Model Optimization

Hyperparameter tuning is performed to improve model performance.

Optimized models are compared against the baseline implementations.

---

### 10. Results

The notebook compares:

- Baseline vs Optimized models
- Home vs Clinical models
- Overall predictive performance

The analysis highlights the trade-offs between convenience (Home Model) and predictive accuracy (Clinical Model).

---

### 11. Conclusion

The project concludes by determining:

- Whether home-accessible variables alone can provide reliable cardiovascular disease predictions.
- The additional value provided by clinical measurements.
- The most effective machine learning algorithm for this prediction task.

---

## Machine Learning Models

| Model | Purpose |
|--------|----------|
| Logistic Regression | Baseline linear classifier |
| Decision Tree | Interpretable tree-based classifier |
| Random Forest | Ensemble learning method |
| Support Vector Machine | Maximum-margin classifier |

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Repository Structure

```
.
├── Copy_of_IE0005_Cardio_MiniProject.ipynb
├── README.md
└── (dataset loaded directly from Google Drive)
```

---

## How to Run

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Install dependencies.

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

3. Open the notebook.

```bash
jupyter notebook Copy_of_IE0005_Cardio_MiniProject.ipynb
```

or run it directly in **Google Colab**.

---

## Future Improvements

- Try XGBoost or LightGBM
- Apply cross-validation
- Address class imbalance using SMOTE
- Deploy the best model as a web application
- Perform model explainability using SHAP or LIME

---

## Authors

Developed as part of the **IE0005 Mini Project** on cardiovascular disease prediction using machine learning.

---
