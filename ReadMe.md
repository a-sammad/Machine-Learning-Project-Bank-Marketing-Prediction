# 🏦 Bank Marketing Prediction with Explainable AI (SHAP)

## 📌 Project Overview
This project focuses on predicting whether a customer will subscribe to a term deposit based on bank marketing data.

The goal is to build accurate classification models and make predictions **interpretable** using Explainable AI techniques.

---

## 🎯 Objectives
- Perform data preprocessing and feature engineering
- Train and compare multiple Machine Learning models
- Evaluate model performance using standard metrics
- Apply Explainable AI (SHAP) for model interpretability

---

## 📊 Dataset
- Dataset: **Bank Marketing Dataset**
- Source: UCI Machine Learning Repository
- Records: 45,000+ entries
- Features include:
  - Age
  - Job
  - Marital Status
  - Education
  - Balance
  - Campaign details
  - Previous outcomes

---

## ⚙️ Technologies Used
- Python 🐍
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- SHAP (Explainable AI)

---

## 🔄 Workflow

### 1️⃣ Data Preprocessing
- Handled categorical variables using Label Encoding
- Feature scaling using StandardScaler
- Train-test split (80/20)

### 2️⃣ Model Building
- Logistic Regression
- Random Forest Classifier

### 3️⃣ Model Evaluation
- Confusion Matrix
- Classification Report (Precision, Recall, F1-score)
- ROC Curve & AUC Score

### 4️⃣ Explainable AI (SHAP)
- Feature importance visualization
- Individual prediction explanations
- Model transparency

---

## 📈 Results
- Random Forest performed better than Logistic Regression
- Achieved improved accuracy and recall
- SHAP analysis revealed key influencing features

---

## 📊 Visualizations
- ROC Curve Comparison
- SHAP Summary Plot
- Feature Importance Graph

---

## 🔍 Key Learnings
- Importance of data preprocessing
- Model comparison for better decision-making
- Role of Explainable AI in real-world applications

---

## 🚀 Future Improvements
- Hyperparameter tuning (GridSearchCV)
- Use advanced models (XGBoost, LightGBM)
- Deploy model using Flask or Streamlit
- Add real-time prediction interface

---

## 🔗 How to Run

```bash
# Clone repository
git clone https://github.com/your-username/bank-marketing-ml.git

# Navigate to project folder
cd bank-marketing-ml

# Install dependencies
pip install -r requirements.txt

# Run the script
python main.py