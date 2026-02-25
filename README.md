
# Yes Bank Stock Price Prediction
## Project Overview
This project focuses on predicting the monthly closing stock price of Yes Bank using historical data. Yes Bank has been a prominent player in the Indian financial sector, and this analysis aims to build a robust machine learning model to forecast stock trends despite high market volatility and extreme price fluctuations.


Dataset Description
The dataset consists of historical stock prices including:


Date: Monthly records from July 2005 to November 2020.



Open: The price at which the stock started trading for the month.



High: The highest price reached during the month.



Low: The lowest price reached during the month.



Close: The final price at which the stock traded for the month (Target Variable).


## Project Workflow
## 1. Data Preprocessing & Wrangling
Converted the Date column to a proper datetime format for time-series analysis.


Performed outlier treatment using the IQR Capping method to stabilize the model against extreme market spikes.


Verified that the dataset had no missing values or duplicate records.


Scaled numerical features using StandardScaler to ensure uniform contribution from all variables.


## 2. Exploratory Data Analysis (EDA)

Trend Analysis: Line charts revealed significant price drops and high volatility over time.



Correlation: A heatmap confirmed a near-perfect positive correlation (0.98 to 1.0) between Open, High, Low, and Close prices.



Distribution: Histograms showed the closing price has a right-skewed distribution.


## 3. Hypothesis Testing

T-Tests: Performed to check significant differences between Open/Close and High/Low prices.



Pearson Correlation: Confirmed a highly significant linear relationship between independent variables and the target.


## 4. Machine Learning Implementation
Three regression models were trained and evaluated:


Model	R2
Score	MSE	RMSE
Linear Regression	0.9913	72.52	8.51
Random Forest Regressor	0.9806	7.83 	12.69
Gradient Boosting Regressor	0.9809	158.59	12.59

## Final Conclusion
The Linear Regression model was selected as the final prediction model because it achieved the highest R 

score and the lowest error metrics. This model effectively identifies risk patterns and provides a reliable tool for forecasting, helping investors make data-driven decisions in unstable market conditions.


## Technologies Used

## Python 


## Libraries: 
Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Scip
