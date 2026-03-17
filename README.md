# Customer Churn Prediction

## 📌 Project Overview

Customer churn prediction is a classification problem where the goal is to predict whether a customer will leave a company or not. This project uses machine learning models to identify churn patterns and help businesses take proactive actions.

---

## 📊 Dataset

* Telco Customer Churn Dataset
* Contains customer demographics, account information, and service usage details

---

## ⚙️ Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* XGBoost

---

## 🔍 Exploratory Data Analysis (EDA)

Key insights were derived using visualizations:

* Churn distribution
* Contract type vs churn
* Tenure vs churn
* Monthly charges vs churn

---

## 🧹 Data Preprocessing

* Handled missing values
* Converted data types
* Encoded categorical variables
* Feature scaling for Logistic Regression

---

## 🤖 Models Used

* Logistic Regression
* Decision Tree
* Random Forest
* XGBoost

---

## 📈 Model Comparison

Models were evaluated using:

* Accuracy
* Recall (Churn Class)

Logistic Regression performed best in identifying churn customers.

---

## 🎯 Final Model Evaluation

* Confusion Matrix
* Classification Report

The model achieved a good balance between accuracy and recall, focusing on minimizing missed churn cases.

---

## 📊 Feature Importance

Random Forest was used to identify the most important features affecting churn.

---

## 🏁 Conclusion

* Logistic Regression performed best for this dataset
* Recall for churn customers is a key metric
* The model can help businesses reduce customer loss

---

## 📂 Project Structure

* data/ → dataset
* notebooks/ → Jupyter notebook
* images/ → saved plots

---

## 🚀 Future Improvements

* Improve recall using advanced hyperparameter tuning
* Handle class imbalance using SMOTE
* Try advanced models like LightGBM or CatBoost
* Deploy the model using Flask or Streamlit
* Build an interactive dashboard for business insights
