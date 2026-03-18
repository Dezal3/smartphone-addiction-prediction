# Smartphone Addiction Prediction

## Overview
Built a machine learning model to predict whether a user is 
addicted to their smartphone based on digital behavior patterns.

## Tools Used
Python, pandas, scikit-learn

## Approach
- Dropped irrelevant columns (transaction_id, user_id, addiction_level)
- Used .map() to encode academic_work_impact
- One-hot encoded gender and stress_level
- Built Random Forest classifier

## Results
- Accuracy: 0.92
- Precision (addicted): 0.95
- Recall (addicted): 0.94
- F1 Score (addicted): 0.94

## Key Finding
Social media hours and daily screen time were the strongest 
predictors of smartphone addiction.
