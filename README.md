# Cyber Attack Data Analysis and Machine Learning

## Project Overview

This project analyzes a Cyber Attack Dataset using Python by performing **Exploratory Data Analysis (EDA)** and applying **Machine Learning** techniques. The project includes data loading, cleaning, statistical analysis, visualization, preprocessing, model training, model evaluation, and comparison to identify the best-performing classification algorithm for predicting cyber attack types.

---

## Objectives

- Load the dataset using Pandas
- Perform basic data cleaning
- Explore the dataset using summary statistics
- Create meaningful visualizations
- Extract insights from the data
- Preprocess the data for Machine Learning
- Train multiple Machine Learning classification models
- Compare model performance
- Identify the best-performing model
- Document the complete workflow using a Jupyter Notebook

---

## Dataset Information

The dataset contains network traffic information with the following features:

- duration
- src_bytes
- dst_bytes
- packet_count
- protocol
- failed_logins
- attack_type (Target Variable)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code
- Git & GitHub

---

## Project Workflow

### 1. Data Loading

- Loaded the Cyber Attack Dataset using Pandas.

### 2. Data Exploration

- Examined dataset dimensions
- Displayed column names
- Checked data types
- Generated summary statistics

### 3. Data Cleaning

- Checked for missing values
- Checked for duplicate records
- Removed duplicate records
- Verified data quality

### 4. Exploratory Data Analysis (EDA)

Created the following visualizations:

1. Attack Type Distribution
2. Protocol Distribution
3. Duration Distribution
4. Packet Count vs Source Bytes (Scatter Plot)

---

## Machine Learning

The dataset was preprocessed before training the models.

### Preprocessing

- Label Encoding for categorical variables
- Feature Selection
- Train-Test Split (80% Training, 20% Testing)

### Machine Learning Models Implemented

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)

### Model Evaluation

The models were evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix

The performance of all models was compared to identify the best-performing classifier.

---

## Results

The **Decision Tree Classifier** achieved the highest accuracy of **100% (1.0)** and was selected as the best-performing model for this dataset.

---

## Key Insights

- The dataset contains four attack categories: DDoS, PortScan, BruteForce, and Normal traffic.
- TCP and UDP protocols are distributed almost equally.
- Most network connections have relatively short durations.
- Machine Learning models successfully classified cyber attack types based on network traffic features.
- Among the evaluated models, the Decision Tree Classifier achieved the best performance.

---

## Conclusion

This project demonstrates the complete workflow of a Data Science and Machine Learning project, from data loading and preprocessing to visualization, model training, evaluation, and comparison. It strengthened practical knowledge of Exploratory Data Analysis (EDA), feature preprocessing, supervised machine learning, and model evaluation using Python.

---

## Future Scope

This project can be extended by:

- Applying additional Machine Learning algorithms
- Performing hyperparameter tuning
- Using cross-validation for improved evaluation
- Training Deep Learning models
- Deploying the best-performing model as a real-time cyber attack detection application

---

## Project Structure

```text
Cyber-Attack-Data-Analysis/
│
├── analysis.ipynb
├── cyber_attack_dataset.csv
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Author

**Shirivarshini A**