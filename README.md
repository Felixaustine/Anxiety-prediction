# Anxiety Prevalence Prediction Using Random Forest
# Project Overview
This project explores anxiety prevalence across countries using machine learning. We used a Random Forest model to predict anxiety prevalence based on other mental health conditions and year, aiming to uncover patterns that can inform public health strategies and resource allocation.
# Dataset
The dataset contains country-level mental health prevalence data, including bipolar disorders, eating disorders, schizophrenia, depressive disorders, and year. Each row represents a country in a given year, and the data was preprocessed to handle missing values and standardize features for model training.
# Methodology
We trained a Random Forest Regressor to predict anxiety prevalence using the other mental health indicators as input features. The process involved splitting the data into training and testing sets, fitting the model, evaluating predictions, and analyzing feature importance to understand which factors most influence anxiety prevalence.
# Results & Visualizations
The model generates predictions of anxiety prevalence and produces feature importance visualizations to highlight the key drivers. These plots make it easy to see which mental health conditions are most strongly associated with higher anxiety prevalence in different countries.
# Feature Importance Interpretation
Bipolar disorder prevalence was found to be the strongest predictor, followed by eating disorders, while schizophrenia and depressive disorders had moderate influence. Year had minimal impact, suggesting that cross-sectional differences between countries are more important than temporal trends in predicting anxiety prevalence.
# Ethical Considerations
This project is intended to provide public health insights and should be interpreted carefully. The results highlight correlations, not causation, and should not be used to stigmatize countries or individuals.
# Future Work
Future improvements include incorporating more mental health indicators, comparing the Random Forest model with other machine learning approaches, and adding interactive dashboards for more engaging data exploration.
