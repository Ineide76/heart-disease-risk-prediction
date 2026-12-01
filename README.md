# Heart Disease Risk Prediction

Binary classification of heart disease on the UCI Cleveland Heart Disease dataset (303 patients, 13 clinical features).

## Project Structure

```
heart-disease-risk-prediction/
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_model_evaluation.ipynb
│   └── 05_prediction.ipynb
├── data/
│   ├── heart_disease_raw.csv
│   ├── heart_disease_clean.csv
│   └── processed/
│       ├── train.csv
│       └── test.csv
├── models/
│   ├── preprocessor.joblib
│   └── heart_disease_model.joblib
├── reports/
│   ├── cv_results.csv
│   ├── metrics.json
│   ├── test_predictions.csv
│   └── figures/
├── requirements.txt
├── LICENSE
└── README.md
```

## Notebooks

Run them in order. Each notebook uses the files saved by the previous one.

### 01 Data Exploration
- Downloads the dataset from UCI and saves the raw data
- Finds missing values stored as `?` in `ca` and `thal` and converts them to NaN
- Converts the target from 0-4 to binary (0 = no disease, 1 = disease)
- Explores class balance, correlations, feature distributions by class, disease rate per category, and outliers
- Saves the cleaned data

### 02 Feature Engineering
- Groups features into numeric, binary and categorical
- Splits the data into stratified train (80%) and test (20%) sets
- Builds a preprocessing pipeline: median imputation and scaling for numeric features, one-hot encoding for categorical features
- Tests a log transform on skewed features (no improvement, so not used)
- Saves the train/test sets and the preprocessor

### 03 Model Training
- Compares Logistic Regression, KNN, SVM, Random Forest and Gradient Boosting with 5x5 repeated cross-validation
- Selects Logistic Regression (best ROC-AUC and easiest to interpret)
- Tunes the regularization strength `C` with grid search (best: C = 0.1, CV ROC-AUC 0.90)
- Saves the final model

### 04 Model Evaluation
- Evaluates the model on the held-out test set: ROC-AUC 0.96, accuracy 0.89, recall 0.93
- Shows the confusion matrix, ROC curve and classification report
- Lists actual vs predicted for every test patient and the misclassified cases
- Compares different decision thresholds
- Shows feature importance and model coefficients
- Saves metrics, predictions and figures

### 05 Prediction
- Loads the saved model and predicts disease risk for new patients
- Examples for a single patient, different risk profiles, a patient with missing values, and a batch from a CSV

## Results

### Model comparison (5x5 cross-validation on training set)

| Model | ROC-AUC | Accuracy |
|---|---|---|
| **Logistic Regression** | **0.894** | **0.826** |
| Random Forest | 0.885 | 0.801 |
| SVM | 0.881 | 0.818 |
| KNN | 0.875 | 0.816 |
| Gradient Boosting | 0.853 | 0.777 |

After tuning (C = 0.1), Logistic Regression reached a CV ROC-AUC of 0.901.

### Final model on test set (61 patients)

| Metric | Score |
|---|---|
| ROC-AUC | 0.961 |
| Accuracy | 0.885 |
| Precision | 0.839 |
| Recall | 0.929 |
| F1 | 0.881 |

- 54 of 61 patients classified correctly
- 26 of 28 disease cases detected, 2 missed, 5 false alarms
- Most important features: `ca` (number of major vessels), `cp` (chest pain type), `thal`, `oldpeak` and `thalach` (max heart rate)

The test set is small, so the cross-validation score (~0.90) is a more realistic estimate for new data.

<p align="center">
  <img src="reports/figures/roc_curve.png" width="380">
  <img src="reports/figures/confusion_matrix.png" width="350">
</p>

## Dataset

Janosi, A., Steinbrunn, W., Pfisterer, M., & Detrano, R. (1989). *Heart Disease* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C52P4X

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).


