# Movie recommendations with MovieLens 100K

An item-based movie recommender that ranks titles by correlations between user ratings in MovieLens 100K.

## Data

Extract the MovieLens 100K files `u.data` and `u.item` into `data/ml-100k/`.

## Run the [notebook](movie_recommendations.ipynb)

From the repository root, activate a fresh Python environment and run

```sh
python -m pip install -r requirements.txt
python -m jupyter lab movie_recommendations.ipynb
```

Run the cells from top to bottom to regenerate the outputs.

## Interpreting the results

The notebook builds a user–movie ratings matrix. Try `predict_movies("Titanic (1997)")` to rank titles with more than 100 ratings by correlation. The input movie can appear in its own results. Correlations based on few shared viewers can be unstable.
