# House-Loan-Data-Analysis Using Deep Learning

📌 Project Overview

In the financial sector, predicting loan defaults is crucial for minimizing risk and ensuring secure lending. This project focuses on analyzing historical house loan data and building a deep learning model to predict whether a loan applicant is likely to default or successfully repay the loan.

The dataset used in this project is highly imbalanced, which makes the prediction task more challenging. To address this, appropriate preprocessing and data balancing techniques were applied before training the model.

🎯 Objective

Analyze historical house loan data

Handle missing values and categorical variables

Address class imbalance using SMOTE

Build a deep learning model using TensorFlow & Keras

Evaluate the model using Sensitivity and ROC-AUC metrics

🧠 Domain

Finance / Banking Analytics


📂 Dataset Information

The dataset contains information related to loan applicants and their repayment history.

Target Column: TARGET

0 → Loan Repaid (Non-Defaulter)

1 → Loan Default (Defaulter)

🔧 Technologies & Libraries Used

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Imbalanced-learn (SMOTE)

TensorFlow & Keras


⚙️ Project Workflow

Load the dataset

Perform data inspection and handle missing values

Analyze class imbalance in the target variable

Balance the dataset using SMOTE

Encode categorical variables

Scale numerical features

Split data into training and testing sets

Build a deep learning model

Train and evaluate the model

Calculate Sensitivity and ROC-AUC score


🏗️ Model Architecture

Input Layer with ReLU activation

Hidden Layers with ReLU activation and Dropout

Output Layer with Sigmoid activation

Optimizer: Adam

Loss Function: Binary Cross-Entropy

📊 Evaluation Metrics

Confusion Matrix

Sensitivity (Recall) – Measures the model’s ability to correctly identify defaulters

ROC-AUC Score – Evaluates the model’s overall classification performance


✅ Results

Successfully handled class imbalance using SMOTE

Achieved good sensitivity in identifying loan defaulters

ROC-AUC score indicates effective model performance

Demonstrates practical application of deep learning in financial risk analysis


📌 Conclusion

This project highlights the effectiveness of deep learning techniques in predicting house loan defaults. Proper data preprocessing and imbalance handling significantly improved the model’s performance, making it suitable for real-world financial decision-making systems.

🚀 Future Enhancements

Feature selection and dimensionality reduction

Hyperparameter tuning

Use of advanced models such as XGBoost

Deployment as a web application


👩‍💻 Author

Mugdha Khobare

GitHub: github.com/mugdhakhobare
