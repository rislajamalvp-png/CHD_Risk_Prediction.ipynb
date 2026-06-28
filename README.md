# CHD Risk Prediction — Framingham Heart Study
**Built in Python** | Binary Classification · Feature Engineering on Clinical Data

## Project Overview
Built and compared machine learning models to predict 10-Year Coronary Heart Disease 
(CHD) risk using real clinical data from the Framingham Heart Study.

## Tools Used
Python, Pandas, Matplotlib, Seaborn, Scikit-learn

## Process
- **EDA**: Explored relationships between CHD risk and age, blood pressure, cholesterol, 
  smoking, and gender across 4,240 patient records
- **Data Cleaning**: Handled missing values (median/mode imputation) and corrected 
  data types for categorical features
- **Feature Engineering**: Created new features including **pulse pressure** 
  (systolic − diastolic BP), **smoker intensity**, a composite **cardiovascular risk 
  score**, and age groupings
- **Modeling**: Built and compared **Logistic Regression** and **Decision Tree** 
  models, using `class_weight='balanced'` to address class imbalance
- **Evaluation**: Assessed models using confusion matrices and classification 
  reports, prioritizing recall on the at-risk class over raw accuracy

## Key Insight
Logistic Regression achieved good overall accuracy but missed most actual heart 
disease cases due to class imbalance. The Decision Tree model, with balanced class 
weights, improved detection of at-risk patients — a deliberate trade-off favoring 
catching real risk cases over minimizing false alarms, which matters more in a 
clinical context.

## Limitations
Dataset is imbalanced and limited to the features collected in the original study; 
results are based on a single dataset and would benefit from validation on 
additional data.
