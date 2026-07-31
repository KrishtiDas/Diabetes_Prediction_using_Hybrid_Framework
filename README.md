# 🩺 	A Hybrid Framework for Diabetes Prediction Using Ensemble Gradient Boosting and Deep Neural Network Models

## 📌 Project Overview

This project presents **HDPHF (Human Diabetes Prediction Hybrid Framework)**, a hybrid Machine Learning and Deep Neural Network (DNN) model designed for accurate diabetes prediction. The framework addresses common challenges in healthcare datasets such as missing values, outliers, and class imbalance by integrating robust preprocessing techniques with an ensemble learning approach.

The proposed framework combines **Random Forest, XGBoost, Tuned Gradient Boosting, and Deep Neural Networks** to improve predictive performance while maintaining model interpretability through SHAP analysis.

---

## 🎯 Objectives

- Develop a robust hybrid framework for diabetes prediction.
- Handle missing values and outliers effectively.
- Address dataset imbalance using SMOTE.
- Improve prediction accuracy through ensemble learning.
- Enhance model interpretability using SHAP values.

---

## 📂 Dataset

The framework was evaluated on the following benchmark datasets:

- UCI Machine Learning PIMA Indians Diabetes Dataset
- Cleaned PIMA Indians Dataset
- Modified PIMA Indians Dataset

citation: Kahn, M.  Diabetes [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5T59G.

---

## 🛠️ Technologies Used

- Python
- Scikit-learn
- TensorFlow / Keras
- XGBoost
- Pandas
- NumPy
- Matplotlib
- SHAP
- SMOTE (Imbalanced-learn)

---

## ⚙️ Methodology

### Data Preprocessing

- Missing value handling
- Outlier detection and removal
- Feature preprocessing
- Dataset balancing using SMOTE

### Machine Learning Models

- Random Forest
- XGBoost
- Tuned Gradient Boosting

### Deep Learning

- Deep Neural Network (DNN)

### Ensemble Framework

The proposed HDPHF framework integrates the predictions of multiple machine learning models and a deep neural network to improve robustness and predictive performance.

### Model Explainability

SHAP (SHapley Additive exPlanations) was used to interpret model predictions and identify the most influential clinical features contributing to diabetes risk.

---

## 📊 Results

- Achieved **91%–92% prediction accuracy** across three benchmark datasets.
- Improved prediction performance by **0.48%–8.52%** compared to existing standalone models.
- Outperformed traditional approaches including:
  - Decision Tree
  - Logistic Regression
  - Support Vector Machine (SVM)
  - Existing HDP Framework

### Key Finding

SHAP analysis identified **Glucose** as the most significant predictor of diabetes risk with a SHAP value of **+0.4938**, indicating elevated glucose levels as the primary contributor to diabetes prediction.

---

## 📈 Key Features

- Hybrid ML + Deep Learning Framework
- Ensemble Learning
- SMOTE-based Class Balancing
- Outlier Removal
- Missing Value Handling
- Explainable AI using SHAP
- High Prediction Accuracy
- Healthcare-focused Predictive Analytics


---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/Diabetes_Prediction_using_Hybrid_Framework.git
```

2. Navigate to the project directory

```bash
cd Diabetes_Prediction_using_Hybrid_Framework
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Open the notebook or execute the training script.

5. Run all cells to reproduce the preprocessing, model training, evaluation, and SHAP analysis.

---

## 📁 Repository Structure

```
Diabetes_Prediction_using_Hybrid_Framework/
│── ORIGINAL_PIMA_OFFICIAL_DATASET1_FINAL.ipynb
│── original_pima_official_dataset1.py
│── README.md
│── requirements.txt
└── dataset_link.txt (optional)
```

---

## 📚 Research Contribution

This work proposes **HDPHF (Human Diabetes Prediction Hybrid Framework)**, an extension of the previously developed HDP model. By integrating multiple machine learning algorithms with a deep neural network and incorporating comprehensive preprocessing techniques, the framework significantly improves prediction accuracy while enhancing interpretability through Explainable AI (XAI).

---

## 📄 Research Presentation

This research was presented as a paper at:

**COMSYS Educational Trust**  
Organized by **Škoda Auto University**, Mladá Boleslav, Czech Republic.

---

## 📖 Keywords

Machine Learning • Diabetes Prediction • Deep Learning • Ensemble Learning • Random Forest • XGBoost • Gradient Boosting • SHAP • SMOTE • Explainable AI • Healthcare Analytics

---

## 👨‍💻 Author

**Krishti Das**

---

## ⭐ If you find this work useful, consider giving this repository a star.

### NOTE :::::::::::: ###
The cleaned and modified dataset and code will be published after publishing is completed in Springer LNCSS.
