# BookNest 📚

A personalized book recommendation system using hybrid recommendation techniques, presented as a Streamlit web app.

## Overview

BookNest is built on the **Goodbooks-10k** dataset. It combines content-based and collaborative filtering to recommend ten books based on the one you select.

## Features

- Select any book and get 10 recommendations
- Content-based recommendations from metadata and tags
- Collaborative recommendations from user rating patterns
- Hybrid scoring that blends both signals
- Interactive Streamlit interface

## Recommendation Approach

### 1. Content-Based Filtering
Recommends books similar to the selected one using metadata and tags. Uses **TF-IDF vectorization** and **cosine similarity**.

### 2. Collaborative Filtering
Finds books with similar rating patterns. Uses an item-to-item **k-nearest-neighbors** model with cosine distance.

### 3. Hybrid Recommendation
Combines both scores:

```
Hybrid Score = 0.3 × Content Score + 0.7 × Collaborative Score
```

## Tech Stack

- Python
- Pandas, NumPy
- Scikit-learn
- Streamlit

## Project Structure

```
BookNest/
├── Notebooks/      # Exploration and analysis
├── docs/           # Documentation
├── experiments/    # Model experiments
├── src/
│   ├── content_recommender.py
│   ├── collaborative_recommender.py
│   └── hybrid_recommender.py
├── tests/
│   └── test_recommenders.py
├── app.py          # Streamlit app
└── README.md
```

## Installation

```bash
git clone https://github.com/daivikgarg247-spec/booknest.git
cd booknest/BookNest
pip install -r requirements.txt
```

## Usage

```bash
streamlit run app.py
```

Open the local URL shown in the terminal, pick a book, and view the recommendations.

## Dataset

[Goodbooks-10k](https://github.com/zygmuntz/goodbooks-10k): 10,000 books and about 6 million ratings.

## Testing

```bash
pytest tests/
```

## Authors

- Daivik
- yashi

## Future Improvements

- Add user-based recommendations
- Add book covers and descriptions in the UI
- Deploy on Streamlit Community Cloud