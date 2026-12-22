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

## Model Evaluation

Three approaches were evaluated using the same training and testing split to compare recommendation performance.

### Model Performance Comparison

| Model | RMSE | MAE |
|---|---:|---:|
| BaselineOnly | 0.9975 | 0.8007 |
| Original SVD | 1.0088 | 0.8060 |
| Tuned SVD | **0.9952** | **0.7945** |

### Best Model: Tuned SVD

The SVD model was tuned using the following parameters:

- `n_factors = 50`
- `n_epochs = 30`
- `lr_all = 0.005`
- `reg_all = 0.05`
- `random_state = 42`

**Final evaluation results:**
- RMSE: 0.9952
- MAE: 0.7945

Tuned SVD achieved the lowest RMSE and MAE among the three evaluated approaches. However, the improvement over the BaselineOnly model was modest.

Based on these results, Tuned SVD was selected to generate personalized movie recommendations.

### Evaluation Metrics

- **RMSE (Root Mean Squared Error):** Measures the average magnitude of prediction errors, giving greater weight to larger errors.
- **MAE (Mean Absolute Error):** Measures the average absolute difference between predicted and actual ratings.

Lower RMSE and MAE values indicate better rating prediction performance.

## Project Files

- `Netflix_Movie_Recommendation_System.ipynb` – Complete project notebook containing data preprocessing, exploratory data analysis, model training, evaluation, and recommendations.
- `netflix_top_10_recommendations.csv` – Top 10 personalized recommendations generated using the tuned SVD model.
- `README.md` – Project documentation.

**Note:** The trained model file (`netflix_svd_model.pkl`) is not included because of its large file size. It can be recreated by running the model training cells in the notebook.
