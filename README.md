
# Credit Risk Prediction System

## 📌 Project Overview
This project builds a Machine Learning model to predict whether a loan applicant is likely to default or not.

The goal is to help financial institutions reduce risk by identifying high-risk applicants.

---

## 🧠 Business Problem
Loan defaults result in financial losses. 
We aim to build a predictive model to classify applicants as:

- 0 → Low Risk
- 1 → High Risk

---

## 🛠 Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📂 Project Structure

credit-risk-prediction/
│
├── data/
├── notebooks/
├── src/
│   ├── data_preprocessing.py
│   ├── train_model.py
│   └── evaluate_model.py
│
├── models/
│   └── model.pkl
│
├── requirements.txt
└── README.md

---

## 🚀 How to Run

1. Clone repository
2. Install dependencies:

    pip install -r requirements.txt

3. Train the model:

    python src/train_model.py

4. Evaluate the model:

    python src/evaluate_model.py

---

## 📊 Model Used
- Logistic Regression
- Random Forest (Improved Performance)

---

## 📈 Future Improvements
- Hyperparameter tuning
- Deploy with Flask or Streamlit
- Add SHAP explainability
