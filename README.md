# Simple Movie Recommender

This project suggests movies similar to ones you like using a list of movies and their genres.

## Files

* **`movie_recommender.ipynb`**: The Python code that runs the recommendation system.
* **`movies.csv`**: The list of movies used by the system.

## How to Run

1.  **Install Requirements**:
    ```bash
    pip install pandas scikit-learn
    ```
2.  **Open the Notebook**: Launch `movie_recommender.ipynb` in Jupyter.
3.  **Run the Code**: Execute the cells to load data and get recommendations.

## Quick Fix Needed
The code currently looks for a column named `overview` or `description`, but your data only has `genres`.

**To fix the error:**
1.  Find the line: `movies['overview'] = ...`
2.  Change it to: `movies['genres'] = ...`
3.  Find the line: `tfidf.fit_transform(movies['description'])`
4.  Change it to: `tfidf.fit_transform(movies['genres'])`
