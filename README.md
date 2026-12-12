# ❤️ Heart Disease Prediction Using Machine Learning

## 📌 Project Overview

Heart Disease Prediction is a Machine Learning classification project that predicts whether a person belongs to the heart disease or no-heart-disease class based on medical attributes.

This project uses supervised machine learning algorithms to analyze patient data, identify patterns and classify records into two categories.

The project is implemented using Python in Google Colab with Scikit-learn.

**Note:** This project is developed for educational purposes only. It is not intended for actual medical diagnosis.

## 🎯 Objectives

- Understand and analyze the Heart Disease dataset.
- Perform data cleaning and exploratory data analysis (EDA).
- Handle missing values using imputation techniques.
- Encode categorical features and scale numerical features.
- Build and compare multiple classification algorithms.
- Evaluate model performance using different metrics.
- Save the trained machine learning model for future predictions.

## 📂 Dataset

**Dataset Name:** Heart Disease Dataset

**Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/45/heart+disease

The project uses the Cleveland subset of the UCI Heart Disease dataset.

The dataset contains 13 input features and one target variable.

### Features Description

| Feature | Description |
|---|---|
| age | Age of the patient |
| sex | Sex category |
| cp | Chest pain type |
| trestbps | Resting blood pressure |
| chol | Serum cholesterol |
| fbs | Fasting blood sugar |
| restecg | Resting ECG results |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina |
| oldpeak | ST depression |
| slope | Slope of peak exercise ST segment |
| ca | Number of major vessels |
| thal | Thalassemia category |

### Target Variable

The original target variable contains values from 0 to 4.

For this project, it is converted into binary classification:

- **0:** No Heart Disease
- **1:** Heart Disease (original target values 1–4)

## 🛠️ Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Fetch the dataset from the UCI repository.
3. Understand the dataset structure.
4. Check missing values and duplicate records.
5. Clean and convert data types.
6. Convert the original target into binary classes.
7. Perform Exploratory Data Analysis (EDA).
8. Separate numerical and categorical features.
9. Split the dataset into training and testing sets.
10. Perform data preprocessing using pipelines.
11. Train multiple classification algorithms.
12. Evaluate models using 5-fold stratified cross-validation.
13. Select a model based on cross-validation recall.
14. Evaluate the selected model on test data.
15. Save the trained model using Joblib.

## 🤖 Machine Learning Algorithms

The following classification algorithms are implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Support Vector Machine (SVM)

## 📊 Model Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- ROC Curve

These metrics help compare the performance of different classification algorithms.

## 🔄 Data Preprocessing

### Numerical Features
- Missing values are handled using median imputation.
- Features are standardized using StandardScaler.

### Categorical Features
- Missing values are handled using most-frequent imputation.
- Categorical variables are converted using OneHotEncoder.

ColumnTransformer and Pipeline are used to combine preprocessing steps and classification algorithms.

## 📈 Visualizations

The project includes:

- Heart disease class distribution.
- Age distribution histogram.
- Age versus heart disease box plot.
- Feature correlation heatmap.
- Classification model comparison chart.
- Confusion matrix.
- ROC curve.

## 💾 Model Saving

The trained machine learning pipeline is saved using Joblib.

**Model File:** `heart_disease_model.pkl`

The saved pipeline includes preprocessing steps and the trained classifier, allowing it to be reused for future predictions.

## 🚀 How to Run the Project

### Option 1: Google Colab

1. Open Google Colab: https://colab.research.google.com/
2. Upload the project notebook.
3. Run the notebook cells sequentially.
4. The dataset will be fetched from the UCI repository.
5. View the data analysis, model comparison and evaluation results.

### Option 2: Run Locally

Clone the repository:

```bash
git clone https://github.com/tushardeurmalle/heart_disease_prediction.git
```

Navigate to the project directory:

```bash
cd heart_disease_prediction
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn ucimlrepo joblib
```

Run the Jupyter Notebook:

```bash
jupyter notebook
```

## 📁 Project Structure

```text
heart_disease_prediction/
│
├── Heart_Disease_Prediction.ipynb
│
├── heart_disease_model.pkl
│
├── README.md
│
└── requirements.txt
```

## 🔮 Future Improvements

- Develop a web application using Streamlit.
- Add an interactive patient input form.
- Perform hyperparameter tuning.
- Explore additional classification algorithms.
- Improve model validation using larger and more diverse datasets.
- Investigate model explainability using feature importance and SHAP.

## 👨‍💻 Tushar Deurmalle

**Your Name**

GitHub: https://github.com/tushardeurmalle

## 📜 Disclaimer

This project is intended strictly for educational and research purposes. The model has not been clinically validated and must not be used for medical diagnosis, treatment or healthcare decisions.

---

⭐ If you find this project useful, consider giving the repository a star!
