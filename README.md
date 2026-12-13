# Food Delivery Time Analysis & Prediction

**Live demo:** [Streamlit app](https://food-delivery-hpldksuoakkdmqmmrsfu33.streamlit.app/)

What really affects food delivery time? This project analyzes three Kaggle food-delivery datasets, finds the most influential factors, and quantifies how much each one matters. It was built across two course projects: **EDA and regression modeling** (CMSE830, inside streamlit_app.py and Mid-termProject.ipynb) and **optimization of the models** (CMSE 831 final project).

## Contents

- Data cleaning and imputation notebooks
- Exploratory data analysis (EDA) with visualizations, such as correlation heatmaps
- Linear regression models and feature engineering
- Model evaluation
- Optimization methods for training the regression model (CMSE 831 files)
- An interactive Streamlit app for "what-if" delivery time predictions

## Datasets

| File | Description | Size |
|---|---|---|
| `NYC_food_order.csv` | Food orders in New York City: order timestamp, delivery location, etc. | ~1,900 rows |
| `Food_Delivery_Times.csv` | Location not specified; likely a non-major city with lighter traffic than NYC. Contains order, pick-up and delivery times, distances, and other delivery features. | ~1,000 rows |
| `India_Food_Delivery.csv` | Collected exclusively in India. The largest and most complex dataset, and the focus of the end-of-semester project. | 44,000+ rows |

All three come from Kaggle and are large and detailed enough to support meaningful modeling.

## Preprocessing

- Filled missing values with imputation. Correlations stayed weak both before and after imputation, so imputation did not change the correlation structure in a meaningful way.
- Converted data types (dates, numeric columns).
- Removed duplicate and erroneous rows, and used absolute values for columns with sign errors.
- Dropped columns not needed for analysis (e.g. customer ID, order ID).
- Normalized or scaled features where needed.

## Research Questions

1. Which features influence delivery time the most? (distance, traffic, preparation time, courier experience, weather, etc.)
2. Is distance the strongest predictor of delivery time? Intuitively it should be, but is that true in these datasets?
3. How do other factors (traffic, time of day, weather, courier experience) affect delivery time, and how strongly are they correlated with it?

## Key Findings

### NYC and Food_Delivery_Times datasets (mid-term)

- **Distance is the strongest predictor.** It consistently has the highest correlation with delivery time, while traffic, weather and courier experience show weak or inconsistent correlations.
- **Other features add little.** After accounting for distance, extra variables explain very little additional variation.
- **Interactive app.** The Streamlit app lets users change distance, time of day and other inputs, and see the predicted delivery time.
- **Implication:** reducing distance (e.g. assigning orders to closer couriers, better routing) would likely give the biggest gains. Traffic-aware routing and courier training would help more modestly.

### India dataset (end of semester)

- **Distance is not the strongest predictor here. Traffic condition has the biggest impact.**
- Traffic is not overwhelmingly dominant, though. Other factors still matter.
- **Weather matters:** sunny weather reduces delivery time by about 4 to 7 minutes.
- The combined effect of weather and distance is weak. The individual factors matter more than their interaction.

## Optimization (CMSE 831)

For the India dataset, the regression model is trained by minimizing the mean squared error, f(w) = ½ MSE, on standardized features with an 80/20 train/test split. We compared several optimization methods:

| Method | Iterations |
|---|---|
| Gradient descent (fixed step) | 242 |
| Gradient descent (exact line search) | 112 |
| Conjugate gradient | 18 |
| BFGS | 18 |
| Newton's method | 1 |
| Closed form (normal equations / QR / SVD) | direct solution |

All methods reach the same test performance (R² ≈ 0.60, RMSE ≈ 5.94 min, MAE ≈ 4.71 min). The difference is how fast they get there, which is what the optimization analysis focuses on. See the CMSE 831 notebook for the full comparison.

## Conclusion

Delivery time is shaped by many factors. The most influential were **distance, traffic condition, delivery ratings and weather**. Others that might intuitively matter, such as restaurant ratings, order cost, food preparation time, courier experience, vehicle condition and vehicle type, had limited explanatory power in this data.

Which factor matters most depends on the dataset: distance dominates in the smaller datasets, while traffic leads in the India data. More complex models with more features may give diminishing returns, depending on data quality and resolution.

## Repository Guide

- **EDA and modeling:** the main notebooks and the Streamlit app files
- **Optimization:** the files named `CMSE831`

## Run Locally

```bash
pip install pandas numpy scikit-learn matplotlib seaborn streamlit
streamlit run app.py
```

Replace `app.py` with the actual Streamlit script name in this repo.
