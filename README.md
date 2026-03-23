# Credit-Card-Fraud-Detection
Credit Card Fraud detection using NLP and ML

# 💳 Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview

This project aims to detect fraudulent credit card transactions using Machine Learning techniques. The dataset is highly imbalanced, making fraud detection a challenging real-world problem. The model is designed to identify fraudulent transactions while minimizing false negatives.

---

## 🚀 Features

• Detects fraudulent transactions using classification techniques
• Handles imbalanced dataset using **SMOTE (Synthetic Minority Oversampling Technique)**
• Implements **Logistic Regression** for prediction
• Evaluates model using advanced metrics like **Recall and ROC-AUC**
• Saves trained model for future use

---

## 🛠️ Technologies Used

* Python
* scikit-learn
* NumPy
* Pandas
* Matplotlib
* imbalanced-learn (SMOTE)

---

## 📊 Dataset Information

* Dataset contains credit card transactions
* Highly imbalanced:

  * Majority class: Non-Fraud
  * Minority class: Fraud

👉 This makes accuracy alone unreliable, so focus is given to Recall and ROC-AUC.

---

## 📉 Model Details

* Algorithm: Logistic Regression
* Problem Type: Binary Classification
* Data Handling: SMOTE applied on training data

---

## 🔍 Performance Metrics

* Accuracy: **98%**
* Recall (Fraud Class): **0.91**
* Precision (Fraud Class): **0.08**
* ROC-AUC Score: **0.944**

👉 High Recall ensures most fraudulent transactions are correctly detected.

---

## 🔄 Workflow

1. Data Collection
2. Data Preprocessing

   * Removed unnecessary columns
   * Feature selection
3. Train-Test Split
4. Handling Imbalanced Data using SMOTE
5. Model Training (Logistic Regression)
6. Model Evaluation

   * Confusion Matrix
   * Classification Report
   * ROC-AUC Score

---

## 📈 Model Evaluation

The model performance is evaluated using:

* Confusion Matrix
* Precision, Recall, F1-score
* ROC Curve

---

## 📁 Project Structure

```id="fraudstruct1"
fraud-detection/
│
├── fraud_detection.ipynb
├── creditcard.csv
├── requirements.txt
└── README.md
```

---

## ▶️ How to Run the Project

1. Clone the repository

```id="fraudrun1"
git clone https://github.com/yourusername/fraud-detection.git
```

2. Navigate to the folder

```id="fraudrun2"
cd fraud-detection
```

3. Install dependencies

```id="fraudrun3"
pip install -r requirements.txt
```

4. Run the notebook

```id="fraudrun4"
jupyter notebook
```

---

## 🌍 Why This Project Matters

Credit card fraud detection is a critical real-world problem in the financial industry. Detecting fraudulent transactions accurately helps prevent financial losses and improves security. This project demonstrates how machine learning can be applied to solve such high-impact problems.

---

## 📌 Future Improvements

• Use advanced models like Random Forest, XGBoost
• Improve precision for fraud detection
• Deploy as a web application using Flask or Streamlit
• Perform hyperparameter tuning

---

## 👨‍💻 Author

Developed by Abdus Soyim as part of a Machine Learning project.

---

## 📧 Contact

📩 Email: [abdussoyim28@gmail.com](mailto:abdussoyim28@gmail.com)
🔗 LinkedIn: https://www.linkedin.com/in/abdus-soyim-40998b364

---

## ⭐ Acknowledgements

Dataset sourced from publicly available credit card transaction datasets for educational purposes.
