# Spotify-Song-Popularity-Prediction
Predicting song popularity using Spotify audio features and machine learning.

## Project Overview
This project explores whether Spotify audio features can be used to predict a song’s popularity and identify the factors that contribute most to commercial success.

Using a dataset of over 114,000 Spotify songs, the notebook performs:
- Exploratory Data Analysis (EDA)
- Feature engineering and preprocessing
- Outlier detection
- Feature selection
- Machine learning model training
- Hyperparameter tuning
- Model evaluation and interpretation

The project compares multiple regression models to determine which approach best predicts song popularity.

## Problem Statement

Can we predict song popularity using Spotify audio features, and what factors influence a song’s success?

Spotify provides detailed audio metrics such as:
- Danceability
- Energy
- Loudness
- Acousticness
- Valence
- Tempo
- Speechiness
- Instrumentalness

This project investigates how these features relate to popularity scores.

## Dataset

Dataset: Spotify Songs Dataset (114K songs)

https://www.kaggle.com/datasets/priyamchoksi/spotify-dataset-114k-songs?resource=download

The dataset contains:
- Song metadata
- Artist information
- Genre/category data
- Spotify popularity score
- Audio analysis features

Typical columns include:
| Feature | Description |
|---|---|
| popularity | Spotify popularity score |
| danceability | How suitable a track is for dancing |
| energy | Intensity and activity level |
| loudness | Overall loudness in dB |
| acousticness | Confidence measure of acoustic sound |
| valence | Musical positivity/happiness |
| tempo | Speed of the song |
| speechiness | Presence of spoken words |
| instrumentalness | Probability of no vocals |

## Technologies Used
### Programming Language
- Python

### Libraries
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

### Machine Learning Models
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

## Project Workflow

### 1. Data Exploration
- Checked dataset structure and missing values
- Analyzed distributions of audio features
- Studied relationships between variables

### 2. Univariate & Multivariate Analysis
Visualized:
- Feature distributions
- Correlation heatmaps
- Pairwise feature relationships
- Popularity trends across variables

### 3. Outlier Handling
- Identified extreme values
- Reduced noise affecting model performance

### 4. Feature Selection
Selected relevant predictors based on:
- Correlation analysis
- Model importance
- Predictive relevance

### 5. Data Preprocessing
- Train-test split
- Feature scaling using `StandardScaler`

### 6. Model Training
Trained multiple regression models:
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

### 7. Hyperparameter Tuning
Used:
- `RandomizedSearchCV`
to optimize model performance.

### 8. Model Evaluation
Evaluation metrics:
- R² Score
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

## Key Results

### Model Performance Summary
- **Linear Regression** performed poorly, suggesting weak linear relationships between audio features and popularity.
- **Random Forest Regressor** achieved the best performance with approximately **R² = 0.54**.
- **Gradient Boosting Regressor** underperformed relative to Random Forest in this implementation.

### Key Insights
- Song popularity depends heavily on **non-linear feature interactions**.
- Features such as:
  - Energy
  - Loudness
  - Danceability
  - Valence

  showed stronger influence on popularity.

- Audio features alone can partially explain popularity, but external factors like:
  - marketing,
  - artist popularity,
  - trends,
  - playlists,
  - social media
  
  also likely play a major role.
