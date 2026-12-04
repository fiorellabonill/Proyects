# Water Pump Status Prediction

This project uses machine learning to predict the condition of water pumps in rural Tanzania. The goal is to help prioritize maintenance by classifying each pump as functional, non-functional, or functional but in need of repair.

The workflow covers data cleaning, exploratory analysis, feature engineering, model training, and evaluation. I created features such as pump age and trained a CatBoost multiclass classifier, which handles categorical data directly.

## Tech Stack

**Python · Pandas · NumPy · CatBoost · Scikit-learn · Matplotlib · Seaborn**

**Key techniques:** data cleaning, exploratory data analysis, feature engineering, multiclass classification, stratified validation, model evaluation, and feature importance analysis.

## Dataset

The project uses water point records from Tanzania, including pump characteristics, location, installation and funding information, and operational status. The training data contains 59,400 labeled records and 41 prepared features.

## Model Results

The CatBoost model achieved **81.26% accuracy**, **65.53% balanced accuracy**, and a **68.31% macro F1-score** on the validation set.

Because the target classes are imbalanced, I evaluated class-level performance as well as overall accuracy. The model identified functional pumps most reliably, while pumps that were functional but needed repair were harder to distinguish. This highlights an important opportunity for further model improvement.

## Business Relevance

The predictions could help maintenance teams identify pumps that may need attention and better prioritize inspections and repair resources. The project also shows how machine learning can support infrastructure planning while making model limitations visible to decision-makers.
