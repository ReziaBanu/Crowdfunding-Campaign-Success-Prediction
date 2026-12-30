# Crowdfunding Campaign Success Prediction

## Project Overview

Crowdfunding platforms allow individuals and organizations to raise funds for projects in different categories, such as technology, education, healthcare, and creative arts. However, not every campaign achieves its funding goal.

This project focuses on building Machine Learning classification models to predict whether a crowdfunding campaign will be **Successful or Unsuccessful** based on the available campaign information.

The project involves data exploration, preprocessing, feature selection, model building, evaluation, cross-validation, and hyperparameter tuning to identify the best-performing classification model.

## Problem Statement

Crowdfunding platforms host thousands of campaigns, but their success depends on several factors, including funding goals, campaign duration, category, location, and other campaign characteristics.

The objective of this project is to analyze crowdfunding campaign data and develop machine learning models that can predict campaign success and support better decision-making.

## Dataset

**Dataset Source:** [Crowdfunding Dataset – GitHub](https://raw.githubusercontent.com/GeethaGunasekaran1/Dataset_rep/refs/heads/main/crowdfunding.csv)

The dataset contains campaign-related information, including numerical and categorical features.

The dataset is used to:
- Understand campaign characteristics.
- Identify relevant features influencing campaign outcomes.
- Predict campaign success or failure.

## Technologies and Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- VS Code
- Git and GitHub

## Project Workflow

### 1. Data Loading and Exploration
- Import the required Python libraries.
- Load the dataset using Pandas.
- Examine the first and last few records.
- Check dataset shape, column names, and data types.
- Identify missing values and duplicate records.
- Perform statistical analysis.

### 2. Data Preprocessing
- Handle missing values.
- Remove duplicate records.
- Separate numerical and categorical features.
- Apply appropriate feature scaling.
- Encode categorical variables using One-Hot Encoding.
- Prepare the independent and dependent variables.

### 3. Feature Selection
- Identify relevant features for predicting campaign outcomes.
- Separate input features (X) and target variable (y).
- Check feature relationships and avoid target leakage.

### 4. Train-Test Split
- Divide the dataset into training and testing sets.
- Use the training dataset to build models.
- Use the testing dataset to evaluate model performance.

### 5. Machine Learning Model Building

The following classification algorithms are implemented separately:

1. Random Forest Classifier
2. K-Nearest Neighbors (KNN)
3. Decision Tree Classifier
4. Gaussian Naive Bayes
5. Support Vector Machine (SVM)

### 6. Model Evaluation

Each model is evaluated using:

- Accuracy Score
- Precision Score
- Recall Score
- F1 Score
- Confusion Matrix
- Classification Report

The predictions are compared with the actual campaign outcomes to understand model performance.

### 7. Cross-Validation

Cross-validation is performed to assess model consistency and evaluate how well the models generalize to unseen data.

### 8. Hyperparameter Tuning

GridSearchCV is used to identify suitable hyperparameter combinations and improve model performance.

Hyperparameter tuning is performed for:

- Random Forest
- K-Nearest Neighbors
- Decision Tree
- Gaussian Naive Bayes
- Support Vector Machine

### 9. Model Comparison

The performance of all five classification models is compared using their evaluation scores to identify the most suitable model for predicting crowdfunding campaign success.

## Expected Outcome

The project aims to:

- Predict whether a crowdfunding campaign will be successful or unsuccessful.
- Understand the factors associated with campaign outcomes.
- Compare the performance of different classification algorithms.
- Identify the best-performing model based on evaluation results.
- Improve model performance through hyperparameter tuning.

## Project Folder Structure

```text
Crowdfunding_Campaign_Prediction/
│
├── Crowdfunding_Campaign_Prediction.ipynb
├── crowdfunding.csv
├── README.md
└── requirements.txt
```

*Note: Update the notebook filename or folder structure if your actual GitHub repository uses different names.*

## How to Run the Project

**Step 1: Clone the repository**

```bash
git clone <your-github-repository-url>
```

**Step 2: Navigate to the project folder**

```bash
cd Crowdfunding_Campaign_Prediction
```

**Step 3: Install the required libraries**

```bash
pip install -r requirements.txt
```

**Step 4: Open the notebook**

Open `Crowdfunding_Campaign_Prediction.ipynb` using VS Code or Jupyter Notebook.

**Step 5: Run the notebook**

Execute the cells sequentially to perform data preprocessing, model training, evaluation, cross-validation, and hyperparameter tuning.

## Conclusion

This project demonstrates the application of supervised Machine Learning classification algorithms to predict crowdfunding campaign outcomes.

By implementing and comparing five different classification models, performing cross-validation, and applying hyperparameter tuning, the project aims to identify a suitable model for predicting campaign success.

The results provide insights into the predictive performance of different algorithms and demonstrate how Machine Learning can support data-driven decisions in crowdfunding platforms.
