# Netflix Movie Recommendation System using SVD

## Project Overview

This project develops a personalized movie recommendation system using Collaborative Filtering and Singular Value Decomposition (SVD).

The system analyzes historical user ratings to identify rating patterns and predict which movies a user may prefer.

## Objectives

- Analyze movie rating distributions and user behaviour.
- Identify popular and highly rated titles.
- Explore movie release-year trends.
- Build a personalized recommendation system using SVD.
- Evaluate model performance using RMSE and MAE.

## Tools and Technologies

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-Surprise
- Scikit-learn

## Dataset

The project uses:

- Netflix Prize `combined_data_1.txt`
- Netflix Prize `movie_titles.csv`

The ratings dataset contains 24,053,764 records. A 2% random sample (481,075 ratings) was used for SVD model development.

Movie metadata was matched using Movie IDs.

## Project Workflow

1. Data loading and preprocessing.
2. Data cleaning and validation.
3. Exploratory Data Analysis.
4. Movie popularity and user behaviour analysis.
5. Release-year analysis.
6. Train-test split (80:20).
7. SVD collaborative filtering model training.
8. Model evaluation.
9. Personalized top 10 movie recommendations.
10. Export of recommendation results.

## Exploratory Data Analysis

Key findings:

- 4-star ratings were the most frequent.
- 56.51% of ratings were either 4 or 5 stars.
- 470,758 unique users were identified.
- The most frequently rated title was *Pirates of the Caribbean: The Curse of the Black Pearl*.
- User rating activity varied considerably.

## Model Development

**Algorithm:** Singular Value Decomposition (SVD)

- Training ratings: 384,860
- Testing ratings: 96,215
- Train-test split: 80:20

### Model Evaluation

| Metric | Result |
|---|---:|
| RMSE
