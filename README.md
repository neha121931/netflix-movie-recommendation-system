# Netflix Movie Recommendation System using SVD

## Project Overview

This project develops a personalized movie recommendation system using Collaborative Filtering and Singular Value Decomposition (SVD).

The system analyzes historical user ratings to identify rating patterns and predict which titles a user may prefer. It also includes exploratory data analysis, model evaluation, and personalized top 10 recommendations.

## Objectives

- Analyze movie rating distributions and user behaviour.
- Identify popular and highly rated titles.
- Explore movie release-year trends.
- Build a personalized recommendation system using SVD.
- Compare model performance using RMSE and MAE.
- Generate personalized top 10 recommendations for a selected user.

## Tools and Technologies

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-Surprise
- Scikit-learn
- GitHub

## Dataset

This project uses two files from the Netflix Prize dataset:

- `combined_data_1.txt` – User ratings data.
- `movie_titles.csv` – Movie ID, release year, and title information.

The ratings dataset contains 24,053,764 records. The project uses the first ratings file, `combined_data_1.txt`, rather than the complete Netflix Prize ratings dataset.

A 2% random sample containing 481,075 ratings was used for collaborative filtering model development to make model training computationally manageable.

The movie metadata was matched with ratings using Movie IDs.

## Project Workflow

1. Data loading and preprocessing.
2. Data cleaning and validation.
3. Exploratory Data Analysis (EDA).
4. Rating distribution analysis.
5. Movie popularity analysis.
6. User behaviour analysis.
7. Release-year analysis.
8. Train-test split (80:20).
9. Baseline model training.
10. SVD model development and tuning.
11. Model evaluation using RMSE and MAE.
12. Personalized top 10 recommendations.
13. Exporting recommendation results.

## Exploratory Data Analysis

The following analyses were performed:

### 1. Rating Distribution

- 4-star ratings were the most frequent.
- 56.51% of ratings were either 4 or 5 stars.
- 1-star ratings represented the smallest share of ratings.

### 2. User Behaviour

- Total unique users: 470,758.
- Average ratings per user: 51.10.
- Median ratings per user: 24.
- User rating activity varied considerably.

### 3. Popular Titles

The most frequently rated title was:

**Pirates of the Caribbean: The Curse of the Black Pearl**

Other popular titles included What Women Want, Bruce Almighty, The Italian Job, and American Beauty.

### 4. Highly Rated Titles

Titles were compared using average ratings, considering only titles with at least 1,000 ratings to reduce the influence of titles with very few ratings.

### 5. Release-Year Analysis

Release-year trends were explored to understand how average ratings and rating activity varied across different years.

## Model Development

### Train-Test Split

The sampled dataset was divided into:

- Training data: 384,860 ratings (80%).
- Testing data: 96,215 ratings (20%).

The same train-test split was used to compare all three approaches.

### Models Evaluated

**1. BaselineOnly**

A baseline recommendation algorithm was used as a benchmark for rating prediction.

**2. Original SVD**

The initial SVD model was trained with the following parameters:

- `n_factors = 100`
- `n_epochs = 20`
- `lr_all = 0.005`
- `reg_all = 0.02`
- `random_state = 42`

**3. Tuned SVD**

The SVD model was adjusted using a different set of parameters:

- `n_factors = 50`
- `n_epochs = 30`
- `lr_all = 0.005`
- `reg_all = 0.05`
- `random_state = 42`

## Model Evaluation

Three approaches were evaluated using RMSE (Root Mean Squared Error) and MAE (Mean Absolute Error).

### Model Performance Comparison

| Model | RMSE | MAE |
|---|---:|---:|
| BaselineOnly | 0.9975 | 0.8007 |
| Original SVD | 1.0088 | 0.8060 |
| Tuned SVD | **0.9952** | **0.7945** |

### Best Performing Model: Tuned SVD

The tuned SVD model achieved the lowest RMSE and MAE among the three evaluated approaches.

Compared with the BaselineOnly model, the tuned SVD model showed a modest improvement in prediction performance.

Based on these evaluation results, Tuned SVD was selected to generate personalized recommendations.

### Evaluation Metrics

- **RMSE:** Measures the magnitude of prediction errors, giving greater weight to larger errors.
- **MAE:** Measures the average absolute difference between predicted and actual ratings.

Lower values indicate better rating prediction performance.

## Recommendation Output

The tuned SVD model was used to generate the top 10 personalized recommendations for a demonstration user.

- Selected User ID: `3321`
- Recommendation count: 10
- Previously rated titles were excluded from the recommendations.
- Recommendations were sorted by predicted rating in descending order.

### Top 10 Recommendations

| Movie ID | Title | Predicted Rating |
|---:|---|---:|
| 2803 | Pride and Prejudice | 4.0824 |
| 2102 | The Simpsons: Season 6 | 3.8370 |
| 4353 | Curb Your Enthusiasm: Season 3 | 3.8037 |
| 4238 | Inu-Yasha | 3.7401 |
| 1947 | Gilmore Girls: Season 3 | 3.7252 |
| 1139 | Wolf's Rain | 3.7120 |
| 2172 | The Simpsons: Season 3 | 3.7048 |
| 2575 | R.O.D. the TV Series | 3.6949 |
| 1020 | The Simpsons: Season 1 | 3.6877 |
| 1277 | Red Dwarf: Series 3 | 3.6737 |

The predicted ratings represent the model's estimated preferences, not guaranteed actual user ratings.

## Project Files

- `Netflix_Movie_Recommendation_System.ipynb` – Complete notebook containing data preprocessing, exploratory analysis, model training, evaluation, and recommendations.
- `netflix_top_10_recommendations.csv` – Top 10 personalized recommendations generated using the tuned SVD model.
- `README.md` – Project documentation.

**Note:** The trained model file (`netflix_svd_model.pkl`) is not included in this repository because of its large file size. The model can be recreated by running the training cells in the notebook.

## Limitations

- Only `combined_data_1.txt` was used, rather than the complete Netflix Prize ratings dataset.
- SVD was trained on a 2% random sample of the available ratings.
- Compatible genre metadata was unavailable, so genre-based analysis was not included.
- Model tuning was limited and was not an exhaustive hyperparameter search.
- Predicted ratings do not guarantee actual user preferences.

## Conclusion

This project demonstrates how collaborative filtering and matrix factorization can be used to develop a personalized recommendation system.

The project combines data preprocessing, exploratory data analysis, baseline comparison, SVD model development, model evaluation, and personalized recommendation generation.

Among the evaluated models, Tuned SVD achieved the best RMSE and MAE results and was selected for generating the final top 10 recommendations.

