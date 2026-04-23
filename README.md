# Recommendation System: IBM Watson Studio

Analyze user interactions with articles on the IBM Watson Studio platform and build recommendation engines to suggest new articles users may enjoy. The project implements and compares multiple recommendation strategies.

## Project Structure

```
base/
├── starter/
│   ├── Recommendations_with_IBM.ipynb   # Main notebook with all implementations
│   ├── project_tests.py                 # Automated test suite
│   ├── top_5.p / top_10.p / top_20.p   # Pickle files for rank-based tests
│   └── data/
│       └── user-item-interactions.csv   # User-article interaction dataset
├── requirements.txt                     # Python dependencies
└── README.md
```

## Recommendation Methods

| Part | Method | Description |
|------|--------|-------------|
| I | **Exploratory Data Analysis** | Dataset exploration: 5,149 users, 714 articles, 45,993 interactions |
| II | **Rank-Based** | Recommends most popular articles — ideal for new users (cold start) |
| III | **User-User Collaborative Filtering** | Finds similar users via cosine similarity and recommends their articles |
| IV | **Content-Based** | Clusters articles by title similarity using TF-IDF + KMeans |
| V | **Matrix Factorization (SVD)** | Decomposes user-item matrix to find latent patterns for article similarity |

## Getting Started

### Dependencies

- Python 3.10+
- pandas
- numpy
- matplotlib
- scikit-learn
- jupyter

### Installation

1. Clone the repository and navigate to the project directory:

```bash
git clone https://github.com/renancuoghi/udacity-datascience-project5.git
cd udacity-datascience-project5
```

2. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Launch Jupyter and open the notebook:

```bash
jupyter notebook starter/Recommendations_with_IBM.ipynb
```

## Testing

The notebook includes inline tests throughout. All tests are defined in `starter/project_tests.py` and verified via pickle files.

### Test Summary

| Test | What It Verifies |
|------|------------------|
| `sol_1_test` | EDA statistics (median, max views, unique counts) |
| `sol_2_test` | Top 5, 10, and 20 ranked articles match expected lists |
| User-item matrix assertions | Matrix shape is 5149×714; user 1 has 36 articles |
| Article helper assertions | `get_article_names`, `get_user_articles`, `get_ranked_article_unique_counts` |
| `sol_5_test` | Most similar users for users 1, 2, and 131 |
| New user assertion | Top 10 popular articles returned for cold-start user |
| Content-based assertion | Content recs for article 25 overlap expected set |
| SVD assertion | Top 10 SVD-similar articles to article 4 match expected set |

## Built With

* [pandas](https://pandas.pydata.org/) - Data manipulation and analysis
* [NumPy](https://numpy.org/) - Numerical computing
* [matplotlib](https://matplotlib.org/) - Data visualization
* [scikit-learn](https://scikit-learn.org/) - Machine learning (TF-IDF, KMeans, SVD, cosine similarity)
* [Jupyter](https://jupyter.org/) - Interactive notebook environment

## License

[License](LICENSE.txt)
