# YouTube Adview Prediction Project
This project details the process of building and deploying a machine learning model to predict the number of ad views on YouTube videos. The steps cover the entire machine learning lifecycle, from data preparation to model training and evaluation.

# 1. Problem Statement
The primary objective is to build a machine learning regression model that can accurately predict the number of ad views for a given YouTube video. The model will use other video metrics, such as views, likes, dislikes, comments, and duration, as features. The data for this project is sourced from a train.csv file containing approximately 15,000 video records.

# 2. Data Preparation and Preprocessing
This crucial phase involves cleaning, transforming, and preparing the data for the machine learning models.

Importing Libraries and Data: The project begins by importing essential Python libraries like NumPy, Pandas, Matplotlib, and Seaborn. The dataset is then loaded into a Pandas DataFrame.


Data Visualization: Matplotlib and Seaborn are used to create plots and heatmaps to understand the data's distribution and the correlation between different features. This helps in identifying outliers and patterns.

Data Cleaning: The dataset is cleaned by handling outliers, such as removing videos with an extremely high number of ad views (over 2,000,000).

Feature Encoding: Non-numerical features like vidid, duration, and published are converted into a numerical format using LabelEncoder from scikit-learn. This makes the data compatible with machine learning algorithms.

# 3. Data Normalization and Splitting
To ensure that no single feature dominates the model due to its scale, the data is normalized.

Normalization: The MinMaxScaler is used to scale all features to a range of 0 to 1. This prevents features with large values from disproportionately influencing the model's training.


Data Splitting: The dataset is split into training and testing sets. The training data is used to teach the model patterns, while the test data is reserved to evaluate the model's performance on unseen data. A standard 80:20 split is applied.


# 4. Model Training
Several machine learning models are trained and their performance is evaluated to determine the best fit for the problem.

Traditional ML Models: Regression models from Scikit-learn are trained on the preprocessed data. These include:

Linear Regression

Support Vector Regressor (SVR)

Decision Tree Regressor

Random Forest Regressor
The .fit() method is used for training, and the Mean Squared Error is the primary metric for evaluation.

Artificial Neural Network (ANN): An ANN is built using the Keras library. The model's architecture, including layers, neurons, and activation functions, is defined. It's then compiled with an optimizer like Adam and trained over multiple epochs.


# 5. Model Evaluation and Saving
The final step involves selecting the best model and saving it for future use.

Choosing the Best Model: The performance of all trained models is compared based on their error metrics. The model with the lowest error and best generalization ability (to avoid overfitting) is selected.

Saving the Model: The best model is saved to a file. Scikit-learn models can be saved using the joblib library, while Keras models use the .save() method. This allows the model to be easily reloaded and used for new predictions without retraining.
