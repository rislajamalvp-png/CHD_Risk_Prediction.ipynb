# CHD Risk Prediction — Framingham Heart Study

A machine learning classification project exploring 10-year coronary heart disease (CHD) risk using clinical and lifestyle data from the Framingham Heart Study.

> **Key finding:** A model with 85.6% accuracy achieved only 5% recall on the at-risk class. After tuning a Decision Tree for recall and addressing class imbalance, recall increased to 74% — while overall accuracy dropped to 62%.

---

## Project Overview

The goal of this project was to build a binary classification model to predict whether a patient is at risk of developing coronary heart disease within 10 years.

The project focused not only on overall accuracy, but on understanding **which evaluation metric actually matters when the target classes are imbalanced**.

The dataset contains:

- **4,240 patient records**
- **15 original clinical and lifestyle features**
- Approximately **85% no-risk / 15% at-risk** cases

Because the at-risk class is much smaller, accuracy alone can give a misleading impression of model performance.

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Workflow

### 1. Exploratory Data Analysis

Explored relationships between 10-year CHD risk and:

- Age
- Systolic and diastolic blood pressure
- Cholesterol
- Glucose
- BMI
- Smoking
- Other clinical and demographic variables

Some of the strongest relationships observed were with **age** and **systolic blood pressure**.

Systolic and diastolic blood pressure were also highly correlated (**0.78**), which motivated the creation of pulse pressure as an engineered feature.

---

### 2. Data Cleaning

The dataset was cleaned by:

- Handling missing values across relevant features using median/mode imputation
- Correcting data types for categorical variables
- Retaining the full dataset rather than removing records unnecessarily
- Capping selected outliers using the **IQR method**

The dataset remained at **4,240 records** after cleaning and feature engineering.

---

### 3. Feature Engineering

Three main features were engineered:

#### Pulse Pressure

```text
pulse_pressure = sysBP - diaBP
