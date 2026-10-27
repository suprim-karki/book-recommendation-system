# Book Recommendation System

A notebook-based book recommender that uses collaborative filtering to suggest books with reading patterns similar to a selected title. It is built with the [Book-Crossing dataset](https://www.kaggle.com/datasets/arashnic/book-recommendation-dataset) and cosine similarity.

## How it works

1. Book metadata and user ratings are loaded and joined on `ISBN`.
2. A popularity table identifies books with at least 250 ratings, ranked by average rating.
3. Collaborative-filtering data is narrowed to users with more than 200 ratings and books with at least 50 ratings from those users.
4. A book-by-user ratings matrix is created, with missing ratings represented by `0`.
5. Cosine similarity compares the rows of that matrix.
6. `recommend(book_name)` returns the five most similar books, including title, author, and cover-image URL.

## Dataset

The repository includes the following CSV files in `book-data/`:

| File | Contents |
| --- | --- |
| `Books.csv` | ISBN, title, author, publication details, and image URLs |
| `Ratings.csv` | User–book ratings |
| `Users.csv` | User location and age data |

The notebook can also download the dataset with `kagglehub` using `arashnic/book-recommendation-dataset`.

## Requirements

- Python 3.10 or later
- Jupyter Notebook or JupyterLab
- `pandas`
- `numpy`
- `scikit-learn`
- `kagglehub` (only needed to download the dataset again)

Install the dependencies:

```bash
python -m pip install pandas numpy scikit-learn kagglehub jupyter
```

## Run the project

From the repository root, start Jupyter:

```bash
jupyter notebook
```

Open `book_recommendation_system.ipynb` and run the cells in order.

Before running the similarity section, update the pivot-table cell to assign the filled matrix correctly:

```python
df_pivot_table_books = (
    df_final_ratings
    .pivot_table(index="Book-Title", columns="User-ID", values="Book-Rating")
    .fillna(0)
)
```

The repository stores the dataset filenames with capital letters (`Books.csv`, `Ratings.csv`, and `Users.csv`). On a case-sensitive operating system, update the three `pd.read_csv` paths in the notebook to use that capitalization.

Then call the recommender with an exact title from the filtered data:

```python
recommend("Message in a Bottle")
```

The function returns up to five recommendations in this format:

```python
[
    ["Recommended title", "Author name", "cover-image-url"],
    # ...
]
```

## Project structure

```text
.
├── book-data/
│   ├── Books.csv
│   ├── Ratings.csv
│   └── Users.csv
├── book_recommendation_system.ipynb
└── README.md
```

## Limitations

- Recommendations are limited to books and users that pass the activity thresholds above.
- A title must match the notebook's filtered index exactly; unknown titles raise an error.
- Ratings of `0` are retained in the source data and treated as values in the current notebook workflow.
- The notebook does not yet include offline evaluation, a user interface, or a persisted recommendation model.

## License

No license has been specified for this repository. The dataset is subject to its own Kaggle terms and source licensing.
