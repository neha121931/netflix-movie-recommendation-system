# Netflix Movie Recommendation System using SVD

## Project Overview

This project develops a personalized movie recommendation system using collaborative filtering and Singular Value Decomposition (SVD).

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
- Netflix Prize `combined_data_1.txt` ratings data.
- Netflix Prize `movie_titles.csv` metadata.

The ratings data contains 24,053,764 records. A 2% random sample (481,075 ratings) was used for SVD model development.

The metadata was matched using Movie IDs.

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
10. Model and recommendation export.

## Exploratory Data Analysis

Key findings:

- 4-star ratings were the most frequent.
- 56.51% of ratings were either 4 or 5 stars.
- 470,758 unique users were identified.
- The most frequently rated title was *Pirates of the Caribbean: The Curse of the Black Pearl*.
- User rating activity varied considerably.

## Model Development

Algorithm: Singular Value Decomposition (SVD)

Training data: 384,860 ratings  
Testing data: 96,215 ratings

### Evaluation Results

| Metric | Result |
|---|---:|
| RMSE | 1.0088 |
| MAE | 0.8060 |

## Recommendation Output

The trained model generated the top 10 predicted recommendations for a demonstration user (User ID: 3321), excluding titles already rated by that user.

## Project Files

- `netflix_svd_model.pkl` – Trained SVD model.
- `netflix_top_10_recommendations.csv` – Generated recommendations.
- Project notebook (`.ipynb`) – Data preparation, analysis, training, and evaluation.

## Limitations

- Only `combined_data_1.txt` was used, rather than the complete Netflix Prize ratings dataset.
- SVD was trained on a 2% random sample.
- Compatible genre metadata was unavailable, so genre analysis was not included.
- Model performance was not benchmarked against a baseline.
- Predicted ratings do not guarantee actual user preferences.

## Conclusion

This project demonstrates how collaborative filtering and matrix factorization can be applied to build a personalized movie recommendation system. It combines exploratory data analysis, model development, evaluation, and recommendation generation in one workflow.
