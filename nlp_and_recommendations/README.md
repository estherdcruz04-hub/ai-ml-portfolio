# 🎬 Recommendations

## Movie Recommendation System
**File:** `movie_recommendation.ipynb`

A collaborative filtering recommender that suggests movies based on user-rated films using Pearson correlation.

- **Datasets:** `movies_metadata.csv` + `ratings.csv` → [MovieLens / Kaggle](https://grouplens.org/datasets/movielens/)
- **Method:** Item-item Pearson correlation on a user-movie pivot table
- **Filtering:** Only users with 10+ ratings included (active users)
- **Input:** User provides ratings for known movies (e.g., Apollo 13: 4.0, Jumanji: 4.5, Heat: 4.0)
- **Output:** Top 10 recommended movies ranked by weighted similarity score
