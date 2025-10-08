# 🩺 Diabetes Prediction using Machine Learning

A data-driven machine learning project focused on **predicting diabetes** in patients using healthcare diagnostic data.  
The goal is to support early detection through predictive modeling and data analysis.

---

## 🌐 Overview

This project explores a **healthcare dataset from [Kaggle](https://www.kaggle.com/)** containing medical parameters that influence the likelihood of diabetes.  
Using **Python** and **Scikit-learn**, multiple machine learning algorithms were trained, tested, and compared to identify the most accurate predictive model.

The dataset includes features such as:
- Glucose levels  
- Blood pressure  
- BMI (Body Mass Index)  
- Age  
- Insulin  
- Skin thickness  
- Number of pregnancies  
- Diabetes pedigree function  

---

## 🧩 Objectives

- Analyze the dataset and identify correlations between variables  
- Handle missing values and outliers  
- Train multiple machine learning models  
- Evaluate their accuracy and select the best-performing model  
- Visualize results and provide insights into important health factors  

---

## ⚙️ Methodology

1. **Data Preprocessing**
   - Cleaning missing values and normalizing data  
   - Feature scaling and encoding categorical data (if needed)  

2. **Exploratory Data Analysis (EDA)**
   - Visualizations using Matplotlib and Seaborn  
   - Correlation heatmaps to detect strong relationships  
   - Distribution plots and statistical summaries  

3. **Model Development**
   - Algorithms tested:
     - Logistic Regression  
     - K-Nearest Neighbors (KNN)  
     - Decision Tree  
     - Random Forest  
     - Support Vector Machine (SVM)  
   - Model evaluation using:
     - Accuracy Score  
     - Confusion Matrix  
     - Precision, Recall, F1-Score  

4. **Model Selection**
   - Best-performing model chosen based on accuracy and balanced metrics  

---

## 📊 Results

- **Highest accuracy model:** Random Forest Classifier  
- Achieved **~89% accuracy** on test data  
- Strongest predictors: Glucose, BMI, and Age  
- The model can be further optimized with hyperparameter tuning and more advanced feature engineering  

---

## 📂 Files

| File | Description |
|------|--------------|
| `100675765.ipynb` | Jupyter Notebook containing full analysis, preprocessing, model training & evaluation |
| `Healthcare-Diabetes.csv` | Dataset used for training and testing — sourced from [Kaggle](https://www.kaggle.com/) |
| `README.md` | Project documentation |

---

## 🧰 Technologies Used

| Category | Tools / Libraries |
|-----------|------------------|
| **Language** | Python |
| **Libraries** | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn |
| **Environment** | Jupyter Notebook |
| **Dataset Source** | [Kaggle – Healthcare Diabetes Dataset](https://www.kaggle.com/) |

---

## 👨‍💻 Author

**Konstantinos Roulias**  
📧 [LinkedIn](https://www.linkedin.com/in/konstantinosroulias/)  
💻 [GitHub](https://github.com/KostasRoulias)

---

## 📜 License

This project is released under the **MIT License**.  
You may use, modify, and distribute this work with proper attribution.

---

⭐ **If you found this project helpful or interesting, consider giving it a star!**
