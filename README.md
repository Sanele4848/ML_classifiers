# 🤖 SciKit-Learn Classifier Showcase

This repository contains a Python script that demonstrates, compares, and visualizes various classification algorithms from the Scikit-learn library.

## What It Does

The script performs the following actions:

1.  **Data Preparation**:

      * Loads the **Iris dataset** (linearly separable) and a synthetic **Moons dataset** (non-linear).
      * Splits the data into training and testing sets.
      * Applies `StandardScaler` to standardize the feature values.

2.  **Model Training & Evaluation**:

      * Trains several different classifiers on the datasets.
      * Tunes hyperparameters for some models (e.g., `eta0` for Perceptron, `C` for SVM/Logistic Regression, `gamma` for Kernel SVM, `max_depth` for Decision Trees).
      * Uses `GridSearchCV` to find the best parameters for Logistic Regression and KNN.

3.  **Visualization**:

      * Includes a `plot_decision_regions` function to visualize the boundaries created by each classifier. This helps to intuitively understand how each model separates the data points.

4.  **Final Comparison**:

      * Summarizes the performance (accuracy) of all trained models on both datasets in a final table.

## Classifiers Explored

  * **Linear Models**:
      * Perceptron
      * Logistic Regression
      * Support Vector Machine (SVM) with a linear kernel
  * **Non-Linear Models**:
      * Kernel SVM (with RBF kernel)
      * Decision Tree
      * K-Nearest Neighbors (KNN)
  * **Ensemble Models**:
      * Random Forest

## How to Run

1.  **Install libraries**:

    ```bash
    pip install scikit-learn numpy matplotlib pandas
    ```

2.  **Execute the script**:
    Save the code as a Python file (e.g., `classifier_comparison.py`) and run it from your terminal.

    ```bash
    python classifier_comparison.py
    ```

The script will print the accuracy scores for each model and display a series of plots showing their decision regions.
