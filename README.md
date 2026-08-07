# 🏠 UK House Price Prediction
![Python](https://img.shields.io/badge/Python-3.12-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
> **Final Year Dissertation (75%)**  
> First-Class BSc Mathematics & Statistics Dissertation investigating UK residential property price prediction using statistical modelling and machine learning.
Predicting residential property prices across England and Wales using statistical modelling and machine learning.

---

## Project Overview
<img width="408" height="272" alt="image" src="https://github.com/user-attachments/assets/e3662d00-f4f1-4059-b104-942133ddc943" />

This project develops a predictive machine learning pipeline using over **1.2 million residential property transactions** from HM Land Registry.

The aim was to investigate how structural, socioeconomic and geographical factors influence house prices while comparing multiple predictive modelling techniques.

The project combines property transaction data with neighbourhood deprivation, crime statistics and transport accessibility to produce predictive models capable of explaining a large proportion of variation in UK house prices.

---

## Key Highlights

- Analysed over **1.2 million** UK property transactions
- Combined five national datasets into a single modelling dataset
- Built an end-to-end data cleaning and feature engineering pipeline
- Compared Multiple Linear Regression, Ridge Regression and Random Forest models
- Applied feature engineering including logarithmic transformations and interaction terms
- Evaluated model performance using R², RMSE and MAE

---

## Research Questions

This project investigated:

- Can neighbourhood characteristics explain over 70% of UK house price variation?
- Does deprivation change the impact of crime on house prices?
- Do machine learning models outperform traditional regression methods?

---

## Dataset

The final analytical dataset was created by merging multiple UK open datasets including:

- HM Land Registry Price Paid Data
- Office for National Statistics Postcode Directory
- Index of Multiple Deprivation (IMD)
- Office for National Statistics Crime Data
- Office of Rail and Road Station Locations

The final dataset contains over **1.2 million residential property sales** covering England and Wales between 2000 and 2024.

---

## Feature Engineering
<img width="514" height="318" alt="image" src="https://github.com/user-attachments/assets/d9c73c95-f69b-4b61-9d15-e4c26b92e928" />
<img width="1146" height="542" alt="image" src="https://github.com/user-attachments/assets/4ba522bd-13d8-4cb9-a820-fa419cea546e" />

Several additional features were engineered before modelling including:

- Log transformed sale price
- Log transformed crime rate
- Distance to nearest railway station
- Squared distance term
- Crime × IMD interaction term
- Property type dummy variables
- Regional dummy variables
- Year dummy variables

---

## Machine Learning Models

The following models were developed and evaluated:

- Multiple Linear Regression (OLS)
- Ridge Regression
- Random Forest Regression

Models were evaluated using an 80/20 train-test split.

---

## Model Performance
<img width="1146" height="542" alt="image" src="https://github.com/user-attachments/assets/65c3c96e-5bd1-4808-9e36-8d388913b0fe" />
<img width="644" height="318" alt="image" src="https://github.com/user-attachments/assets/f68cb3f9-f5e5-46b1-8234-846e8af88490" />

| Metric | Best Model |
|---------|-----------:|
| Test R² | 0.76 |
| RMSE | 0.39 |
| MAE | 0.21 |

Random Forest produced the strongest predictive performance while Ridge Regression improved upon the standard linear regression baseline.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Statsmodels
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Git
- GitHub

---

## Repository Structure

```
data/
images/
results/
README.md
```

---

## Future Improvements

Potential future work includes:

- XGBoost implementation
- Hyperparameter optimisation
- Additional macroeconomic variables
- Spatial modelling techniques
- Time-series forecasting

---

## Author

**Joshua Djangmah**

BSc (Hons) Mathematics & Statistics

University of West London
