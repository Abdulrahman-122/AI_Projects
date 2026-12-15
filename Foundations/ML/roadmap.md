### **Step 5. Scikit-learn foundations**

Day 5 · Approximately 5–7 hours

Learn in this order:

1. Estimator API: `fit()`, `predict()`, `transform()`.
    
2. `train_test_split`.
    
3. Data preprocessing.
    
4. `StandardScaler` and `MinMaxScaler`.
    
5. `Pipeline` and `ColumnTransformer`.
    
6. Cross-validation.
    
7. Model evaluation.
    
8. Hyperparameter tuning with `GridSearchCV` and `RandomizedSearchCV`.
    

**Small project: ML Training Pipeline**

Steps:

1. Load your security dataset.
    
2. Separate features and labels.
    
3. Split the data.
    
4. Build preprocessing pipelines.
    
5. Train a Logistic Regression model.
    
6. Evaluate it on unseen data.
    
7. Save the trained model using Joblib.
    
8. Load the model and predict a new observation.
    

Deliverable: `sklearn-training-pipeline`.

### **Step 6. Supervised Learning algorithms**

Days 6–7 · Approximately 10–14 hours

Learn these algorithms in this exact sequence:

|Order|Algorithm|What to understand|
|---|---|---|
|1|Linear Regression|MSE, coefficients, residuals|
|2|Polynomial Regression|Nonlinear relationships|
|3|Ridge Regression|L2 regularization|
|4|Lasso Regression|L1 regularization|
|5|Logistic Regression|Binary classification|
|6|K-Nearest Neighbors|Distance and neighbors|
|7|Decision Trees|Splitting, Gini, entropy|
|8|Random Forest|Bagging and ensemble learning|
|9|Gradient Boosting|Sequential boosting|
|10|XGBoost|Gradient-boosted trees|

Technologies:

- Scikit-learn.
    
- XGBoost.
    
- NumPy.
    
- Pandas.
    

**Small project A: Regression Prediction**

Predict server CPU utilization from historical workload features.

Steps:

1. Generate or collect server metrics.
    
2. Clean and preprocess the dataset.
    
3. Perform exploratory analysis.
    
4. Train Linear Regression.
    
5. Train Random Forest Regressor.
    
6. Train XGBoost Regressor.
    
7. Compare MAE, MSE and RMSE.
    
8. Save the best model.
    

**Small project B: Security Alert Classification**

1. Create or obtain a labeled security-alert dataset.
    
2. Engineer features such as failed logins, connection count, event severity and unusual traffic.
    
3. Train Logistic Regression.
    
4. Train Decision Tree.
    
5. Train Random Forest.
    
6. Train XGBoost.
    
7. Compare precision, recall and F1-score.
    
8. Analyze false positives and false negatives.
    

Deliverable: `ai-security-alert-classifier`.

### **Step 7. Unsupervised Learning**

Day 8 · Approximately 5–7 hours

Learn in this sequence:

1. K-Means clustering.
    
2. Hierarchical clustering.
    
3. DBSCAN.
    
4. Principal Component Analysis (PCA).
    
5. Isolation Forest.
    
6. One-Class SVM.
    

**Small project: Network Anomaly Detector**

Steps:

1. Collect network traffic features.
    
2. Clean and scale the features.
    
3. Apply PCA to reduce dimensionality.
    
4. Train Isolation Forest.
    
5. Detect unusual observations.
    
6. Visualize normal and anomalous traffic.
    
7. Investigate detected anomalies.
    

Deliverable: `network-anomaly-detection`.

### **Step 8. Model evaluation and optimization**

Day 9 · Approximately 5–7 hours

Learn:

1. Confusion matrix.
    
2. Accuracy.
    
3. Precision.
    
4. Recall.
    
5. F1-score.
    
6. ROC curve.
    
7. AUC.
    
8. Precision-recall curve.
    
9. Class imbalance.
    
10. Stratified sampling.
    
11. Cross-validation.
    
12. Threshold optimization.
    
13. Data leakage.
    
14. Overfitting and underfitting.
    

**Small project: AI Model Evaluation Laboratory**

Steps:

1. Take your security-alert classifier.
    
2. Evaluate it with a confusion matrix.
    
3. Calculate precision and recall.
    
4. Compare different classification thresholds.
    
5. Introduce an imbalanced dataset.
    
6. Compare class weighting with resampling.
    
7. Choose the model based on the actual security requirements.
    

### **Step 9. Feature Engineering**

Days 10–11 · Approximately 8–12 hours

Learn:

1. Numerical feature scaling.
    
2. Categorical encoding.
    
3. One-hot encoding.
    
4. Label encoding.
    
5. Feature selection.
    
6. Feature importance.
    
7. Outlier handling.
    
8. Missing-value imputation.
    
9. Feature extraction from timestamps.
    
10. Domain-specific feature engineering.
    

**Small project: Intelligent Security Feature Engineering**

Steps:

1. Start with raw security logs.
    
2. Extract features from timestamps.
    
3. Calculate failed-login rates.
    
4. Calculate unique destination IP counts.
    
5. Calculate event frequency over time windows.
    
6. Encode categorical features.
    
7. Scale numerical features.
    
8. Train XGBoost using the new features.
    
9. Compare performance against the original model.
    

Deliverable: `security-feature-engineering`.
