# ❤️ Heart Disease Prediction using Machine Learning

A machine learning project for predicting heart disease using patient health data.  
This project includes **data preprocessing, missing value handling, exploratory data analysis (EDA), feature correlation analysis, and model training using Logistic Regression and Support Vector Machine (SVM).**

---

## 📌 Project Overview

Heart disease is one of the leading causes of death worldwide.  
This project uses machine learning techniques to analyze patient health indicators and predict whether a patient is likely to have heart disease.

The notebook covers:

- Data loading & inspection
- Data cleaning
- Encoding categorical features
- Missing value imputation using **KNN Imputer**
- Exploratory Data Analysis (EDA)
- Correlation analysis
- Data visualization
- Model training
- Model evaluation
- Comparing multiple Logistic Regression solvers
- Comparing multiple SVM kernels

---

## 📂 Dataset

The dataset used is:

**heart.csv**

It contains medical attributes such as:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Max Heart Rate
- Exercise Angina
- Oldpeak
- ST Slope
- Heart Disease (Target)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- Google Colab

---

## 📊 Data Preprocessing

### 1. Handling Categorical Features
Categorical columns were converted into numeric values using label replacement.

### 2. Missing Value Handling
Missing values (including zero values treated as invalid) were replaced using:

- **KNN Imputer**

Applied to:

- Cholesterol
- RestingBP

### 3. Data Type Conversion
Features were converted to integer where needed for consistency.

---

## 📈 Exploratory Data Analysis

Visualizations include:

- Correlation Heatmap
- Histogram distributions
- Age vs Heart Disease analysis
- Sunburst chart visualization
- Feature correlation ranking with target

---

## 🤖 Models Used

### Logistic Regression

Tested multiple solvers:

- newton-cg
- lbfgs
- liblinear
- newton-cholesky
- sag
- saga

Best-performing solver was selected automatically.

---

### Support Vector Machine (SVM)

Tested kernels:

- Linear
- Polynomial
- RBF
- Sigmoid

Best-performing kernel was selected automatically.

---

## 📌 Model Evaluation

Evaluation metric used:

- **Accuracy Score**

The notebook automatically selects the best model configuration based on test accuracy.

---

## 🚀 How to Run

### Clone the repository

```bash
git clone https://github.com/your-username/heart-disease-prediction.git
cd heart-disease-prediction
```

### Install dependencies

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn
```

### Run Jupyter Notebook

```bash
jupyter notebook
```

Open:

```bash
heart.ipynb
```

---

## 📁 Project Structure

```bash
heart-disease-prediction/
│── heart.ipynb
│── heart.csv
│── README.md
```

---

## 🎯 Future Improvements

- Hyperparameter tuning
- Cross-validation
- Additional classification models
- Deployment using Streamlit / Flask
- Model performance comparison dashboard

---

## 👩‍💻 Author

**Mashrufa Mehnaz**

Machine Learning & AI Enthusiast

---

## ⭐ If you found this useful

Please consider giving this repository a star ⭐
