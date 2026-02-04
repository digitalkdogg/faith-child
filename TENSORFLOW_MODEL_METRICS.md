# TensorFlow Prediction Model: Metrics and Weights

## Overview

This document outlines the metrics and models used to generate a 1-year stock price prediction in the `predict_tensorflow.py` script. The prediction is a result of combining two different models: a simple neural network and a linear regression model.

## Input Data

The prediction models use the following metrics:

*   **Closing Price**: The historical closing price of the stock. Used by both the Neural Network and the Linear Regression model.
*   **RSI (Relative Strength Index)**: A momentum indicator that measures the speed and change of price movements. Used only by the Neural Network.
*   **P/E Ratio (Price-to-Earnings Ratio)**: A valuation metric that compares a company's share price to its earnings per share. Used only by the Neural Network.
*   **P/B Ratio (Price-to-Book Ratio)**: A valuation metric that compares a company's market capitalization to its book value. Used only by the Neural Network.

## Prediction Models

Two distinct models are used to predict the future stock price. The final prediction is an average of the outputs of these two models.

### 1. Feedforward Neural Network (50% weight)

This model is a simple **feedforward neural network** with two dense layers.

*   **Input**: A sequence of the last 20 days of scaled data for the four features: Closing Price, RSI, P/E Ratio, and P/B Ratio.
*   **Architecture**:
    *   A dense layer with 10 neurons and a ReLU activation function.
    *   A final dense layer with a single neuron to output the prediction.
*   **Prediction Process**:
    1.  The model is trained to predict the next day's closing price based on the four features from the previous 20 days.
    2.  A 30-day trend is calculated from the historical closing prices.
    3.  The model predicts the next day's price, and this prediction is then combined with the trend to produce a yearly forecast.

### 2. Linear Regression Model (50% weight)

A standard linear regression model is also used to provide a price prediction.

*   **Input**: The entire history of closing prices.
*   **Architecture**: A simple linear regression model from `scikit-learn`.
*   **Prediction Process**:
    1.  The model fits a straight line to the historical closing prices over time.
    2.  This line is then used to project the price 252 trading days (approximately one year) into the future.

## Final Prediction

The final 1-year price prediction is a simple, equally-weighted average of the outputs from the two models:

**Final Prediction = (Neural Network Prediction + Linear Regression Prediction) / 2**

This means each model contributes **50%** to the final predicted price.

## Conclusion

The TensorFlow prediction model is an ensemble of a multi-feature neural network and a single-feature linear regression model. The neural network captures more complex patterns using a combination of price, momentum, and valuation metrics, while the linear regression model provides a simple trend-based forecast. The final prediction is a balance of these two approaches.
