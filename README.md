# Smartphone Addiction Prediction

## Overview
Built a machine learning model to predict whether a user is 
addicted to their smartphone based on digital behavior patterns.

## Tools Used
Python, pandas, numpy, scikit-learn 

## Approach
- Dropped irrelevant columns (transaction_id, user_id, addiction_level)
- Used .map() to encode academic_work_impact
- One-hot encoded gender and stress_level
- Built Random Forest classifier

## Features
- social_media_hours
- daily_screen_time_hours
- weekend_screen_time


## Key Finding
Social media hours and daily screen time were the strongest 
predictors of smartphone addiction.

## Model Performance
- With a precision of 0.95, the model correctly predicted someone was addicted 95% of the time. With a recall of 0.94, 94% of the time that person was actually addicted.
