# Week 2: Data Preparation & Preprocessing — Beauty & Wellness Customer Retention

This repository contains the Week 2 deliverable for my Data Science Internship, focused on cleaning, encoding, scaling, and splitting a Beauty & Wellness D2C customer retention dataset for machine learning.

## Google Colab Notebook
- [Open in Google Colab](https://colab.research.google.com/drive/1KPZ43UsqdzLcXSJbQ4yUAMxh1Aih3wiI?usp=sharing)

## Files Included
- `Week2_Data_Preparation.ipynb` – Python notebook covering dataset generation (500 rows), missing-value imputation, One-Hot Encoding, StandardScaler standardization, and stratified 80/20 train/test splitting.
- `Week2_Data_Preparation_Report-v3.docx` – Final submission report with one-line step explanations, why we test on unseen data, top 5 features, full code, and Colab output screenshots.

## Data Preparation Steps
1. **Missing Values:** Imputed numerical columns (`customer_age`, `first_order_value`, `review_rating`) with the median to avoid outlier bias, and filled missing `skin_type` values with the mode.
2. **Encoding:** Converted categorical columns (`skin_type`, `product_category`, `acquisition_channel`) into binary 0/1 columns using One-Hot Encoding (`pd.get_dummies`).
3. **Scaling:** Standardized all continuous numerical features using `StandardScaler` (mean = 0, standard deviation = 1).
4. **Train/Test Split (80/20):** Split the dataset using stratified sampling into `X_train (400, 16)` and `X_test (100, 16)` so model generalization can be evaluated honestly on unseen customer data.

## Top 5 Most Important Features
1. `days_since_last_order` – Skincare products follow a 30–60 day repurchase cycle; long gaps signal high churn risk.
2. `review_rating` – First-product satisfaction directly drives brand trust and repeat purchases.
3. `first_order_value` – Higher initial spend indicates stronger intent to build a skincare routine.
4. `email_open_rate` – Engagement with post-purchase and restock emails signals ongoing interest.
5. `support_tickets` – Frequent complaints or product/delivery issues push first-time buyers toward competitors.

## Tools & Libraries
- Python 3
- Google Colab
- Pandas, NumPy, Scikit-learn
