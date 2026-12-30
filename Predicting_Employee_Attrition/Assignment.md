# Machine Learning Classification Task: Employee Attrition Prediction

## Objective

Build and evaluate machine learning models to predict whether an employee is likely to leave the company (`Attrition`) using the provided **IBM HR Analytics Employee Attrition** dataset.

Dataset:
`WA_Fn-UseC_-HR-Employee-Attrition.csv`

---

# Requirements

You are required to build **two classification models**:

1. Logistic Regression
2. A Tree-Based Models:
   - Decision Tree, Random Forest, Extra Trees,and Gradient Boosting

Your implementation **must** use:

- `sklearn.pipeline.Pipeline`
- `GridSearchCV`
- Cross Validation

Failure to use these components will result in an incomplete solution.

---

# Tasks

## 1. Load and Explore the Dataset

- Load the dataset using pandas.
- Display:
  - Dataset shape
  - Data types
  - Missing values
  - Target distribution (`Attrition`)
- Briefly summarize your observations.

---

## 2. Data Preprocessing

Prepare the dataset for machine learning.

Suggested preprocessing includes:

- Separating features and target
- Encoding categorical variables
- Scaling numerical features where appropriate

Implement preprocessing inside a **Scikit-Learn Pipeline**.

> Do **not** preprocess the entire dataset before training. The preprocessing must be part of the pipeline.

---

## 3. Train-Test Split

Split the dataset into:

- Training set
- Testing set

Use a fixed `random_state` for reproducibility.

---

## 4. Build Machine Learning Pipelines

Create two independent pipelines.

### Pipeline 1

- Preprocessing
- Logistic Regression

### Pipeline 2,3 & 4

- Preprocessing
- Tree-Based Classifier

Each pipeline should contain every preprocessing step followed by the classifier.

---

## 5. Hyperparameter Tuning

Use **GridSearchCV** to tune each model.

Examples of hyperparameters include:

### Logistic Regression

- Regularization strength (`C`)
- Penalty
- Solver

### Tree-Based Model

Depending on the chosen model, tune parameters such as:

- Maximum depth
- Minimum samples split
- Minimum samples leaf
- Number of estimators (if applicable)

Choose reasonable search ranges.

---

## 6. Cross Validation

Use cross validation during hyperparameter tuning.

Report:

- Cross-validation strategy
- Number of folds
- Best cross-validation score

---

## 7. Model Evaluation

Evaluate the best model from each Grid Search on the test set.

Report appropriate classification metrics, such as:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC (if applicable)
- Confusion Matrix

Briefly interpret the results.

---

## 8. Model Comparison

Compare both models by discussing:

- Overall performance
- Strengths and weaknesses
- Which model generalizes better
- Which model you would recommend for predicting employee attrition

Support your conclusion using the evaluation metrics.

---

# Deliverables

Your notebook should include:

- Clear markdown explanations
- Well-organized code
- Two Scikit-Learn Pipelines
- Hyperparameter tuning with GridSearchCV
- Cross-validation results
- Final evaluation on the test set
- A comparison and discussion of the two models

---

# Libraries

You may use:

- pandas
- numpy
- matplotlib
- scikit-learn

---

# Constraints

Your solution **must** satisfy all of the following:

- Use **Scikit-Learn Pipeline**
- Use **GridSearchCV**
- Use **Cross Validation**
- Train **one Logistic Regression model**
- Train **one Tree-Based classification model**
- Evaluate both models on a held-out test set
- Compare the final models with a justified conclusion

We
