# Melbourne Housing Price Prediction



## Overview



This project aims to predict residential property prices in Melbourne, Australia, using machine learning techniques.



The project compares two regression models:

* Linear Regression
* Random Forest Regressor



The objective is to analyze the housing dataset, preprocess the data, train predictive models, and evaluate their performance.



## Dataset



* Dataset: Melbourne Housing Market
* Original observations: 34,857
* Original features: 21
* Period: 2016-2018
* Target variable: Price



## Project Workflow



1\. Data exploration and understanding

2\. Duplicate removal and feature selection

3\. Missing value handling

4\. Outlier detection and treatment

5\. Data preprocessing and train-test splitting

6\. Model training and hyperparameter tuning

7\. Model evaluation and comparison



## Data Preprocessing



* Removed duplicate observations.
* Removed irrelevant and highly incomplete features.
* Removed observations with missing target values.
* Imputed numerical missing values using the median.
* Imputed categorical missing values using the mode.
* Applied One-Hot Encoding to categorical features.
* Applied numerical standardization where appropriate.
* Used log1p transformations to reduce the skewness of selected variables.



## Models



### Linear Regression



Used as a baseline regression model.



### Random Forest Regressor



Used to capture nonlinear relationships between property characteristics and prices.



Hyperparameter tuning was performed using GridSearchCV with 3-fold cross-validation.



## Results



| Metric | Linear Regression | Random Forest |

|---|---:|---:|

| RÂ² | 0.7063 | 0.7760 |

| MAE | 195,834 | 166,459 |

| MSE | 1.2226 × 10^11 | 9.3271 × 10^10 |

| RMSE | 349,660 | 305,403 |

| MAPE | 17.71% | 14.86% |



Random Forest achieved better performance across all five evaluation metrics.



## Limitations and Future Improvements



* Use a temporal train-test split to simulate future price prediction.
* Improve predictions for high-priced properties.
* Explore additional regression algorithms.
* Investigate the impact of additional property features.



## Technologies



* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn



## Author



**Khadija Mousaid**



Data Science and Computer Engineering Student

