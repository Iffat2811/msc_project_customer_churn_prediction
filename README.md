# Customer Churn Prediction: A Comparative Evaluation of Random Forest, ANN, Logistic Regression and XGBoost

**MSc Data Analytics Final Project (COMP11117)**

**Student:** Iffat Islam Rafi (Banner ID: B01816535)

**Institution:** University of the West of Scotland

**Supervisor:** Professor Michael Lin

## Project Overview

This repository contains the computing artefact for an MSc Data Analytics dissertation comparing four supervised classification families—**Random Forest (RF)**, **Multilayer Perceptron Artificial Neural Network (ANN)**, **Logistic Regression (LR)**, and **XGBoost**—on the **IBM Telco Customer Churn** dataset (7,043 records, 33 columns, 26.54% churn).

All models are evaluated under a unified, leak-free experimental pipeline across three stages:

1. **Stage 1 (Baseline):** Default configurations at the standard `0.50` decision threshold.

2. **Stage 2 (Recall-Oriented Tuning):** 5-fold stratified `RandomizedSearchCV` optimising recall.

3. **Stage 3 (Threshold Adjustment):** Model-specific probability thresholds selected from training out-of-fold (OOF) predictions by maximising F1-score.

Model behaviour is further interpreted using Random Forest impurity importance, Random Forest SHAP (`TreeExplainer`), and ANN permutation importance.

## Repository Contents

* `msc_project_customer_churn_prediction.ipynb` — Complete Google Colab / Jupyter notebook containing EDA, preprocessing, three-stage modelling, evaluation, and explainability code.

* `Telco_customer_churn.xlsx` — IBM Telco Customer Churn dataset (7,043 rows × 33 columns).

* `README.md` — Setup, execution, and reproducibility instructions.

## How to Run and Evaluate

### Option 1: Google Colab (Recommended)

1. Download `msc_project_customer_churn_prediction.ipynb` and `Telco_customer_churn.xlsx` from this repository.

2. Upload both files to your Google Drive (or directly to the Colab session storage).

3. Open `msc_project_customer_churn_prediction.ipynb` in [Google Colab](https://colab.research.google.com/).

4. Update the dataset file path in the data-loading cell if your folder path differs from `/content/drive/MyDrive/Iffat MSC Project/Telco_customer_churn.xlsx`.

5. Click **Runtime → Run all** to reproduce all tables, confusion matrices, ROC curves, and SHAP/feature-importance plots.

### Option 2: Local Python / Jupyter Environment

1. Clone this repository:

   ```bash
   git clone https://github.com/Iffat2811/msc_project_customer_churn_prediction.git
   cd msc_project_customer_churn_prediction
   ```

2. Install required dependencies (Python 3.10+ recommended):

   ```bash
   pip install pandas numpy scikit-learn xgboost==3.4.1 shap matplotlib seaborn scipy openpyxl jupyter
   ```

3. Launch Jupyter Notebook, open `msc_project_customer_churn_prediction.ipynb`, update the Excel file path to `Telco_customer_churn.xlsx`, and run all cells sequentially.

## Summary of Key Results (Stage 3: Threshold-Adjusted Test Set, n = 1,409)

| Model | Selected Threshold | Accuracy | Precision | Recall | F1-score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Random Forest** | 0.55 | 0.7622 | 0.5386 | 0.7273 | 0.6189 | 0.8479 |
| **ANN (MLP)** | 0.35 | **0.7807** | **0.5687** | 0.7193 | **0.6352** | 0.8508 |
| **Logistic Regression** | 0.60 | 0.7757 | 0.5604 | 0.7193 | 0.6300 | 0.8479 |
| **XGBoost** | 0.60 | 0.7551 | 0.5258 | **0.7914** | 0.6318 | **0.8563** |

*Reproducibility note: `random_state=42` is fixed across the 80:20 stratified split, 5-fold cross-validation, baseline models, randomised searches, and permutation importance. Tested with XGBoost `3.4.1`.*

## Dataset Attribution

* **Original Source:** IBM Samples Team (2019), *Telco Customer Churn (11.1.3+)*, IBM Community.

* **Kaggle Distribution:** `yeanzc`, *Telco Customer Churn: IBM Dataset*, available at: https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset