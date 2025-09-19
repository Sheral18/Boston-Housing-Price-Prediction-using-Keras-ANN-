# Boston-Housing-Price-Prediction-using-Keras-ANN-
This project demonstrates how to use an Artificial Neural Network (ANN) with Keras to predict housing prices from the Boston Housing dataset.


🏠 Boston Housing Price Prediction with Keras (ANN)
📌 Project Overview

This project demonstrates how to use an Artificial Neural Network (ANN) built with Keras to predict housing prices from the classic Boston Housing dataset.

The dataset includes various socio-economic and geographical features (e.g., crime rate, average number of rooms, accessibility to highways, property tax rate), and the target variable is the median value of owner-occupied homes.

This project shows how deep learning can be applied to regression tasks beyond traditional classification problems.

🚀 Workflow
1. Data Preprocessing

Load the Boston Housing dataset from Keras.

Normalize features to improve training stability.

Split into training and testing sets.

2. Model Architecture (Keras ANN)

Input Layer → features from the dataset.

Hidden Layers → Dense layers with ReLU activation.

Output Layer → Single neuron (predicting continuous price).

3. Model Compilation

Loss Function: Mean Squared Error (MSE).

Optimizer: Adam (adaptive learning).

Metrics: Mean Absolute Error (MAE) for interpretability.

4. Training & Evaluation

Train on the training set.

Evaluate on the test set.

Compare predicted vs. actual house prices.

📊 Results

The ANN model achieves low MSE and MAE on the test dataset.

Visualizations show predicted house prices closely match actual prices.

Demonstrates that ANNs are effective for regression tasks.
