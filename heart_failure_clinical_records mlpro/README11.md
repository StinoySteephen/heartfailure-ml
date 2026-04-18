# Heart Disease Risk Assessment & Mortality Prediction

## 📌 Project Overview
This project centers on **Heart Disease Risk Assessment**, serving as a foundation for a Binary Classification task. Using a dataset of clinical measurements and patient characteristics, I developed machine learning models to predict the presence of heart disease and survival outcomes.

The goal is to provide a data-driven tool for clinicians to uncover hidden patterns that distinguish high-risk from low-risk individuals, enhancing early diagnosis and patient stratification.

## 📊 Data Features
The model analyzes several key cardiovascular health indicators:
* **Clinical Measurements:** Age, Resting Blood Pressure, Cholesterol, Max Heart Rate, Oldpeak.
* **Categorical Data:** Sex, Chest Pain Type, Resting ECG, Exercise Angina, and ST Slope.

## 🛠️ Machine Learning Workflow 
I implemented and compared three distinct algorithms to find the most accurate predictor:

1. **Logistic Regression:** Used as a baseline linear model to understand feature relationships.
2. **Random Forest Classifier:** An ensemble method used to handle non-linear complexities.
3. **Gradient Boosting:** Employed for its sequential error correction mechanism, often yielding the highest F1 Scores.
 
## 📈 Key Results
* **Data Visualization:** Generated correlation heatmaps to identify the strongest predictors of heart disease.
* **Model Comparison:** Evaluated performance using **Accuracy, Precision, Recall, and F1-Score**.
* **Performance:** Gradient Boosting generally proved superior in achieving higher accuracy for this medical classification task.
