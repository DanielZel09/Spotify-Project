# Spotify Audio Analysis & Recommendation System

An end-to-end Machine Learning project exploring Spotify track data through classification, clustering, and content-based recommendation.

## Overview

This project explores audio features and metadata from approximately 438,000 Spotify tracks. It combines supervised and unsupervised learning to investigate track characteristics, predict explicit content, identify groups of similar songs, and recommend tracks based on audio-feature similarity.

## Key Features

- **Exploratory Data Analysis:** Investigating track characteristics, distributions, correlations, and trends.
- **Data Preprocessing:** Handling missing values, outliers, feature scaling, and class imbalance using SMOTE.
- **Classification:** Comparing KNN, Decision Tree, Nearest Centroid, Bagging, and Random Forest models.
- **Model Optimization:** Applying K-Fold cross-validation and GridSearchCV for hyperparameter tuning.
- **Clustering:** Using K-Means and the Elbow Method to identify groups of similar tracks.
- **Recommendation System:** Implementing a content-based recommendation system using NearestNeighbors.

## Technologies Used

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Imbalanced-learn

## Project Structure

- `Spotify_Project.ipynb` – Main notebook containing data exploration, preprocessing, model training, clustering, and recommendation.

## Getting Started

1. Clone this repository.
2. Install the required Python libraries.
3. Run the notebook sequentially.

