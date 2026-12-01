# Early Diabetes Risk Prediction

## Project Overview

Early Diabetes Risk Prediction is a Big Data and Machine Learning project that aims to identify potential diabetes cases using clinical and demographic data.

The project uses **Apache Spark (PySpark)** for data processing and machine learning. Three classification algorithms — Logistic Regression, Random Forest, and Decision Tree — are implemented and evaluated to identify the best-performing prediction model.

The main goal is to explore diabetes-related symptoms, analyze important features, and develop a predictive model that can support early diabetes risk assessment.

## Objectives

- Build a data processing workflow using PySpark.
- Perform Exploratory Data Analysis (EDA) on clinical data.
- Clean and preprocess the dataset.
- Train and evaluate multiple machine learning models.
- Compare model performance using classification metrics.
- Identify the most influential features associated with diabetes prediction.

## Technologies & Tools Used

- **Programming Language:** Python
- **Big Data Processing:** Apache Spark (PySpark)
- **Machine Learning:** Spark MLlib
- **Data Processing:** PySpark DataFrames
- **Data Preprocessing:** StringIndexer, VectorAssembler
- **Models:** Logistic Regression, Random Forest, Decision Tree
- **Environment:** Google Colab / Jupyter Notebook
- **Dataset:** CSV

## Dataset Information

The project uses the Early Stage Diabetes Risk Prediction dataset.

| Property | Description |
|---|---|
| Total Records | 520 |
| Total Columns | 17 |
| Input Features | 16 |
| Target Variable | Class |
| Positive Cases | 320 |
| Negative Cases | 200 |
| Missing Values | 0 |

The dataset contains demographic information and diabetes-related symptoms, including:

- Age
- Gender
- Polyuria
- Polydipsia
- Sudden Weight Loss
- Weakness
- Polyphagia
- Genital Thrush
- Visual Blurring
- Itching
- Irritability
- Delayed Healing
- Partial Paresis
- Muscle Stiffness
- Alopecia
- Obesity

**Target Variable:** 
- Positive — Diabetic
- Negative — Non-Diabetic

## Project Workflow

1. **Data Loading:** Imported the diabetes dataset into a PySpark DataFrame.
2. **Exploratory Data Analysis:** Analyzed class distribution, gender distribution, age groups, and symptom relationships.
3. **Data Cleaning:** Removed duplicate records and handled missing values.
4. **Feature Engineering:** Converted categorical variables into numerical representations using StringIndexer.
5. **Feature Assembly:** Combined input features using VectorAssembler.
6. **Model Training:** Trained three classification algorithms using PySpark MLlib.
7. **Model Evaluation:** Evaluated models using Accuracy, Precision, Recall, F1 Score, Sensitivity, and Specificity.
8. **Feature Importance:** Identified important prediction features using Random Forest.
9. **Prediction Export:** Saved prediction results as CSV output.

## Machine Learning Models

The following models were implemented:

- Logistic Regression
- Random Forest Classifier
- Decision Tree Classifier

## Model Performance

The models were evaluated and compared using multiple classification metrics.

| Evaluation Metric | Logistic Regression | Random Forest | Decision Tree |
|---|---:|---:|---:|
| Accuracy | 83.33% | 86.11% | 83.33% |
| Precision | 84.16% | 86.00% | 83.33% |
| Recall | 83.33% | 86.11% | 83.33% |
| F1 Score | 82.48% | 85.98% | 83.33% |
| Sensitivity | 95.65% | 91.30% | 86.96% |
| Specificity | 61.54% | 76.92% | 76.92% |

### Best Performing Model

**Random Forest Classifier**

- Accuracy: 86.11%
- F1 Score: 85.98%
- Precision: 86.00%

Random Forest achieved the highest overall accuracy and F1 score among the three evaluated models.

## Feature Importance

Random Forest feature importance analysis identified the following as the top three influential features:

1. Polydipsia — 20.19%
2. Polyuria — 18.70%
3. Age — 10.55%

These features showed the highest importance scores in the model's prediction process.

## Project Structure

```text
Early-Diabetes-Risk-Prediction/
│
├── diabetes.ipynb
│
├── diabetes_data_upload.csv
│
├── Early Diabetes Prediction.docx
│
└── README.md
```

## Installation & Execution

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Early-Diabetes-Risk-Prediction
```

### 3. Install PySpark

```bash
pip install pyspark
```

### 4. Run the Notebook

Open `diabetes.ipynb` using Jupyter Notebook or Google Colab.

Make sure the dataset `diabetes_data_upload.csv` is available at the path specified in the notebook.

Run the notebook cells to perform data processing, model training, evaluation, and prediction.

## Key Outcomes

- Successfully processed a clinical dataset containing 520 patient records.
- Performed exploratory data analysis to understand diabetes-related patterns.
- Implemented and compared three machine learning classification models.
- Identified Random Forest as the best-performing model based on F1 Score.
- Identified Polydipsia and Polyuria as the most influential features.
- Generated and exported diabetes prediction results.

## Disclaimer

This project is developed for academic and educational purposes. The prediction models are not intended to replace professional medical diagnosis or clinical judgment.

## Project Information

**Project Title:** Early Diabetes Risk Prediction  
**Course:** Big Data and Cloud Computing  
**Course Code:** DSA5007  
**Institution:** East West University

**Developed as a collaborative academic project.**
